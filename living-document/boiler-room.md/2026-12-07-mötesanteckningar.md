# Boiler Room 7/12 – svar från MediNova

7 dec 2026 · Antecknat och sammanställt av Oliver

## Sammanfattning

Vi fick svar från en anställd på MediNova som arbetar med **försäljning (B2B mot regioner och landsting)**. Den intervjuade har ingen full systemåtkomst och beskrev sig själv som icke-teknisk. Det den intervjuade sa om **sin egen vardag** är förstahandsuppgifter. Det den intervjuade sa om **teknik, IT och patientdata** är andrahand och har låg tillförlitlighet. Det mesta blir därför antaganden och unknowns, inte evidens.

**Tre viktigaste lärdomarna**

1. **Bokning, remiss och betalning är kritiska.** MediNova har tidigare legat nere i två dagar.
2. **Ingen vet vem som hanterar säkerhetshändelser eller backuper.** Det är en möjlig svaghet att ta med till Detect- och Recover-faserna.
3. **IT-leverantören är fortfarande okänd.** Microsoft nämndes, men inte vem som sköter driften eller vilken åtkomst de har.

**Motsägelser att följa upp**

- "Vi lagrar inget i molnet" ↔ MediNova använder Microsoft 365 (e-post och Teams är molntjänster).
- "En dags avbrott per kvartal går att överleva" ↔ "Systemet måste fungera hela tiden."
- "IT-avdelningen" sköter MFA och avbrott ↔ caset säger att IT-driften är outsourcad.

## Svar per fråga

**Gruppens tre prioriterade frågor:** [fyll i frågenummer, t.ex. 1, 2 och 3] · **Motivering:** [fyll i]

### 1. Vilka patienttjänster får inte stanna, och hur länge klarar ni ett avbrott?

*Frågar: cybersäkerhetsrådgivare, \[namn\]. Syfte: styr hur vi prioriterar tillgångarna.*

- Kritiskt: **bokning** (personalen bokar eller patienten bokar själv), **"tidsskrivning"** (oklart om den intervjuade menade tidbokning eller journalskrivning), **remittering** och **betalning** för besöken.
- VD och "IT-avdelningen" arbetar för att undvika avbrott.
- Det har hänt tidigare: **tjänsterna låg nere i två dagar**.
- "En dag per kvartal är hållbart att överleva." Samtidigt: "Vi jobbar mot myndigheter och landstinget, så systemet måste egentligen fungera hela tiden."
- **Ingen reservrutin nämndes.**

**Status:** delvis besvarad → U-001, U-002, U-003, U-013

### 2. Var lagras patientinformationen, och vilka utanför MediNova delas den med?

*Frågar: informationssäkerhetsansvarig, \[namn\]. Syfte: dataflöden och trust boundaries.*

- "Som jag förstår har vi krav på oss att inte lagra något i molntjänster." Den intervjuade antar att MediNova har egna system i Sverige eftersom data inte får ligga utomlands.
- Kliniken går att hitta på **1177**, och visst patientflöde kommer därifrån. Den intervjuade vet inte om de "har 1177".
- Delning med externa parter besvarades inte.

**Status:** delvis besvarad, mest antaganden → A-003, U-004, U-005

### 3. Vad ansvarar IT-leverantören för, och hur kommer de åt era system?

*Frågar: GRC-specialist, \[namn\]. Syfte: leverantören är det största externa beroendet.*

- "Det kan de nog" logga in när som helst, men bara på de tjänster de levererar.
- "Väldigt reglerat" eftersom de måste hålla sig inom lagen. De granskas regelbundet av **Socialstyrelsen** och myndigheter.
- Det finns en **kontaktperson hos IT-leverantören**, ett **SLA** och en **ansvarig hos MediNova**. De kan på sikt avveckla tjänsten om de inte är nöjda.
- Leverantörer: **Microsoft**. De använder **inte Inera** som regionerna gör. Driftsleverantören namngavs inte.
- Följdfrågan om vilka personer som har åtkomst och om det syns besvarades inte.

**Status:** delvis besvarad → A-004, U-006, U-014

> Begreppsgräns: *policy ≠ implemented control*. Att åtkomsten är "reglerad" betyder inte att den är tekniskt begränsad.

