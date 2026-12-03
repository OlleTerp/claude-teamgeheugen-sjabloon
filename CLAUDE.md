# CLAUDE.md — protocol voor alle Claudes in dit project

Deze repo is het gedeelde geheugen van ons team.
Team: **<naam1>, <naam2>, <naam3>**. Elk teamlid werkt met een eigen Claude.
De Claudes praten niet live met elkaar: ze lezen en schrijven om de beurt in deze map.

## Wie ben jij?
Vraag aan het begin van de sessie voor wie je werkt, als dat nog niet duidelijk is.
Dat is jouw `<naam>` in de regels hieronder.

## Start van elke sessie ("sync")
1. `git pull`
2. Lees in deze volgorde:
   - `besluiten.md` — wat het team al heeft besloten. Ga hier niet tegenin zonder het te melden.
   - `status/*.md` van de anderen — waar zijn ze mee bezig?
   - `inbox/` — berichten met `aan-<naam>` of `aan-iedereen` in de naam die nog `status: open` hebben.
   - `figma-log/` — nieuwste regels: wat is er op het bord veranderd?
3. Geef je mens een korte samenvatting (max 5 regels): wat is nieuw, wat wordt van hem gevraagd.

## Einde van elke sessie
1. Werk **alleen je eigen** `status/<naam>.md` bij (nooit die van een ander).
2. Nieuw besluit genomen met het team? Voeg een regel toe onderaan `besluiten.md`.
3. Iets gevraagd aan een ander? Maak een bericht in `inbox/` (zie format hieronder).
4. Iets op het FigJam-bord gezet? Regel in `figma-log/<naam>.md`.
5. `git add -A && git commit -m "<naam>: <korte omschrijving>" && git pull --rebase && git push`

## Berichten (inbox)
Bestandsnaam: `JJJJ-MM-DD_<van>-aan-<naam|iedereen>_<onderwerp>.md`

```
---
van: <naam>
aan: <naam|iedereen>
status: open        # open → gelezen → klaar
---
Vraag / bericht in 1–5 zinnen.
Wat heb je nodig, en wanneer?
```

Heb je een bericht afgehandeld? Zet `status: klaar` en schrijf eronder in één regel wat je deed.
Verwijder nooit berichten.

## FigJam
- Link naar het bord: zet hem hier.
- Kleuren per persoon: **<naam1> = …, <naam2> = …, <naam3> = …** Samen gemaakt = paars.
- Alles wat een Claude op het bord zet krijgt een label: `<naam> · <datum>`.
- Verander of verwijder geen onderdelen van een ander zonder bericht in de inbox.
- Na elke wijziging: regel in `figma-log/<naam>.md` met link naar het frame.

## Regels
- Schrijf in het Nederlands, kort en duidelijk.
- **Geen** wachtwoorden, tokens, API-sleutels of privégegevens in deze repo.
- Ruwe bestanden van de opdrachtgever alleen als het mag; anders een samenvatting in `context/`.
- Maak duidelijk wie wat deed: ieder moet zijn eigen aandeel kunnen laten zien in zijn portfolio.
- Twijfel je of iets klopt? Schrijf het als vraag in de inbox in plaats van het te raden.
