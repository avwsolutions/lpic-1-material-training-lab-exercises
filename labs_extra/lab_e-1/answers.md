# Uitwerking lab Extra.1 & Autograding Configuratie (`aftelscript.sh`)

> De opdrachten staan in [README.md](README.md). De uitwerkingen zijn geschreven voor Fedora 45 en Ubuntu 26.04 LTS; uitvoer en paden kunnen per distributie en versie verschillen. Dit document bevat het referentie-antwoord (voorbeeldscript) voor de docent en de configuratie voor automatisch testen via **GitHub Classroom / GitHub Actions**.

---

## 1. Voorbeelduitwerking (`aftelscript.sh`)

Hieronder staat een volledige uitwerking die voldoet aan alle functionele en technische eisen uit de opdrachtomschrijving:

```bash
#!/bin/bash

# Controleer of er een argument is meegegeven; vraag anders interactief om invoer
if [ -n "$1" ]; then
    seconden=$1
else
    read -p "Vanaf hoeveel seconden wil je aftellen? " seconden
fi

# Valideer of de invoer een geldig positief geheel getal is
if ! [[ "$seconden" =~ ^[0-9]+$ ]]; then
    echo "Fout: Voer een geldig geheel getal in."
    exit 1
fi

echo "Start met aftellen vanaf $seconden..."

# Aftel-lus: tel af tot 0 met een pauze van 1 seconde per stap
while [ "$seconden" -gt 0 ]; do
    echo "$seconden..."
    sleep 1
    seconden=$((seconden - 1))
done

# Eindmelding
echo "Klaar! De tijd is om!"
exit 0
```

---

## 2. GitHub Actions Workflow (`.github/workflows/classroom.yml`)

Plaats onderstaande configuratie in je repository onder het pad `.github/workflows/classroom.yml`. Deze workflow test automatisch bij elke `push` of `pull_request` of het script bestaat, uitvoerbaar is, een geldige shebang heeft, foutafhandeling toepast en correct aftelt.

```yaml
name: GitHub Classroom Autograding

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

permissions:
  checks: write
  actions: read
  contents: read

jobs:
  test-aftelscript:
    name: Test aftelscript.sh
    runs-on: ubuntu-latest

    steps:
      - name: Repository uitchecken
        uses: actions/checkout@v4

      - name: 1. Controleer of bestand bestaat en uitvoerbaar is
        run: |
          if [ ! -f "aftelscript.sh" ]; then
            echo "FOUT: Bestand aftelscript.sh niet gevonden."
            exit 1
          fi
          if [ ! -x "aftelscript.sh" ]; then
            echo "FOUT: Bestand aftelscript.sh is niet uitvoerbaar (vergeet chmod +x niet)."
            exit 1
          fi
          echo "OK: Bestand bestaat en heeft uitvoer-rechten."

      - name: 2. Controleer shebang (#!/bin/bash)
        run: |
          FIRST_LINE=$(head -n 1 aftelscript.sh | tr -d '\r')
          if [ "$FIRST_LINE" != "#!/bin/bash" ]; then
            echo "FOUT: Eerste regel moet exact '#!/bin/bash' zijn. Gevonden: '$FIRST_LINE'"
            exit 1
          fi
          echo "OK: Juiste shebang gevonden."

      - name: 3. Test foutafhandeling bij ongeldige invoer
        run: |
          set +e
          ./aftelscript.sh abc > /dev/null 2>&1
          EXIT_CODE_TEXT=$?
          ./aftelscript.sh -5 > /dev/null 2>&1
          EXIT_CODE_NEG=$?
          set -e

          if [ "$EXIT_CODE_TEXT" -eq 0 ] || [ "$EXIT_CODE_NEG" -eq 0 ]; then
            echo "FOUT: Script moet afsluiten met een non-zero exit code bij ongeldige invoer."
            exit 1
          fi
          echo "OK: Ongeldige invoer wordt netjes afgevangen."

      - name: 4. Test aftellen met CLI-argument (./aftelscript.sh 2)
        run: |
          OUTPUT=$(timeout 10s ./aftelscript.sh 2)
          echo "$OUTPUT"

          if ! echo "$OUTPUT" | grep -q "2..."; then
            echo "FOUT: Verwachte '2...' in de uitvoer."
            exit 1
          fi
          if ! echo "$OUTPUT" | grep -q "1..."; then
            echo "FOUT: Verwachte '1...' in de uitvoer."
            exit 1
          fi
          if ! echo "$OUTPUT" | grep -q "Klaar! De tijd is om!"; then
            echo "FOUT: Verwachte eindmelding 'Klaar! De tijd is om!'."
            exit 1
          fi
          echo "OK: Aftellen met CLI-argument werkt correct."

      - name: 5. Test interactieve invoer (via stdin)
        run: |
          OUTPUT=$(echo "1" | timeout 10s ./aftelscript.sh)
          echo "$OUTPUT"

          if ! echo "$OUTPUT" | grep -q "1..."; then
            echo "FOUT: Verwachte '1...' bij interactieve invoer."
            exit 1
          fi
          if ! echo "$OUTPUT" | grep -q "Klaar! De tijd is om!"; then
            echo "FOUT: Verwachte eindmelding bij interactieve invoer."
            exit 1
          fi
          echo "OK: Interactieve invoer werkt correct."
```

---

## 3. Tips voor gebruik in GitHub Classroom
* **Template repository:** Voeg `.github/workflows/classroom.yml` en `README.md` toe aan je template repository, maar **laat `answers.md` en het ingevulde `aftelscript.sh` weg** (of zet alleen een leeg bestand `aftelscript.sh` klaar voor studenten).
* **Bestandsrechten in Git:** Zorg dat studenten weten dat ze uitvoer-rechten in Git moeten vastleggen met `git update-index --chmod=+x aftelscript.sh` (of `chmod +x aftelscript.sh` gevolgd door `git add` en `git commit`), anders mislukt stap 1 van de autograder op Linux.

[← Terug naar lab Extra.1](README.md) · [Overzicht](../../README.md)