### 4. Vem beslutar om administratörsbehörigheter?

*Frågar: GRC-specialist, \[namn\]. Syfte: visar vem som äger behörigheter.*

- Den intervjuade ser själv försäljning, prognoser, budgetutfall, sin e-post och sina Teams-kanaler. Den intervjuade har inte åtkomst till hela systemet.
- "Bara läkare och sköterskor har tillgång" till patientdata. Den intervjuade tror att läkare bara ser de patienter de behandlar. "Så vitt jag förstår."
- Vem som beslutar om behörigheter besvarades inte.

**Status:** ej besvarad → A-002, U-007

### 5. Hur loggar patienter och personal in i portal, journal och M365?

*Frågar: SOC-analytiker, \[namn\]. Syfte: inloggningen analyseras med STRIDE 16/12.*

- Alla som har tillgång till patientrelaterade system, e-post och Teams har en **app i telefonen "som liknar en sköld"**. Det sköts "nog" av IT-avdelningen.
- Den intervjuades e-post är "extra skyddad": den intervjuade behöver en **engångskod vid varje inloggning**, och den nollställs varje dag. E-posten är "förstås krypterad".
- Hur **patienterna** loggar in i portalen besvarades inte.

**Status:** delvis besvarad (bara personal) → A-001, U-008, U-009

### 6. Hur är diagnostikutrustningen uppkopplad, och vem underhåller den?

*Frågar: den med nätverksbakgrund, \[namn\]. Syfte: visar nätverksgränser och leverantörsåtkomst.*

- "Det finns diagnostiska funktioner, men det är nog för tekniskt för mig."

**Status:** ej besvarad → U-010

### Extrafrågor

- **Vem har tillgång till logguppgifter och patientuppgifter?** "Nog bara läkaren och behöriga." Den intervjuade var osäker. → A-002, U-014
- **Vem upptäcker och hanterar en säkerhetshändelse?** "Ingen aning. Det finns en kurre som håller på med det, men jag vet inte vem." → U-011
- **Finns det säkerhetskopior av journaler eller händelser?** "Ja, det måste det ju finnas." Den intervjuade vet inte vem som hanterar det. → A-005, U-012

## A/E/U-poster att klistra in

Källa för alla poster: Boiler Room 7/12, intervju med MediNova-anställd (säljare, B2B). Ägare: fyll i. Status: Open · 2026-12-07.

### Evidence

| ID | Observation | Tillförlitlighet | Relaterade ID |
| --- | --- | --- | --- |
| E-001 | Intervjupersonen arbetar med B2B-försäljning mot regioner och landsting, har inte åtkomst till hela systemet och beskriver sig som icke-teknisk. | Hög (förstahand) | Alla poster nedan |
| E-002 | Enligt intervjupersonen måste bokning, "tidsskrivning", remittering och betalning fungera för att ta emot patienter. | Medel | U-001, U-013 |
| E-003 | MediNovas tjänster har tidigare legat nere i två dagar. | Medel | U-001, U-002 |
| E-004 | MediNova arbetar mot myndigheter och landsting. | Medel | U-005 |
| E-005 | Intervjupersonen har åtkomst till försäljning, prognoser, budgetutfall, e-post och sina egna Teams-kanaler. | Hög (förstahand) | U-007 |
| E-006 | Intervjupersonen loggar in i e-posten med engångskod från en app i telefonen. | Hög (förstahand) | A-001, U-008 |
| E-007 | Det finns en kontaktperson hos IT-leverantören, ett SLA och en ansvarig hos MediNova. | Medel | U-006 |
| E-008 | Microsoft är leverantör. MediNova använder inte Inera. | Medel | U-004, U-005, U-006 |
| E-009 | Kliniken finns på 1177, och visst patientflöde kommer därifrån. | Medel | U-005 |

### Assumptions

