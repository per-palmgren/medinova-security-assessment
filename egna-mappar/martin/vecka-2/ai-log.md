# AI-logg, Martin Clarensius, ITSX26 kurs 3, vecka 2

## Verifiering och beslut, vecka 2

- **Verifieringsmetod:** Claude jämförde med AEU-loggen, mötesanteckningarna och mötessammanfattningen, kursens material om dataflöden och filerna i repot, och granskade bilderna efter varje ändring.
- **Godtaget:** gruppens godkända dataflödesbild som utgångspunkt, nuläget och önskat läge som två bilder, tabellen med hot och möjliga lösningar samt de nya frågorna U-035 och U-036 i AEU-loggen.
- **Avvisat:** att Claude lägger filer direkt på GitHub (det ska läggas in i VS Code så att jag pushar själv) och att bygga bilden på ett enskilt dokument i stället för allt material om fallet.
- **Inte kontrollerat:** att hoten och förbättringsförslagen stämmer för MediNova (de är hypoteser och förslag, inget är testat) samt om gruppen har tagit ställning till vägen för provsvaren (DF-05).

## Loggen

Tiderna är svensk tid.

## Måndag 14 december 2026

Utkast skrivet av Claude (AI) utifrån dagens chatt.

- Student och ägare: Martin Clarensius
- Verktyg: Claude

Exakta klockslag per fråga gick inte att få fram. Det som går att säga är att Boiler Room pågick 08:00–12:00, att bilderna för nuläge och önskat läge sparades i VS Code före 12:58, att STRIDE-filerna sparades 13:31 och att chatten avslutades cirka 13:34.

### Före 12:58 – Läget under Boiler Room och lärarens fråga om båda riktningarna
- Syfte: förstå vad passet gick ut på och hur vi följer modellen i båda riktningarna.
- Min fråga: Vad ska vi göra idag, var jag ska börja, vad läraren menade med båda riktningarna, och om vi bara ska anta att personal loggar in innan journalen.
- Output: Claude beskrev dagens uppgifter (två flöden, förtroendegränser, tre luckor), pekade ut att svaren tillbaka saknades i vår modell och att pilen från personal till journalsystemet saknade inloggning. Claude föreslog formuleringar och poster till AEU-loggen.

### Före 12:58 – Nytt diagram efter gruppens ändringar, granskning och utrustning
- Syfte: få ett nytt dataflödesdiagram efter det gruppen kommit fram till.
- Min information: gruppens ändringar av DF-05, DF-09, DF-11, DF-12 och DF-16, zonindelning som i kurs 2 och att IT-leverantören bara når journalsystemet via en admininloggning.
- Min fråga: ett nytt diagram, om Claude hade förbättringsförslag eller anmärkningar, en bild med den uppkopplade utrustningen och var vi har skrivit att den är uppkopplad.
- Output: Claude ritade diagrammet utifrån vår .dot-fil, påpekade att utrustningen saknades och att kontoregistret normalt inte skickar något vidare, och angav var i repot utrustningen nämns. 

### Före 12:58 – Annan grupps stil och hela modellen med administratörer
- Syfte: se hur vår modell skulle se ut i en annan grupps stil och få med fler administratörer.
- Min fråga: en bild i samma stil som den andra gruppen, hur hela vår modell skulle se ut så, om admin bara ska nå journalsystemet och hur det ser ut om Claude följer sitt förslag med internt IT-team och IT-leverantör.
- Output: Claude ritade vägen för provsvar dit och tillbaka och hela modellen, och föreslog två administratörer med streckade pilar eftersom vi inte vet vem som når vad.

### Före 12:58 – Ändringar av den godkända bilden
- Syfte: göra bilden klar för gruppen.
- Min fråga: ta bort frågorna från bilden eftersom de finns i AEU-loggen, skriva DF-01 och så vidare under flöden, flytta listorna närmare varandra, ta bort "utkast" eftersom gruppen godkänt den, byta till tydligare typsnitt, skriva ut alla externa parter men bara det som sagts i materialet, och utgå från allt material om fallet.
- Output: Claude ändrade bilden och filerna i min mapp i VS Code (bytte till Arial, tog bort "utkast", lade till 1177, primärvården, sekundärvården, Försäkringskassan, regionerna och en ruta för tillsyn utan pil). Claude gjorde ingen commit eller push.

### Före 12:58 – Vägen för provsvaren, nuläge och önskat läge
- Syfte: avgöra hur provsvaren ska ritas och få en bild på nuläget och en på önskat läge.
- Min fråga: om vår modell är säkrare än kursmaterialet, hur det ser ut om man följer materialet, om vi ska bygga efter nuläget eller förbättringar, bilder för nuläget och önskat läge, om vi ska ha en backupserver i önskat läge.
- Output: Claude visade att kursmaterialet går patient, portal, journalsystem, databas och tillbaka, utan konton på vägen, och rekommenderade att rita DF-05 så. Gruppens godkända modell ändrades inte. Claude ritade två bilder (sju förbättringar, sedan en åttonde om säkerhetskopiering med DF-19).

### Mellan 12:58 och 13:34 – STRIDE inför onsdag
- Syfte: förbereda onsdagens STRIDE-workshop.
- Min fråga: vad "scope" betyder, hur man ska kunna svara på STRIDE-frågorna utifrån nuläget, att tabellen ska ha dataflöde, möjliga hot och det vi inte vet med fråga och U-nummer, en kolumn med möjliga lösningar, var tabellen ska ligga, vad mer som behövs till onsdag, att lägga in U-035 och U-036 och komplettera U-009 och U-020 i AEU-loggen, om "två saker som kan gå fel" betyder möjliga hot.
- Output: Claude förklarade avgränsningen (DF-01 till DF-07), skrev tabellen med sex hot och möjliga lösningar och kopplade frågorna till poster i AEU-loggen. 
