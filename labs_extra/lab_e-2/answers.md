# Uitwerkingen lab Extra.2 – Containers met Podman en podman-compose

> De opdrachten staan in [README.md](README.md). De uitwerkingen zijn geschreven voor Fedora 45; uitvoer, versies en image-groottes kunnen per versie verschillen.

## Deel 1 – Podman verkennen

## Opdracht 1

> Controleer of het package `podman` is geïnstalleerd. Installeer het als dat niet zo is. Welke versie van Podman draait er?

```bash
rpm -q podman
sudo dnf install -y podman      # alleen als het package ontbreekt
podman --version
```

Op Fedora Server en Workstation is Podman meestal al geïnstalleerd.

## Opdracht 2

> Bekijk met `podman info` waar Podman de images opslaat. Draai je rootless of als root?

```bash
podman info | grep -iE 'rootless|graphRoot'
```

Als gewone gebruiker staat `rootless: true` en worden images opgeslagen onder `~/.local/share/containers/storage`. Met `sudo podman` gebruik je een aparte opslag onder `/var/lib/containers/storage`; images van root en van je eigen gebruiker zie je dus niet bij elkaar.

## Opdracht 3

> Start de container `docker.io/library/hello-world`. Wat gebeurt er als het image nog niet lokaal staat?

```bash
podman run docker.io/library/hello-world
```

Podman downloadt (*pullt*) het image eerst automatisch (`Trying to pull docker.io/library/hello-world:latest...`), maakt daarna een container aan en start die. De container drukt een welkomsttekst af en stopt meteen.

## Opdracht 4

> Bekijk de draaiende containers. Waarom zie je de hello-world-container niet? Toon daarna ook de gestopte containers.

```bash
podman ps
podman ps -a
```

`podman ps` toont alleen draaiende containers. De hello-world-container is gestopt zodra het programma klaar was (status `Exited (0)`). Met `-a` (`--all`) zie je ook gestopte containers. Omdat je geen naam opgaf, heeft Podman een willekeurige naam gekozen (bijvoorbeeld `quirky_turing`).

## Opdracht 5

> Start de hello-world-container opnieuw, nu met de naam `hallo`. Bekijk daarna de uitvoer van deze container opnieuw met `podman logs`, zonder hem nog een keer te starten.

```bash
podman run --name hallo docker.io/library/hello-world
podman logs hallo
```

Het image staat nu lokaal, dus er wordt niets meer gedownload. `podman logs` toont de STDOUT en STDERR die de container heeft geschreven, ook als de container al gestopt is.

## Opdracht 6

> Start een container met `docker.io/library/alpine` die het commando `cat /etc/os-release` uitvoert en zichzelf daarna automatisch opruimt. Controleer dat de container niet meer in de lijst staat.

```bash
podman run --rm docker.io/library/alpine cat /etc/os-release
podman ps -a
```

Het commando achter de imagenaam vervangt het standaardcommando van het image. Je ziet de `os-release` van Alpine Linux, niet die van Fedora: de container heeft een eigen root filesystem maar deelt de kernel van de host (vergelijk met `uname -r` in en buiten de container). Door `--rm` wordt de container na afloop verwijderd en staat hij niet in `podman ps -a`.

## Opdracht 7

> Toon de lokale images. Hoe groot is het hello-world-image?

```bash
podman images
```

De kolom `SIZE` toont de grootte. Het hello-world-image is maar enkele kilobytes groot; alpine ongeveer 8 MB.

## Opdracht 8

> Probeer het hello-world-image te verwijderen met `podman rmi`. Waarom lukt dat niet? Ruim eerst de containers op die het image gebruiken en verwijder dan de images van hello-world en alpine.

```bash
podman rmi docker.io/library/hello-world
```

Dit geeft een foutmelding zoals `image used by <id>: image is in use by a container`. Een image kan niet worden verwijderd zolang er nog een container (ook een gestopte) op gebaseerd is.

```bash
podman ps -a                          # zoek de hello-world-containers op
podman rm hallo <andere-naam-of-id>   # verwijder de containers
podman rmi docker.io/library/hello-world docker.io/library/alpine
podman images
```

