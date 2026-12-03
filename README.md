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

## Wat werkte bij ons, en wat niet
Eerlijk, zodat jullie het beter kunnen doen.

**Werkte:**
- Het werk van iedereen stond op één plek, ook prototypes met uitleg. Je kon altijd terugzien wie wat deed (handig voor Portflow).
- Besluiten met datum, reden en naam: geen discussie meer over "wat hadden we ook alweer afgesproken?".
- Elke Claude begon met dezelfde kennis van het project.

**Werkte niet:**
- De eerste drie dagen was iedereen enthousiast, daarna werd het veel minder gebruikt.
- De meeste inbox-berichten bleven op "open" staan. Vragen aan elkaar bleven liggen.
- Statusbestanden werden weinig bijgewerkt.
- Na een week werd het FigJam-bord onze hoofdplek, en de repo vooral een archief.

**Tips:**
- Spreek **eerst samen** af waar je overlegt (bord, Discord, repo). Zet niet zelf een systeem neer en hoop dat de rest meedoet.
- Houd het klein: begin met alleen `besluiten.md` en `status/`. Voeg de inbox pas toe als jullie hem echt gebruiken.
- Spreek af: op een inbox-bericht reageer je binnen 2 dagen.

## Regels
- **Nooit** wachtwoorden, tokens, API-sleutels of privégegevens (van jezelf of je opdrachtgever) in de repo.
- Ruwe bestanden van een opdrachtgever alleen als het mag; anders een samenvatting in `context/`.
- Ieder schrijft alleen in zijn eigen statusbestand.

_AI-gebruik: dit sjabloon is met hulp van Claude opgeschoond uit onze eigen repo. De werkwijze en de keuzes komen uit ons team._
