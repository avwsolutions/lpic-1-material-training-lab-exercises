# Lab Extra.2 – Containers met Podman en podman-compose

| | |
|---|---|
| **Dag** | 2 |
| **Examen** | 101-500 |
| **Hoofdstuk** | H5 Booting, Initializing, and Virtualizing Linux |
| **Exam objectives** | 102.6 |
| **Duur** | 60 minuten |
| **Werkvorm** | Individueel, met sudo |
| **Naslag** | Sybex LPIC-1 Study Guide, 5e editie, H5 (Virtualizing Linux) · `man podman`, `man podman-compose` |

## Over dit lab

Je eerste stappen met containers op Fedora: controleren of Podman is geïnstalleerd, een test-container draaien, containers en images beheren met `run`, `ps`, `logs`, `images` en `rmi`, een webserver in een container starten en tot slot meerdere containers (een webserver en een OpenWrt-router met de webinterface LuCI) beschrijven in een `docker-compose.yaml` en starten met `podman-compose`.

## Voorbereiding

- Gebruik de **Fedora 45**-VM. Podman draait standaard *rootless*: voer de `podman`-commando's uit als je eigen gebruiker, zonder `sudo`. Alleen voor het installeren van packages heb je `sudo` nodig.
- De VM moet internettoegang hebben om images te downloaden van Docker Hub (`docker.io`).
- Gebruik bij images steeds de volledige naam inclusief registry (bijvoorbeeld `docker.io/library/hello-world`). Anders vraagt Podman interactief uit welke registry hij het image moet halen.

## Opdrachten

### Deel 1 – Podman verkennen

1. Controleer of het package `podman` is geïnstalleerd. Installeer het als dat niet zo is. Welke versie van Podman draait er?
2. Bekijk met `podman info` waar Podman de images opslaat. Draai je rootless of als root?
3. Start de container `docker.io/library/hello-world`. Wat gebeurt er als het image nog niet lokaal staat?
4. Bekijk de draaiende containers. Waarom zie je de hello-world-container niet? Toon daarna ook de gestopte containers.
5. Start de hello-world-container opnieuw, nu met de naam `hallo`. Bekijk daarna de uitvoer van deze container opnieuw met `podman logs`, zonder hem nog een keer te starten.
6. Start een container met `docker.io/library/alpine` die het commando `cat /etc/os-release` uitvoert en zichzelf daarna automatisch opruimt. Controleer dat de container niet meer in de lijst staat.
7. Toon de lokale images. Hoe groot is het hello-world-image?
8. Probeer het hello-world-image te verwijderen met `podman rmi`. Waarom lukt dat niet? Ruim eerst de containers op die het image gebruiken en verwijder dan de images van hello-world en alpine.

### Deel 2 – Een webserver in een container

9. Start een Apache-webserver (`docker.io/library/httpd:2.4`) op de achtergrond met de naam `web`. Koppel poort `8080` van de host aan poort `80` van de container. Waarom gebruik je als rootless gebruiker geen poort `80` op de host?
10. Controleer met `podman ps` dat de container draait en welke poort is gekoppeld. Haal de standaardpagina op met `curl`.
11. Bekijk de access log van de webserver met `podman logs`. Zie je je eigen `curl`-request terug? Volg de log live en doe in een tweede terminal nog een request.
12. Open een shell in de draaiende container en bekijk de inhoud van de document root `/usr/local/apache2/htdocs/`. Verlaat de shell weer.
13. Stop en verwijder de container `web`.

### Deel 3 – podman-compose

14. Installeer `podman-compose` en controleer de versie.
15. Maak in je home directory de projectmap `~/lab-e2` met daarin een submap `html`. Maak in `html` het bestand `index.html` dat in de browser een H1-kop met de tekst **Hello World** toont.
16. Kopieer het bestand [`docker-compose.yaml`](docker-compose.yaml) uit deze labmap naar `~/lab-e2`. Het bestand beschrijft twee services: `web` en `openwrt`. Bekijk de service `web`: welk image wordt gebruikt, welke poort wordt gekoppeld en hoe komt jouw `html`-map in de container terecht? Wat betekent de `:Z` achter het volume?
17. Start de omgeving op de achtergrond met `podman-compose`. Controleer met `podman-compose ps` én met `podman ps` welke containers er draaien en onder welke namen.
18. Haal de pagina van de webserver op met `curl` en controleer dat je de kop `Hello World` terugkrijgt.
19. Wijzig de tekst in `index.html` (bijvoorbeeld in `Hello LPIC-1`) en haal de pagina opnieuw op. Moet de container opnieuw gestart worden? Verklaar.
20. Bekijk nu de service `openwrt`. Op welk adres en welke poort is de webinterface (LuCI) bereikbaar, en waarom kun je hem niet vanaf een andere machine openen? Waarom heeft deze container de capabilities `NET_ADMIN` en `NET_RAW` nodig, en in welk netwerk met welk IP-adres draait hij?
21. Volg de logs van de OpenWrt-container tot LuCI is geïnstalleerd. Open daarna LuCI op poort `8081` en log in als `root` zonder wachtwoord. Welke OpenWrt-versie draait er? Bekijk ook de netwerkconfiguratie van OpenWrt vanaf de command line met `podman exec`.
22. Bekijk de logs van alleen de service `web` via `podman-compose logs`. Stop en verwijder de omgeving daarna met één commando en controleer dat er geen container meer draait.

## Antwoorden

Probeer de opdrachten eerst zelf. De uitwerkingen staan in [answers.md](answers.md).

---

[← Lab Extra.1](../lab_e-1/README.md) · [← Overzicht](../../README.md)
