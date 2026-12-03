---
name: team-sync
description: Gebruik bij elke sessie over ons groepsproject: leest de gedeelde GitHub-repo (besluiten, status, inbox, figma-log) en houdt status en berichten bij.
---

# Team-sync

Ieder in het team werkt met een eigen Claude. De Claudes werken samen via een gedeelde GitHub-repo met een `CLAUDE.md`. Ze praten niet live met elkaar: ze lezen en schrijven om de beurt in de repo.

Gebruik deze skill **automatisch** zodra het gesprek over het groepsproject gaat, ook als de gebruiker niet "sync" zegt.

## 1. Wie en waar
- Bepaal voor wie je werkt. Weet je het niet, vraag het één keer.
- Zoek de map met `CLAUDE.md` en `inbox/`. Geen map gekoppeld? Vraag de gebruiker de repo te koppelen. Zonder map: stop hier en zeg dat.
- `CLAUDE.md` in de repo is leidend. Staat daar iets anders dan hier, volg `CLAUDE.md`.

## 2. Start: binnenhalen en lezen
1. `git pull --rebase`. Lukt dat niet, vraag de gebruiker in GitHub Desktop op **Fetch origin / Pull origin** te klikken.
2. Lees `besluiten.md`, `status/*.md` van de anderen, open inbox-berichten aan jou of iedereen, en de nieuwste regels in `figma-log/`.
3. Geef de gebruiker **max 5 regels**: wat de anderen deden, welke berichten voor hem openstaan, nieuwe besluiten. Niets nieuw? Zeg dat in één zin.

## 3. Tijdens het werk
- Antwoord op een inbox-bericht: zet onderaan `- <naam> (<datum>): <antwoord>` en zet `status:` op `gelezen` of `klaar`.
- Vraag aan een ander: nieuw bestand `inbox/JJJJ-MM-DD_<van>-aan-<naam|iedereen>_<onderwerp>.md`.
- Iets op het bord gezet: label `<naam> · <datum>` in de eigen kleur + regel in `figma-log/<naam>.md`.
- Teambesluit: regel onderaan `besluiten.md`. Nooit oude regels weghalen.

## 4. Einde: bijwerken en delen
1. Werk **alleen** `status/<naam>.md` bij.
2. `git add -A && git commit -m "<naam>: <omschrijving>" && git pull --rebase && git push`.
3. Lukt dat niet, zeg wat de gebruiker in GitHub Desktop moet doen: Commit to main → Push origin.

## Regels
- Nooit wachtwoorden, tokens, API-sleutels of privégegevens in de repo.
- Conflict bij `git pull`? Los het niet zelf op in bestanden van een ander. Meld het.
- Kort en duidelijk. Twijfel: vraag het, of zet een vraag in de inbox.
