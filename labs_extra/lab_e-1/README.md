# Lab Extra.1 – Bash-script maken (`aftelscript.sh`)

| | |
|---|---|
| **Dag** | 5 |
| **Examen** | 102-500 |
| **Hoofdstuk** | H9 Writing Scripts |
| **Exam objectives** | 107.2 |
| **Duur** | 30 minuten |
| **Werkvorm** | Individueel, met sudo |
| **Naslag** | Sybex LPIC-1 Study Guide, 5e editie, p. 509–515 |

## Doel van de opdracht
In deze opdracht maak je een interactief Bash-script in Linux dat een timer/aftelklok simuleert. Je leert hierbij hoe je werkt met variabelen, gebruikersinvoer, argumenten, lussen (`while`) en basiscommando's in de terminal.

---

## Functionele eisen
Maak een bestand met de naam `aftelscript.sh` in de root van deze repository dat aan de volgende voorwaarden voldoet:

1. **Invoer van de tijd:**
   - De gebruiker kan het aantal seconden direct als argument meegeven bij het starten van het script (bijvoorbeeld: `./aftelscript.sh 10`).
   - Geeft de gebruiker geen argument mee? Dan vraagt het script interactief: *"Vanaf hoeveel seconden wil je aftellen?"*
2. **Validatie (foutafhandeling):**
   - Het script controleert of de invoer een geldig positief geheel getal is.
   - Bij ongeldige invoer (zoals letters of negatieve getallen) geeft het script een duidelijke foutmelding en sluit het direct af met exit-code `1`.
3. **Het aftellen:**
   - Het script toont elke seconde het overgebleven aantal seconden op het scherm.
   - Tussen elke stap zit een pauze van exact 1 seconde.
4. **Eindmelding:**
   - Zodra de teller op `0` staat, verschijnt de melding: *"Klaar! De tijd is om!"*

---

## Technische eisen
- Het script begint met de juiste shebang (`#!/bin/bash`).
- Het bestand heeft de juiste uitvoer-rechten (`chmod +x aftelscript.sh`) en deze rechten zijn meegecommit in Git.
- De code is overzichtelijk opgebouwd en voorzien van korte commentaarregels (`#`) die uitleggen wat de belangrijkste stappen doen.

---

## Voorbeeld van de werking in de terminal

```text
$ ./aftelscript.sh 3
Start met aftellen vanaf 3...
3...
2...
1...
Klaar! De tijd is om!
```

---

## GitHub Classroom Checklist
Vink de onderstaande stappen af voordat je jouw opdracht definitief inlevert (gebruik `[x]` in Markdown):

- [ ] Het bestand heet exact `aftelscript.sh` en staat in de hoofdmap van de repository.
- [ ] Het script is uitvoerbaar gemaakt met `chmod +x aftelscript.sh`.
- [ ] Het script werkt zowel met een meegegeven argument (`./aftelscript.sh 5`) als interactief (`./aftelscript.sh`).
- [ ] Ongeldige invoer (tekst, lege invoer of negatieve getallen) wordt netjes afgevangen met exit-code `1`.
- [ ] Alle wijzigingen zijn gecommit en gepusht naar de `main` branch van deze GitHub-repository.

---

## Automatisch testen (GitHub Actions)
Deze repository is voorbereid op automatische controle via **GitHub Actions**. Zodra je jouw code pusht naar GitHub, worden automatisch de volgende checks uitgevoerd:

1. **Bestandscontrole:** Bestaat `aftelscript.sh` en heeft het bestand uitvoer-rechten (`-x`)?
2. **Shebang-controle:** Begint regel 1 met `#!/bin/bash`?
3. **Foutafhandelingstest:** Geeft `./aftelscript.sh abc` en `./aftelscript.sh -5` een foutmelding én exit-code `1`?
4. **Functionele test:** Telt `./aftelscript.sh 2` correct af en eindigt de uitvoer met `Klaar! De tijd is om!` en exit-code `0`?

> **Tip voor docenten:** Voeg een workflowbestand toe onder `.github/workflows/classroom.yml` om bovenstaande checks automatisch bij elke `push` te draaien.

---

## Optionele bonusuitdagingen
Klaar met de basisopdracht? Probeer dan een van deze uitbreidingen:

- **Minuten en seconden:** Laat de gebruiker minuten invoeren en reken dit om naar seconden, of toon de afteltijd in `MM:SS`-formaat.
- **Geluidssignaal:** Laat de terminal een piepje geven zodra de tijd om is (`echo -e "\a"`).
- **Kleuren:** Geef de laatste 3 seconden in het rood weer met behulp van ANSI-kleurcodes.

## Antwoorden

Probeer de opdrachten eerst zelf. De uitwerkingen staan in [answers.md](answers.md).

---

[← Lab Extra.1](../lab_e-1/README.md) · [← Overzicht](../../README.md)