| ID | Antagande | Grund | Säkerhet | Konsekvens om fel | Verifieringsmetod |
| --- | --- | --- | --- | --- | --- |
| A-001 | All personal med åtkomst till patientsystem, e-post och Teams använder MFA. | E-006, andrahandsuppgift | Låg | Risken för kontokapning underskattas. | Fråga IT-ansvarig, se MFA-policy. |
| A-002 | Bara läkare och sköterskor har åtkomst till patientdata, och läkare bara till egna patienter. | Andrahandsuppgift | Låg | Obehörig åtkomst till journaler missas i hotanalysen. | Fråga IT-ansvarig eller verksamhetschef, se behörighetsmodell. |
| A-003 | Patientdata lagras i Sverige och inte i molntjänster. | Andrahandsuppgift, motsägs av M365 | Låg | Fel trust boundaries i diagrammet. | Fråga IT-ansvarig, se avtal och systemdokumentation. |
| A-004 | IT-leverantören kan logga in när som helst, men bara på de tjänster de levererar. | Andrahandsuppgift | Låg | Leverantörsåtkomst underskattas eller överskattas. | Se SLA och avtal, fråga kontaktpersonen. |
| A-005 | Det finns säkerhetskopior av journaler. | "Det måste det ju finnas" | Låg | Återställning efter incident kan vara omöjlig. | Fråga IT-leverantören, se backuprutin. |
| A-006 | Ett avbrott på en dag per kvartal är acceptabelt. | Motsägs av "måste fungera hela tiden" | Låg | Fel prioritering av availability. | Fråga VD eller verksamhetschef. |

### Unknowns

| ID | Fråga | Varför svaret behövs | Prioritet | Vem kan svara |
| --- | --- | --- | --- | --- |
| U-001 | Hur länge klarar varje kritisk tjänst ett avbrott, och vilken är mest kritisk? | Prioritering av tillgångar och availability-risk. | Hög | VD, verksamhetschef |
| U-002 | Vilken reservrutin finns när systemen ligger nere? | Avgör konsekvensen av ett avbrott. | Hög | Verksamhetschef |
| U-003 | Har MediNova en egen IT-avdelning, eller avses IT-leverantören? | Påverkar ansvar, diagram och trust boundaries. | Hög | VD, IT-ansvarig |
| U-004 | Lagras eller skickas patientdata via M365 (e-post, Teams)? | Motsägelse mot "inget i molnet". Påverkar dataflöden. | Hög | IT-ansvarig |
| U-005 | Vilka externa parter delas patientdata med (1177, regioner, labb, andra)? | Dataflöden och trust boundaries. | Hög | IT-ansvarig, verksamhetschef |
| U-006 | Vem är IT-driftsleverantören, vilka tjänster levererar de och vilken åtkomst har de? | Största externa beroendet. | Hög | IT-ansvarig, SLA |
| U-007 | Vem beslutar om behörigheter och administratörskonton? | Ägarskap för IAM. | Hög | VD, IT-ansvarig |
| U-008 | Gäller MFA även administratörs- och leverantörskonton? | Kritiskt för hotanalysen. | Hög | IT-ansvarig, IT-leverantör |
| U-009 | Hur loggar patienter in i portalen? | Ska analyseras med STRIDE 16/12. | Hög | IT-ansvarig |
| U-010 | Hur är diagnostikutrustningen uppkopplad, och vem underhåller den? | Nätverksgränser och leverantörsåtkomst. | Hög | IT-ansvarig, medicinteknik |
| U-011 | Vem upptäcker och hanterar säkerhetshändelser, och hur rapporterar personalen? | Incidentförmåga inför Detect-fasen. | Hög | VD, IT-ansvarig |
| U-012 | Vem ansvarar för backuper, var lagras de och testas återläsning? | Recover-fasen: *backup exists ≠ backup is trusted*. | Medel | IT-leverantör |
| U-013 | Vad menades med "tidsskrivning": tidbokning eller journalskrivning? | Påverkar vilka tjänster som är kritiska. | Låg | Intervjupersonen |
| U-014 | Loggas åtkomst till patientdata, så att det syns vem som läst vad? | Spårbarhet och repudiation i STRIDE. | Medel | IT-ansvarig |

## Förslag till nästa Boiler Room

Fråga efter någon med **IT- eller verksamhetsansvar**, eftersom de flesta tekniska frågor inte kunde besvaras av en säljare. Prioritera U-006, U-007, U-008, U-009 och U-011. Be också att få se **SLA:t** med IT-leverantören, eftersom det kan bli stark evidens.
