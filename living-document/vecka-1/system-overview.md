# Systemöversikt – MediNova (del 2 i Living Document)

> **Status:** Uppdaterat utkast 22 december, skrivet av Claude (AI). Inte granskat av gruppen. Bygger på kursmaterialet, Boiler Room 7 december, mötessammanfattningen 9 december och samtalet med brandväggsansvarig 16 december. Uppgifterna från samtalet är inte kontrollerade mot systemdokumentation.
>
> **Diagram (redigerbar källa och bild):**
> - Systemkontext: `diagrams/system-context/medinova-system-context.dot` och `.png`
> - Dataflöden: `diagrams/data-flows/vecka-3/vecka-3-medinova-nulaget.svg` och `.png`
>
> **Så läser du diagrammen:** heldragen linje = stöds av evidens eller kursmaterial. Streckad linje = antagande eller okänt. Zonindelningen inne i MediNova är ett antagande, eftersom vi inte vet var något lagras eller hur nätet är uppdelat (U-018, U-020).
>
> **Källhänvisningar:** E-, A- och U-ID:n finns i `living-document/AEU-Logg/assumptions-evidence-unknowns.md`. "Kursmaterialet Data flows" är PDF-filen Workshop 1, Data flows, och beskriver två scenarier (patientinloggning och visning av provsvar). Det är en kursillustration och inte bevisat hur MediNova faktiskt har byggt sina system.

## Kort om modellen

Patienten når MediNova genom patientportalen, som tar hjälp av en identitetstjänst vid inloggning och hämtar provsvar från journalsystemet. Personalen arbetar i journalsystemet och i Microsoft 365. Utanför MediNova finns IT-leverantören, betalleverantören och de offentliga parterna. Hur systemen faktiskt hänger ihop är till stor del okänt.

## 1. Avgränsning

Modellen visar en patienttjänst (patientportalen) med två analyserade flöden, plus de övriga flöden som mötet 9 december gav underlag för. Andra system kommer in i takt med att unknowns besvaras.

## 2. Komponenter

| ID | Komponent | Typ | Ägare eller leverantör | Känslig information | Underlag |
|---|---|---|---|---|---|
| P1 | Patientportal, i DMZ | Process, nås från internet | Okänd (U-015, U-017) | Inloggning, bokningar, remissbegäranden, chattar, provsvar vid visning | E-014, E-021 |
| P2 | Entra ID | Molntjänst för identiteter | Microsoft, förvaltningsansvar hos MediNova okänt (U-007) | Patienters och personals identiteter | E-022, E-023, E-025 |
| P5 | Webbapplikationsbrandvägg (WAF) | Process framför portalen | Okänd | Patienttrafiken passerar | E-022 |
| P6 | Lokal Active Directory | Identitetstjänst och datalager | Okänd | Personalens konton | E-023, E-024, E-026 |
| P7 | Administrationsåtkomst (hanteringsnät) | Process | Okänd (U-007, U-039) | Administratörskonton | E-027, U-008 |
| P3 | Journalsystem (EHR) | Process | Okänd (U-021) | Journaler, diagnoser, remisser, provsvar | Faktabladet, E-016 |
| P4 | Laboratorium och uppkopplad diagnostikutrustning | Process och utrustning | Okänd underhållare (U-010) | Provresultat | E-010, U-020 |
| D1 | Konton och inloggningsdata | Datalager | Patienter i Entra ID, personal i Active Directory och synkade till Entra ID | Användarnamn och inloggningsdata | E-023, E-024 |
| D2 | Journaldatabas (journaler, provsvar) | Datalager | Okänd, plats okänd (U-018) | Hälsodata | Kursmaterialet Data flows, E-016 |
| E1 | Outsourcad IT-leverantör | Extern part | Namn okänt | Driftåtkomst, omfattning okänd | E-007, E-016, A-004, U-006 |
| E2 | Microsoft 365 | Extern molntjänst | Microsoft | E-post och Teams, kan innehålla patientdata (U-004) | E-005, E-008 |
| E3 | Betalleverantör | Extern part | Okänd | Betaluppgifter, kortdata passerar kanske MediNova (U-016) | E-015, faktabladet |
| E4 | 1177, primärvården, Försäkringskassan, regioner | Externa parter | Respektive part | Journalinformation, intyg, remisser, ersättning | E-004, E-009, E-012 |