Alternatieven: `podman rmi -f` verwijdert het image samen met de containers die het gebruiken, en `podman container prune` ruimt in één keer alle gestopte containers op.

## Deel 2 – Een webserver in een container

## Opdracht 9

> Start een Apache-webserver (`docker.io/library/httpd:2.4`) op de achtergrond met de naam `web`. Koppel poort `8080` van de host aan poort `80` van de container. Waarom gebruik je als rootless gebruiker geen poort `80` op de host?

```bash
podman run -d --name web -p 8080:80 docker.io/library/httpd:2.4
```

- `-d` (`--detach`) start de container op de achtergrond en toont alleen het container-ID.
- `-p 8080:80` koppelt hostpoort 8080 aan containerpoort 80 (volgorde: `host:container`).

Poorten onder 1024 zijn *privileged ports*: alleen root mag daarop luisteren (zie `sysctl net.ipv4.ip_unprivileged_port_start`, standaard `1024`). Een rootless container kan daarom niet aan poort 80 van de host binden.

## Opdracht 10

> Controleer met `podman ps` dat de container draait en welke poort is gekoppeld. Haal de standaardpagina op met `curl`.

```bash
podman ps
podman port web
curl http://localhost:8080
```

In de kolom `PORTS` staat `0.0.0.0:8080->80/tcp`. De standaardpagina van de httpd-image is:

```html
<html><body><h1>It works!</h1></body></html>
```

## Opdracht 11

> Bekijk de access log van de webserver met `podman logs`. Zie je je eigen `curl`-request terug? Volg de log live en doe in een tweede terminal nog een request.

```bash
podman logs web
podman logs -f web       # live volgen, stoppen met Ctrl+C
```

In een tweede terminal:
```bash
curl http://localhost:8080
```

De httpd-image schrijft zijn logs naar STDOUT/STDERR in plaats van naar bestanden; daarom zie je met `podman logs` regels als `10.88.0.1 - - [...] "GET / HTTP/1.1" 200 45`. Met `-f` (`--follow`) verschijnt elk nieuw request direct.

## Opdracht 12

> Open een shell in de draaiende container en bekijk de inhoud van de document root `/usr/local/apache2/htdocs/`. Verlaat de shell weer.

```bash
podman exec -it web /bin/bash
ls -l /usr/local/apache2/htdocs/
cat /usr/local/apache2/htdocs/index.html
exit
```

`podman exec` start een extra proces in een container die al draait; `-it` geeft een interactieve terminal. Met `exit` sluit je alleen de shell af; de webserver blijft draaien.

## Opdracht 13

> Stop en verwijder de container `web`.

```bash
podman stop web
podman rm web
podman ps -a
```

Of in één keer: `podman rm -f web`. Het image `httpd:2.4` blijft lokaal staan totdat je het met `podman rmi` verwijdert.

## Deel 3 – podman-compose

## Opdracht 14

> Installeer `podman-compose` en controleer de versie.

```bash
sudo dnf install -y podman-compose
podman-compose version
```

`podman-compose` leest een `docker-compose.yaml` (Compose-specificatie) en vertaalt de services naar `podman`-commando's.

## Opdracht 15

> Maak in je home directory de projectmap `~/lab-e2` met daarin een submap `html`. Maak in `html` het bestand `index.html` dat in de browser een H1-kop met de tekst **Hello World** toont.

```bash
mkdir -p ~/lab-e2/html
cd ~/lab-e2
```

Inhoud van `~/lab-e2/html/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Hello World</title>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

Bijvoorbeeld aanmaken met een here document:

```bash
cat > ~/lab-e2/html/index.html << 'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Hello World</title>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
EOF
```

## Opdracht 16

> Kopieer het bestand `docker-compose.yaml` uit deze labmap naar `~/lab-e2`. Het bestand beschrijft twee services: `web` en `openwrt`. Bekijk de service `web`: welk image wordt gebruikt, welke poort wordt gekoppeld en hoe komt jouw `html`-map in de container terecht? Wat betekent de `:Z` achter het volume?

Kopieer [`docker-compose.yaml`](docker-compose.yaml) (bijvoorbeeld uit je clone van deze repository) naar `~/lab-e2/docker-compose.yaml`. De service `web`:

```yaml
  web:
    image: docker.io/library/httpd:latest
    container_name: my-httpd
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/local/apache2/htdocs:Z
    restart: unless-stopped
