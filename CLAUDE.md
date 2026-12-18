# CLAUDE.md – Oland

Version 2.1 · 2026-12-18 · Kent Lundgren

Arbetsregler för mappen och repot Oland, som samlar flera underprojekt om Öland. Den här filen är originalet. Gör ändringar här och höj versionsnumret.

## Mappen och Claude-projektet

- **Mappen** är den här mappen på Kents dator: `C:\Users\kentl\OneDrive\AI\Cursor\Intressen\Oland`. Den är kopplad till GitHub-repot `kentlundgren/Oland`, grenen `main`.
- **Projektet** är Claude-projektet i molnet, [Om Öland, en ö i Sverige](https://claude.ai/project/01a2899e-9ea2-71fa-9090-3a5c279e1600), med chattar, projektinstruktioner, dokument och minne. Där pekar dokumentet `claude/om-projektet.md` tillbaka hit.
- De två synkas inte. Säg alltid i vilken av dem en fil eller ändring hamnade.
- Uppdelningen följer regel 18 i Kents skill `kent-meta-regler` (claude.ai → Anpassning → Skills → kent-meta-regler).

## Underprojekt

Varje underprojekt ligger i en egen undermapp med `index.html`, `README.md`, `CLAUDE.md` och `AGENTS.md`.

| Undermapp | Innehåll |
|---|---|
| [levaaretrunt/](./levaaretrunt/) | Kan Öland leva året runt? Turism, helårsboende och kommunernas ekonomi |

- **Den här filen** har de regler som gäller hela mappen. Ämnets begrepp, källor och siffror står i undermappens `CLAUDE.md`. Läs båda.
- **Ett nytt underprojekt** får en undermapp med kort namn i små bokstäver, utan å, ä, ö och mellanslag. Lägg till det i tabellen här, i `README.md` och på startsidan `index.html`.

## Skrivande och källhänvisning

- Svenska, med förkortningar förklarade första gången.
- Källor i Harvardform enligt skillen `kent-referens` (i Claude Code: `kent-referens-skill`).
- Förslag på svar till andras inlägg följer skillen `kent-respons`. Svaret i chatten börjar alltid med att återge inlägget: den direkta länken till inlägget allra först, sedan källan och innehållet punkt för punkt. Saknas länken, fråga efter den. Därefter kommer flera olika förslag.
- Ange att egna summeringar är egna beräkningar och inte kvalitetssäkrade.
- Hitta inte på siffror eller källor. Saknas en uppgift, skriv det.

## Filer och git

- Repot är publikt. Andras texter och skärmbilder ska inte pushas utan att Kent har bestämt det. De undantas i `.gitignore`.
- Versionsrad överst i egna dokument: `Version X.Y · ÅÅÅÅ-MM-DD · Kent Lundgren`.
- Kod i HTML, CSS och JavaScript kommenteras i detalj.
- Kent granskar, committar och pushar själv i Cursor.