Aktörer: patienter, klinisk personal, administrativ personal, IT-leverantören och det interna IT-teamet.

## 3. Dataflöden

DF-numren är samma som i dataflödesdiagrammet.

| Flöde | Från | Till | Information | Underlag |
|---|---|---|---|---|
| DF-01 | Patient | P5, vidare till P1 | Inloggningsuppgifter (MediNovas metod okänd, U-009) | E-014, E-021, E-022 |
| DF-02 | P1 | P2 | Autentiseringsfråga, tillbaka kommer en token | E-022, E-023, kursmaterialet Data flows |
| DF-03 | P2 | D1 | Kontroll av uppgifter, svar om verifiering | Kursmaterialet Data flows |
| DF-04 | Patient | P1 | Begäran om provsvar | Kursmaterialet Data flows |
| DF-05 | P1 | P3 | Begäran om provsvar | Kursmaterialet Data flows |
| DF-06 | P3 | D2 | Läsning av provsvar, svar tillbaka | Kursmaterialet Data flows |
| DF-07 | P1 | Patient | Visning av provsvar | Kursmaterialet Data flows |
| DF-08 | Patient | P1 | Bokning, vårdärende, remissbegäran, chatt | E-014 |
| DF-09 | P1 | P3 | Bokning och remiss till journal (antagande, U-017). Finns inte i diagrammet | Antagande |
| DF-10 | P1 | E3 | Betalning kopplad till bokning | E-015 |
| DF-11a | Klinisk personal | P6 | Inloggning (tolkning av E-024) | E-024 |
| DF-11b | P2 | P3 | Journalföring, diagnos, remiss | E-013 |
| DF-12a | Personal | P6 | Inloggning (tolkning av E-024). Engångskod från app för e-post | E-005, E-006, E-024 |
| DF-12b | P2 | E2 | E-post och Teams | E-005 |
| Synk | P6 | P2 | Konton synkas vid behov (U-038) | E-024 |
| DF-13 | P4 | P3 | Provsvar från laboratoriet (kopplingen okänd, U-020) | E-010 |
| DF-14 | P3 | E4 | Journal, sjukintyg, remiss, ersättning (hur anslutningen sker är okänt, U-021) | E-012, E-013 |
| DF-15a | E1 | P7 | IT-leverantören loggar in som administratör | E-027, A-004, U-039 |
| DF-15b–d | P7 | P3, P2, P1 | Administratörsåtkomst till journal, identitet och portal (antagande) | Antagande, U-006 |
| DF-16 | P3 | E2 | Patientdata via Microsoft 365 (okänt, U-004). Finns inte i diagrammet | Unknown |
| DF-17 | Utrustning | P4 (mottagare okänd) | Data från diagnostikutrustningen | U-010, U-020 |
| DF-18 | Internt IT-team | P7 | Inloggning som administratör | E-021, U-003 |

Ingen kryptering eller transportprotokoll är nämnt för något flöde. Intervjupersonen sa att e-post "förstås är krypterad" (andrahand, Boiler Room 7 december). Det är inte evidens.

**Gruppen behöver besluta:** DF-09 och DF-16 bygger på antagande och unknown och finns inte i diagrammet. Ska de strykas eller ritas in?

### Följ flödena från aktör till resultat

**Patientinloggning:** patienten skickar sina uppgifter genom brandväggen till portalen (DF-01). Portalen frågar Entra ID (DF-02), som kontrollerar dem mot användarkontona (DF-03). Den viktigaste förtroendegränsen går från internet in till portalen (TB-1).

**Provsvar:** en inloggad patient begär sina svar (DF-04). Portalen frågar journalsystemet (DF-05), som läser i journaldatabasen (DF-06), och svaret visas för patienten (DF-07). Vi vet inte var det kontrolleras att patienten bara får se sina egna svar.

Båda flödena bygger på kursens illustration. De visar inte hur MediNova faktiskt har byggt sina system.

### Analys av två flöden (studieguidens sex steg)

**Patientinloggning (DF-01 till DF-03)**