```

- `image:` – Apache httpd met tag `latest`. In deel 2 gebruikte je tag `2.4`; in `podman images` zijn dat twee aparte regels.
- `container_name:` – de container krijgt de vaste naam `my-httpd`, in plaats van een naam die podman-compose samenstelt uit de projectnaam en de servicenaam.
- `ports:` – hostpoort 8080 wordt gekoppeld aan poort 80 in de container (`host:container`).
- `volumes:` – een *bind mount*: de lokale map `./html` (relatief ten opzichte van de compose-file) wordt de document root `/usr/local/apache2/htdocs` van de webserver. De container leest de bestanden rechtstreeks uit jouw projectmap.
- `:Z` – Fedora gebruikt SELinux. Met `:Z` geeft Podman de map een SELinux-label (`container_file_t`) dat alleen deze container mag gebruiken. Zonder dat label blokkeert SELinux de toegang en krijg je `403 Forbidden`. Met `:z` (kleine letter) wordt het label gedeeld tussen meerdere containers.
- `restart: unless-stopped` – de container wordt opnieuw gestart als hij stopt, tenzij je hem zelf hebt gestopt.

## Opdracht 17

> Start de omgeving op de achtergrond met `podman-compose`. Controleer met `podman-compose ps` én met `podman ps` welke containers er draaien en onder welke namen.

```bash
cd ~/lab-e2
podman-compose up -d
podman-compose ps
podman ps
podman network ls
```

`podman-compose` leest automatisch `docker-compose.yaml` uit de huidige map. Het downloadt de images, maakt het netwerk `lab-e2_owrt` aan en start twee containers: `my-httpd` en `my-openwrt` (de namen uit `container_name`). `podman ps` laat dezelfde containers zien: podman-compose is alleen een laag boven op Podman.

## Opdracht 18

> Haal de pagina van de webserver op met `curl` en controleer dat je de kop `Hello World` terugkrijgt.

```bash
curl http://localhost:8080
curl -s http://localhost:8080 | grep '<h1>'
```

Verwachte uitvoer van de tweede regel:

```html
  <h1>Hello World</h1>
```

Krijg je `403 Forbidden`? Controleer dan de `:Z`-optie bij het volume (zie opdracht 16) en de permissies van de map (`ls -lZ ~/lab-e2/html`).

## Opdracht 19

> Wijzig de tekst in `index.html` (bijvoorbeeld in `Hello LPIC-1`) en haal de pagina opnieuw op. Moet de container opnieuw gestart worden? Verklaar.

```bash
sed -i 's/Hello World<\/h1>/Hello LPIC-1<\/h1>/' ~/lab-e2/html/index.html
curl -s http://localhost:8080 | grep '<h1>'
```

De container hoeft niet opnieuw gestart te worden. Door de bind mount kijkt de container rechtstreeks naar de map op de host; een wijziging is direct zichtbaar. Dat is het verschil met bestanden die in het image zijn ingebakken. Zet de tekst daarna weer terug op `Hello World`.

## Opdracht 20

> Bekijk nu de service `openwrt`. Op welk adres en welke poort is de webinterface (LuCI) bereikbaar, en waarom kun je hem niet vanaf een andere machine openen? Waarom heeft deze container de capabilities `NET_ADMIN` en `NET_RAW` nodig, en in welk netwerk met welk IP-adres draait hij?

- **Poort:** `"127.0.0.1:8081:80"` koppelt poort 80 van uhttpd (de webserver van OpenWrt) aan poort 8081 op de host, maar **alleen op het loopback-adres** `127.0.0.1`. LuCI is dus alleen bereikbaar vanaf de Fedora-VM zelf, via `http://localhost:8081`. Dat is bewust: je logt in als `root` zonder wachtwoord. Vergelijk dit met `web`: daar is geen adres opgegeven, dus luistert poort 8080 op alle interfaces (`0.0.0.0`).
- **Capabilities:** een container krijgt standaard maar een beperkte set Linux-capabilities. OpenWrt is een router-besturingssysteem dat zelf interfaces, routes en firewallregels instelt; daarvoor is `NET_ADMIN` nodig. `NET_RAW` is nodig voor raw sockets, bijvoorbeeld voor `ping`.
- **Netwerk:** de container draait in een eigen netwerk `owrt` (subnet `172.30.0.0/24`, gateway `172.30.0.1`) met het vaste adres `172.30.0.10` (`ipv4_address`). Podman noemt het netwerk `lab-e2_owrt`, naar de projectnaam.

