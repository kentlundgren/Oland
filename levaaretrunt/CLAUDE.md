# CLAUDE.md – levaaretrunt

Version 1.2 · 2026-12-18 · Kent Lundgren

Arbetsregler för underprojektet *Kan Öland leva året runt?*. Reglerna för hela mappen står i [CLAUDE.md](../CLAUDE.md) i roten och gäller också här. Läs den först.

## Inriktning

Huvudfrågan är hur Öland kan leva året runt. Tre teman:

1. **Turism:** gästnätter, säsong, lönsamhet och besöksnäringens strategier.
2. **Helårsboende:** befolkning, ålder, flyttning, bostäder och arbete.
3. **Kommunernas ekonomi:** vad turismen ger och kostar Borgholm och Mörbylånga.

Öland är två kommuner, Borgholm i norr och Mörbylånga i söder. Redovisa dem var för sig när det går. De utvecklas olika.

## Begrepp

- **Gästnatt:** en person som övernattar en natt. Tio personer i två nätter är tjugo gästnätter.
- **Kommersiella gästnätter:** hotell, stugby, vandrarhem, camping och privata stugor och lägenheter som förmedlas kommersiellt (SoL). Övernattning i eget fritidshus ingår inte.
- **Sommar:** juni till augusti. **Utanför sommaren:** övriga nio månader. Skriv ut månaderna om en källa delar in året på annat sätt.
- **Kostnadstäckningsgrad:** skatteintäkter från turism delat med turismrelaterade kostnader.

## Källor

Kontrollerade 2026-12-18.

| Källa | Ger | Tänk på |
|---|---|---|
| [Tillväxtverket, Inkvarteringsstatistik 2025](https://tillvaxtverket.se/download/18.7cc6aa6319e368565ec2786e/1779173282252/Inkvartering_2025.pdf) | Gästnätter i riket och per län | Kalmar län är inte Öland. Rapporten har inga siffror per kommun. |
| [Tillväxtverkets statistikportal, Inkvartering](https://tillvaxtdata.tillvaxtverket.se/statistikportal#page=72b01aa0-1d4a-425c-8684-dbce0319b39e) | Gästnätter per kommun och månad | Välj nivå Kommun och period. Öppnas i webbläsare. Airbnb ingår inte. |
| [Tillväxtverket, Turismräkenskaper på läns- och kommunnivå](https://tillvaxtverket.se/download/18.765cee1a19e8cb76dc0c4f23/1780992533356/turismrakenskaper-lans-kommunniva-2025.pdf) | Turismkonsumtion, sysselsättning och förädlingsvärde | Bygger på en modell. Fritidshusens konsumtion är uppskattad. |
| [SCB, folkmängd efter region och ålder](https://www.statistikdatabasen.scb.se/sq/79718) | Befolkning per kommun och ålder 1968–2024 | År 2025 ligger i egna tabeller med små slumpmässiga avvikelser (CKM). Länkarna finns i källistan i `index.html`. |
| [Visita, rapport november 2025](https://visita.se/app/uploads/2025/12/Rapport_Nar-gasten-betalar-mer-an-notan_november2025.pdf) | Turismens skatteintäkter och kostnader i Borgholm 2023 (tabell 4, s. 18) | Visita är branschorganisation och part i frågan. Äldreomsorg och utbildning ingår inte i kostnaderna. |
| [Region Kalmar län, Besöksnäringsstrategi 2030](https://utveckling.regionkalmar.se/globalassets/utvecklingsomraden/besoksnaring/besoksnaringsstrategi-2022-2030/besoksnaringsstrategi-2030-kalmar-lan.pdf) | Länets mål, bland annat fler besökare september till maj | Målen saknar siffror. |

## Siffror att utgå från

Utgångspunkten är [ett Facebookinlägg av Marcus Carlsson, 2026-12-16](https://www.facebook.com/marcus.carlsson17/posts/pfbid02q9Wz7FaWqEuyBa56GAx8DED3cWfpf9qt3NvQjYmsGEPxkkkCiLKPMh1UCg7ZPdwLl) (skärmbilden `Marcus_Carlsson_261216.jpg` ligger bara i den lokala undermappen). Inlägget är en debattext av en företagare på ön, inte en grundkälla. Hänvisa till grundkällan.

| Uppgift i inlägget | Läge |
|---|---|
| Borgholm 2023: 134 mnkr i skatteintäkter från turism, 58 mnkr till andra kommuner, 39 mnkr netto | Stämmer med Visita, tabell 4. Kostnaderna är 38 mnkr. |
| Drygt fyra av tio gästnätter i Sverige på sommaren | Stämmer med Tillväxtverket: cirka 43 % år 2025. |
| 100 000 fler gästnätter är 45 % fler, cirka 370 per dygn | Räkningen stämmer, givet 220 000 gästnätter i dag. |
| 1,48 miljoner gästnätter på Öland, 85 % på sommaren | Stämmer för 2024 enligt statistikportalen. År 2025 var det 1,44 miljoner. Andelen 85 % gäller 2025. |
| Rekommendationsbetyg 62, 59 och 52 | Inte kontrollerat mot grundkälla. |
| Befolkning, medelålder, födda och döda samt bostäder | Stämmer med SCB. Nybyggda bostäder 2016–2025: 456 i Borgholm och 772 i Mörbylånga. Uppgiften om äldreboendet är inte kontrollerad. |
| Strategin "Hela Öland, hela året" | Dokumentet hittades inte vid en sökning. |

## Fallgropar

- **Öland, kommun eller län:** blanda inte ihop nivåerna. Kalmar län har tolv kommuner.
- **Skatteintäkter:** turistens inköp ger kommunen inkomstskatt bara från dem som är skrivna där.
- **Parter i frågan:** branschorganisationer, kommuner och företagare har egna intressen. Skriv vem som säger vad.
- **Små tal:** födda och döda i Borgholm varierar mycket mellan enskilda år. Visa flera år.

## När siffror ändras

Ändra i objektet DATA i `index.html` och i löptexten, nyckeltalen och jämförelsetabellen på samma gång. Ändras gästnätterna eller andelen 85 %: ändra också i `og-bild.html` och spara en ny `og-bild.png`.