| Steg | Beskrivning |
|---|---|
| Start | Patienten loggar in i patientportalen. |
| Identitet | Portalen frågar Entra ID (P2) som kontrollerar uppgifterna mot patientkontona (D1) och ger en token (E-023, kursmaterialet). Vilken identifieringsmetod MediNova använder är okänt (U-009). Representanten sa att portalen identifierar patienten, men inte hur. |
| Transport | Användaruppgifter från patient till portal, autentiseringsfråga till P2, svar och token tillbaka. Skydd under transport är okänt. |
| Lagring | Konton och inloggningsdata i D1. Plats och ägare okända. |
| Gräns | TB-1: från internet in till portalen. |
| Osäkerhet | U-009 (patientens inloggning), U-008 (flerfaktorsinloggning för administratörer och leverantörer), U-007 (vem som förvaltar Entra ID). |

**Visa provsvar (DF-04 till DF-07)**

| Steg | Beskrivning |
|---|---|
| Start | Autentiserad patient begär sina provsvar i portalen. |
| Identitet | Portalen skickar begäran till journalsystemet (P3). Kursmaterialet säger att svaret skickas "om begäran är behörig", men hur behörigheten kontrolleras vet vi inte. |
| Transport | Begäran från patient till portal, vidare till P3, svar tillbaka via portalen till patienten. |
| Lagring | Provsvar i journaldatabasen (D2). Plats okänd (U-018). |
| Gräns | TB-1 (internet till portal) och gränsen mellan DMZ och interna system (E-021, hur den är skyddad är okänt). |
| Osäkerhet | U-017, U-018, U-021, U-035, U-041, U-043, A-002, A-012. |

## 4. Trust boundaries

| ID | Gräns | Varför den spelar roll | Underlag |
|---|---|---|---|
| TB-1 | Internet till MediNova (patientportalen) | Portalen nås utifrån och är där obehöriga kan komma in | E-014 |
| TB-2 | MediNova till outsourcad IT-leverantör | Leverantören driftar systemen. Åtkomst och kontroller okända | E-016, A-004, U-006, U-028 |
| TB-3 | MediNova till Microsoft 365 | Molntjänst. Motsäger antagandet att inget ligger i molnet | E-008, A-003, U-004 |
| TB-4 | MediNova till betalleverantör | Betalning är kopplad till bokning | E-015, U-016 |
| TB-5 | MediNova till 1177, primärvården, Försäkringskassan och regioner | Externa dataflöden med journalinformation | E-009, E-012, U-021 |
| TB-6 | DMZ mot interna system | Portalen står i en DMZ. Hur trafiken vidare in begränsas är okänt | E-021 |
| Antagen | Laboratorie- och diagnostikutrustning mot övrigt nät | Vi vet inte om nätet är segmenterat | U-018, U-020 |

**Diskuteras i gruppen:** zonindelningen inne i MediNova är ett antagande. Är vi överens om att visa den i diagrammet?

## 5. Externa beroenden

Outsourcad IT-leverantör (E1), Microsoft 365 (E2), betalleverantör (E3), 1177 och primärvården (E4), Försäkringskassan (E4), regionerna (E4). Nät, el, journalsystem och e-legitimation nämndes inte men verksamheten kan inte fungera utan dem (U-034).

## 6. Antaganden och luckor som påverkar modellen

Befintliga poster: A-001 till A-005, A-011, A-012 samt U-003, U-004, U-006 till U-010, U-012, U-014, U-016 till U-021, U-028, U-034 till U-041 och U-043. U-042 är en kollegas post.

### Tre största luckorna i modellen

1. Vi vet inte var det kontrolleras att en patient bara får se sina egna uppgifter (U-035, U-041).
2. Inloggningsvägen är känd, men inte om patienter eller leverantörer måste logga in i flera steg (U-009, U-008, U-039).
3. Vi vet inte var hälsodatan lagras eller hur nätet är uppdelat (U-018, U-020).

## 8. Granskning

- Skrivet av: Claude (utkast). Granskare i gruppen: [namn]. Granskad: [datum].
- Diagrammet för vecka 3 är en SVG-fil och kan redigeras i textform.