Verder valt op in de `entrypoint`, die het standaard startcommando van het image vervangt:

- Bij de eerste start installeert het script met `opkg` (de package manager van OpenWrt) de packages `luci` en `uhttpd`; het rootfs-image bevat geen webinterface. Daarvoor is internettoegang nodig.
- Het script leest het IP-adres, de netmask en de gateway die Podman aan `eth0` heeft gegeven en schrijft die naar `/etc/config/network`. Zo overschrijft OpenWrt het netwerk niet met zijn eigen standaard (`192.168.1.1`). De DHCP-server van OpenWrt wordt uitgezet (`dhcp.lan.ignore='1'`).
- `$$` is een escape voor compose: zonder die escape zou compose `$IP` zelf als variabele invullen (met een lege waarde). In de container wordt `$$` weer `$`.
- `exec /sbin/init` start het init-systeem van OpenWrt (procd) als PID 1, dat vervolgens alle services opstart, waaronder uhttpd.
- `tty: true` en `stdin_open: true` komen overeen met `podman run -it`.

## Opdracht 21

> Volg de logs van de OpenWrt-container tot LuCI is geïnstalleerd. Open daarna LuCI op poort `8081` en log in als `root` zonder wachtwoord. Welke OpenWrt-versie draait er? Bekijk ook de netwerkconfiguratie van OpenWrt vanaf de command line met `podman exec`.

```bash
podman-compose logs -f openwrt      # of: podman logs -f my-openwrt; stoppen met Ctrl+C
curl -sI http://localhost:8081
```

De eerste start duurt even: je ziet `opkg` de package-lijsten downloaden en LuCI installeren. Daarna geeft `curl` een HTTP-antwoord.

Open `http://localhost:8081` in een browser op de Fedora-VM en log in als `root` met een leeg wachtwoord. Onder **Status → Overview** staat de firmwareversie (OpenWrt 24.10.x). Heeft de VM geen grafische omgeving, gebruik dan vanaf je eigen machine een SSH-tunnel:

```bash
ssh -L 8081:localhost:8081 <gebruiker>@<ip-van-fedora-vm>
```

Open daarna `http://localhost:8081` in de browser op je eigen machine.

Vanaf de command line:

```bash
podman exec my-openwrt cat /etc/openwrt_release
podman exec my-openwrt uci show network
podman exec my-openwrt ip addr show eth0
```

`uci show network` toont de configuratie die het entrypoint-script heeft geschreven: interface `lan` op `eth0` met adres `172.30.0.10` en gateway `172.30.0.1`.

## Opdracht 22

> Bekijk de logs van alleen de service `web` via `podman-compose logs`. Stop en verwijder de omgeving daarna met één commando en controleer dat er geen container meer draait.

```bash
podman-compose logs web
podman-compose down
podman ps -a
podman network ls
```

Zonder servicenaam toont `podman-compose logs` de logs van alle services; met `web` alleen die van de webserver. `podman-compose down` stopt en verwijdert beide containers en het netwerk `lab-e2_owrt`. De map `~/lab-e2/html` met je `index.html` blijft op de host staan, net als de images. Omdat de OpenWrt-container is verwijderd, worden LuCI en uhttpd bij de volgende `podman-compose up` opnieuw geïnstalleerd.

Ook de images opruimen:

```bash
podman rmi docker.io/library/httpd:latest docker.io/library/httpd:2.4 docker.io/openwrt/rootfs:x86-64-openwrt-24.10
```

---

[← Terug naar lab Extra.2](README.md) · [Overzicht](../../README.md)
