# Claude-teamgeheugen (sjabloon)

_Gedeeld door Olle Terpstra (CMD AI-Design 26/27), gebaseerd op hoe ons team werkte in het opdrachtgeversproject (nov–dec 2026). Vrij te gebruiken en aan te passen._

## Wat is dit?
Werk je in een groep en heeft ieder een eigen AI (zoals Claude)? Dan weten die AI's niets van elkaar. Jouw Claude weet niet wat de Claude van je teamgenoot gisteren deed.

Deze map lost dat op. Het is een **gedeeld geheugen** in GitHub. Elke Claude leest het aan het begin van een sessie en schrijft erin aan het eind. De Claudes praten niet live met elkaar, ze lezen en schrijven om de beurt.

| Bestand / map | Wat staat erin |
|---|---|
| `CLAUDE.md` | De afspraken die elke Claude eerst leest |
| `WERKWIJZE.md` | Dezelfde afspraken, maar voor mensen |
| `besluiten.md` | Wat jullie samen besloten (alleen toevoegen, nooit weghalen) |
| `status/<naam>.md` | Per persoon: waar ben ik mee bezig, wat heb ik nodig |
| `inbox/` | Berichten aan elkaar (open → gelezen → klaar) |
| `figma-log/` | Per persoon: wat heb ik op het FigJam-bord veranderd |
| `context/` | Samenvattingen: opdracht, feedback, onderzoek |
| `skills/team-sync/` | Een skill, zodat je Claude dit uit zichzelf doet |

## Wat heb je eraan?
- **Je Claude weet wat je groep deed.** Je zegt "sync" en hoort in 5 regels wat je teamgenoten deden en wat ze van jou vragen. Je hoeft niets opnieuw uit te leggen.
- **Afspraken raken niet kwijt.** Wat jullie besloten, staat met datum, reden en naam in `besluiten.md`, en niet ergens in een groepschat.
- **Je eigen aandeel is zichtbaar.** Elke commit, status en sticky heeft een naam. Voor Portflow kun je precies laten zien wat jij deed en wat de groep deed.
- **Werk raakt niet kwijt.** Prototypes, onderzoek en samenvattingen staan op één plek, met de geschiedenis erbij.
- **Minder appjes.** Een vraag aan een teamgenoot zet je in de inbox. Zijn of haar Claude ziet hem bij de volgende sync.

## Zo begin je (± 20 minuten)
1. **Maak je eigen kopie.** Eén persoon uit je groep klikt bovenaan deze pagina op de groene knop **Use this template** → **Create a new repository**, kiest een naam en zet hem op **Private**. Daarna nodigt hij of zij de anderen uit (Settings → Collaborators → Add people).
2. **Vul de namen in.** Vervang in `CLAUDE.md` en `WERKWIJZE.md` overal `<naam1>`, `<naam2>`, `<naam3>` door jullie namen, en kies ieder een kleur voor het bord.
3. **Koppel de repo aan je Claude.** In Claude Code: open de map. In de Claude-app: koppel de gecloonde map, of koppel GitHub.
4. **Zeg "sync".** Je Claude leest `CLAUDE.md`, haalt de nieuwste versie op en vertelt in max 5 regels wat er nieuw is.
5. **Klaar? Zeg "sync en push".** Je Claude werkt je status bij en deelt je werk.
6. **(Optioneel) Melding in Discord bij elke push.** Discord: kanaal → Integraties → Webhook maken → URL kopiëren. GitHub: repo → Settings → Webhooks → plak de URL met `/github` erachter, content type `application/json`. Deel die URL nergens anders.
7. **(Optioneel) De skill.** Zet `skills/team-sync/SKILL.md` als skill in je Claude-account, dan doet je Claude de sync ook als je het vergeet te vragen.

## Liever begeleid? Plak deze prompt in Claude

Open een nieuwe chat in de Claude-app, plak dit en vul de stukjes tussen [haken] in. Claude neemt je dan stap voor stap mee.

```
Help me stap voor stap een Claude-teamgeheugen op te zetten voor mijn projectgroep. Gebruik het sjabloon en de uitleg op https://github.com/OlleTerp/claude-teamgeheugen-sjabloon (lees README.md en WERKWIJZE.md).

Over mij: ik heet [naam]. Mijn groep: [namen]. Ik ben [degene die de repo aanmaakt / een teamgenoot die wordt uitgenodigd]. Ik werk op [Windows / Mac].

Zo wil ik dat je helpt:
1. Check eerst of ik een GitHub-account, GitHub Desktop en de Claude-app heb. Vraag één ding tegelijk.
2. Geef daarna steeds één stap. Noem de knoppen zoals ze op mijn scherm staan.
3. Wacht na elke stap tot ik "klaar" zeg of een screenshot stuur. Check of het goed ging en ga dan pas verder.
4. Ben ik niet degene die de repo aanmaakt? Sla dan het maken van de kopie en het uitnodigen over.
5. Wachtwoorden en codes vul ik zelf in; vraag daar niet naar.
6. Is de map gekoppeld aan deze chat? Lees dan CLAUDE.md, vul samen met mij onze namen, kleuren en FigJam-link in, en doe de eerste sync.
7. Sluit af met maximaal 5 regels over hoe ik er elke dag mee werk.
```

Tip: kun je een stap niet vinden, stuur Claude dan een screenshot van je scherm.

## Tips
1. **Spreek in de eerste les samen af** dat jullie dit gebruiken, en waarvoor: wat in de repo komt en wat op het bord of in de groepschat.
2. **Begin en eindig elke werksessie** met "sync" en "sync en push". Het kost een minuut en dan is iedereen bij.
3. **Leg elk besluit meteen vast,** met de reden erbij. Voor je ontwerpproces is het waarom het belangrijkste.
4. **Reageer binnen 2 dagen** op een inbox-bericht en zet het daarna op "klaar".
5. **Begin klein:** eerst alleen `besluiten.md` en `status/`, de inbox als jullie eraan gewend zijn.
6. **Gebruik het in Portflow:** link naar `besluiten.md` of je eigen commits als bewijs van je ontwerpproces en je eigen aandeel.

## Regels
- **Nooit** wachtwoorden, tokens, API-sleutels of privégegevens (van jezelf of je opdrachtgever) in de repo.
- Ruwe bestanden van een opdrachtgever alleen als het mag; anders een samenvatting in `context/`.
- Ieder schrijft alleen in zijn eigen statusbestand.

_AI-gebruik: dit sjabloon is met hulp van Claude opgeschoond uit onze eigen repo. De werkwijze en de keuzes komen uit ons team._
