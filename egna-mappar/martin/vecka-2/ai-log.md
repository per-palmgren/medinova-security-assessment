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

## Onsdag 16 december 2026

Utkast skrivet av Claude (AI) utifrån dagens chatt.

- Student och ägare: Martin Clarensius
- Verktyg: Claude

För de två chattarna på förmiddagen gick det inte att få fram klockslag per fråga, bara när chattarna senast var aktiva.

### Före 11:34 – Samtal med MediNovas brandväggs- och nätverksansvarige
- Syfte: samla det som kom fram i klassens samtal med klienten.
- Mina frågor: sammanfatta samtalen med Robert så att jag kan dela med gruppen, hur många samtal vi haft, och vilka evidens och okända saker vi har efter samtalen.
- Output: Claude sammanfattade uttalandena (patientportal i DMZ, WAF, Entra ID, lokal Active Directory, leverantörskonton, auktorisering i journalsystemet) och skilde på klientens uttalanden, antaganden och okända saker. Jag bad Claude bortse från en röstinspelning som inte höll.

### Före 11:48 – Granskning av en annan grupps hot
- Syfte: ge kamratgranskning på en annan grupps fyra hot.
- Min fråga: vi skulle granska deras hot, och jag tänkte att vi inte har fått information om att patienterna har tvåfaktorsautentisering (deras T-02).
- Output: Claude jämförde med kursmaterialet, påpekade att källan inte verkade stämma, att personnummer inte står i lärarens diagram och att det borde vara en öppen fråga före åtgärden. Claude skrev ett förslag på kommentar till gruppen.

### 14:05–14:10 – Läget i gruppen och senaste main
- 14:05 Fråga: vad vi ska göra nu i gruppen. Output: Claude gick igenom repot och kursmaterialet och listade vad som var klart och vad som var kvar.
- 14:07 Fråga: hur jag hämtar senaste versionen av main. Output: git-kommandon.
- 14:07 Fråga: om Claude kunde göra det åt mig. Output: Claude hämtade main in i min gren utan konflikter och pushade inget.

### 14:30–14:40 – Avslutning och länk till hoten
- 14:30 Fråga: hur jag hämtar senaste main. Output: git-kommandot.
- 14:33 Fråga: om det fanns mer att göra i dag. Output: en lista (pusha, pull request, kamratgranskning, länk, AI-logg, läsning inför torsdag).
- 14:35 Mitt besked: vad som redan var gjort. Output: Claude kontrollerade att T-02 låg på main och att granskningen fanns under living-document/vecka-2.
- 14:36 och 14:37 Frågor: vem som hade länkat och vad Claude menade med att länka hoten. Output: Claude förklarade att kursmaterialet ber om en länk från Living Document.
- 14:39 Fråga: lägga in länken överst i loggen för antaganden, evidens och okända saker. Output: Claude lade in länkar till T-01, T-02 och mappen, utan commit eller push.
- 14:40 Fråga: skriva dagens AI-logg. Output: detta utkast.

## Torsdag 17 december 2026

Utkast skrivet av Claude (AI) utifrån dagens chatt.

- Student och ägare: Martin Clarensius
- Verktyg: Claude

För chatten på förmiddagen gick det inte att få fram klockslag per fråga, bara att den senast var aktiv 10:46.

### Före 10:46 – Läget i repot, frågor inför mötet och mitt hot
- Syfte: förbereda mötet och kunna presentera vårt arbete och mitt hot.
- Mina frågor: en summering av vad vi kommit fram till, öppna frågor att ställa på mötet, mitt hot T-02 på svenska och att hämta senaste main.
- Output: Claude summerade repot, skrev tio öppna frågor, översatte mitt hot (T-02) på svenska och hämtade main in i min gren utan konflikter.

### Före 10:46 – Regelverk och informationsklassning
- Syfte: förstå vilka regler som kan gälla för MediNova.
- Mina frågor: vad som gäller för mindre företag enligt cybersäkerhetslagen, vad GDPR är, vilken typ av regelverk GDPR, NIS2, DORA, PCI DSS, CER, CRA och ISO 27001 är, om MediNova måste följa dem och lärarens motfråga om klass 2 eller klass 3. Jag bad också om en sammanfattning av dagen i olika längd och svårighetsgrad.
- Output: Claude förklarade regelverken och gav en preliminär bedömning (GDPR gäller, NIS2 troligen, CER okänt, PCI DSS beror på korthanteringen, CRA troligen inte, DORA inte, ISO 27001 frivillig) och förklarade att GDPR inte har numrerade klasser men att journaler och provsvar skulle hamna i den högsta klassen vid en informationsklassning.

### 13:44 – Vad som är kvar i grupprepot
- Fråga: vad vi behöver göra i grupprepot.
- Output: Claude gick igenom repot, tavlan och kursmaterialet och listade det som var kvar för vecka 2, bland annat riskregistret, risknivåerna och applicability map.

### 13:56, 13:58, 14:00, 14:00 och 14:02 – Applicability map
- 13:56 Fråga: om läraren verkligen har sagt att vi ska göra en applicability map. Output: Claude visade var det står i workshopen och i studieguiderna.
- 13:58 Fråga: var mallen finns. Output: Claude visade filen och dess fält.
- 14:02 Jag berättade att kollegan redan hade mallen, så vi släpper över den bollen till honom. 

### 14:03 och 14:04 – Senaste versionen och AI-loggen
- 14:03 Fråga: hämta senaste versionen efter att ändringen var godkänd. Output: Claude hämtade main in i min gren utan konflikter och pushade inget.
- 14:04 Fråga: skriva dagens AI-logg. Output: detta utkast.
