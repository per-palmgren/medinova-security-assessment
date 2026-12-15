# Systemöversikt – MediNova (del 2 i Living Document)

> **Status:** Utkast skrivet av Claude (AI). Inte granskat av gruppen. Modellen bygger bara på kursmaterialet, Boiler Room 7 december och mötessammanfattningen 9 december. MediNovas arkitektur är inte dokumenterad (faktabladet), så det mesta av tekniken är antaganden eller unknowns. Ingen hotanalys ännu, den görs vecka 2.
>
> **Diagram (redigerbar källa och bild):**
> - Systemkontext: `diagrams/system-context/medinova-system-context.dot` och `.png`
> - Dataflöden: `diagrams/data-flows/vecka-1-medinova-data-flows.dot` och `.png`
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
| P1 | Patientportal | Process, nås från internet | Okänd (U-015, U-017) | Inloggning, bokningar, remissbegäranden, chattar, provsvar vid visning | E-014 |
| P2 | Identitets- och behörighetstjänst (IAM) | Process | Okänd, kan vara intern eller hos leverantör | Autentisering och behörigheter | Faktabladet ("central identity and access management service"), A-001, U-007, U-008 |
| P3 | Journalsystem (EHR) | Process | Okänd (U-021) | Journaler, diagnoser, remisser, provsvar | Faktabladet, E-016 |
| P4 | Laboratorium och uppkopplad diagnostikutrustning | Process och utrustning | Okänd underhållare (U-010) | Provresultat | E-010, U-020 |
| D1 | Användarkonton och inloggningsdata | Datalager | Okänd | Användarnamn, autentiseringsdata | Kursmaterialet Data flows, faktabladet |
| D2 | Journaldatabas (journaler, provsvar) | Datalager | Okänd, plats okänd (U-018) | Hälsodata | Kursmaterialet Data flows, E-016 |
| E1 | Outsourcad IT-leverantör | Extern part | Namn okänt | Driftåtkomst, omfattning okänd | E-007, E-016, A-004, U-006 |
| E2 | Microsoft 365 | Extern molntjänst | Microsoft | E-post och Teams, kan innehålla patientdata (U-004) | E-005, E-008 |
| E3 | Betalleverantör | Extern part | Okänd | Betaluppgifter, kortdata passerar kanske MediNova (U-016) | E-015, faktabladet |
| E4 | 1177, primärvården, Försäkringskassan, regioner | Externa parter | Respektive part | Journalinformation, intyg, remisser, ersättning | E-004, E-009, E-012 |

Aktörer: patienter, klinisk personal, administrativ personal.

## 3. Dataflöden

DF-numren är samma som i dataflödesdiagrammet.

| Flöde | Från | Till | Information | Underlag |
|---|---|---|---|---|
| DF-01 | Patient | P1 | Användarnamn och lösenord (enligt kursmaterialet, MediNovas faktiska metod okänd, U-009) | Kursmaterialet Data flows, E-014 |
| DF-02 | P1 | P2 | Autentiseringsfråga, tillbaka kommer en token | Kursmaterialet Data flows |
| DF-03 | P2 | D1 | Kontroll av uppgifter, svar om verifiering | Kursmaterialet Data flows |
| DF-04 | Patient | P1 | Begäran om provsvar | Kursmaterialet Data flows |
| DF-05 | P1 | P3 | Begäran om provsvar | Kursmaterialet Data flows |
| DF-06 | P3 | D2 | Läsning av provsvar, svar tillbaka | Kursmaterialet Data flows |
| DF-07 | P1 | Patient | Visning av provsvar | Kursmaterialet Data flows |
| DF-08 | Patient | P1 | Bokning, vårdärende, remissbegäran, chatt | E-014 |
| DF-09 | P1 | P3 | Bokning och remiss till journal (antagande, U-017) | Antagande |
| DF-10 | P1 | E3 | Betalning kopplad till bokning | E-015 |
| DF-11 | Klinisk personal | P3 | Journalföring, diagnos, remiss | E-013 |
| DF-12 | Personal | E2 | E-post och Teams, inloggning med engångskod från app | E-005, E-006 |
| DF-13 | P4 | P3 | Provsvar från laboratoriet (kopplingen okänd, U-020) | E-010 |
| DF-14 | P3 | E4 | Journal, sjukintyg, remiss, ersättning (hur anslutningen sker är okänt, U-021) | E-012, E-013 |
| DF-15 | E1 | P3 och P2 | Drift och fjärråtkomst (antagande, A-004, U-006) | Antagande |
| DF-16 | P3 | E2 | Patientdata via Microsoft 365 (okänt, U-004) | Unknown |

Ingen kryptering eller transportprotokoll är nämnt för något flöde. Intervjupersonen sa att e-post "förstås är krypterad" (andrahand, Boiler Room 7 december). Det är inte evidens.

**Diskuteras i gruppen:** flödena DF-09, DF-15 och DF-16 bygger på antaganden eller unknowns. Ska de vara kvar i modellen fram till att vi vet mer?

### Följ flödena från aktör till resultat

**Patientinloggning:** patienten skickar sina uppgifter till portalen (DF-01). Portalen frågar identitetstjänsten (DF-02), som kontrollerar dem mot användarkontona (DF-03). Den viktigaste förtroendegränsen går från internet in till portalen (TB-1).

**Provsvar:** en inloggad patient begär sina svar (DF-04). Portalen frågar journalsystemet (DF-05), som läser i journaldatabasen (DF-06), och svaret visas för patienten (DF-07). Vi vet inte var det kontrolleras att patienten bara får se sina egna svar.

Båda flödena bygger på kursens illustration. De visar inte hur MediNova faktiskt har byggt sina system.

### Analys av två flöden (studieguidens sex steg)

**Patientinloggning (DF-01 till DF-03)**

| Steg | Beskrivning |
|---|---|
| Start | Patienten loggar in i patientportalen. |
| Identitet | Portalen frågar identitetstjänsten (P2) som kontrollerar uppgifterna mot kontodatabasen (D1) och ger en token (kursmaterialet). Vilken identifieringsmetod MediNova använder är okänt (U-009). Representanten sa att portalen identifierar patienten, men inte hur. |
| Transport | Användaruppgifter från patient till portal, autentiseringsfråga till P2, svar och token tillbaka. Skydd under transport är okänt. |
| Lagring | Konton och inloggningsdata i D1. Plats och ägare okända. |
| Gräns | TB-1: från internet in till portalen. |
| Osäkerhet | U-009 (patientens inloggning), U-008 (flerfaktorsinloggning för administratörer och leverantörer), förslag U-035 (vem driftar identitetstjänsten). |

**Visa provsvar (DF-04 till DF-07)**

| Steg | Beskrivning |
|---|---|
| Start | Autentiserad patient begär sina provsvar i portalen. |
| Identitet | Portalen skickar begäran till journalsystemet (P3). Kursmaterialet säger att svaret skickas "om begäran är behörig", men hur behörigheten kontrolleras vet vi inte. |
| Transport | Begäran från patient till portal, vidare till P3, svar tillbaka via portalen till patienten. |
| Lagring | Provsvar i journaldatabasen (D2). Plats okänd (U-018). |
| Gräns | TB-1 (internet till portal) och gränsen mellan portalzon och interna system (antagen, förslag U-036). |
| Osäkerhet | U-017 (är portal och journal olika system), U-018, U-021, A-002 (vem som får se vad). |

## 4. Trust boundaries

| ID | Gräns | Varför den spelar roll | Underlag |
|---|---|---|---|
| TB-1 | Internet till MediNova (patientportalen) | Portalen nås utifrån och är där obehöriga kan komma in | E-014 |
| TB-2 | MediNova till outsourcad IT-leverantör | Leverantören driftar systemen. Åtkomst och kontroller okända | E-016, A-004, U-006, U-028 |
| TB-3 | MediNova till Microsoft 365 | Molntjänst. Motsäger antagandet att inget ligger i molnet | E-008, A-003, U-004 |
| TB-4 | MediNova till betalleverantör | Betalning är kopplad till bokning | E-015, U-016 |
| TB-5 | MediNova till 1177, primärvården, Försäkringskassan och regioner | Externa dataflöden med journalinformation | E-009, E-012, U-021 |
| Antagen | Portalzon mot interna system, och laboratorie- och diagnostikutrustning mot övrigt nät | Vi vet inte om nätet är segmenterat | U-018, U-020, förslag U-036 |

**Diskuteras i gruppen:** zonindelningen inne i MediNova är ett antagande. Är vi överens om att visa den i diagrammet?

## 5. Externa beroenden

Outsourcad IT-leverantör (E1), Microsoft 365 (E2), betalleverantör (E3), 1177 och primärvården (E4), Försäkringskassan (E4), regionerna (E4). Nät, el, journalsystem och e-legitimation nämndes inte men verksamheten kan inte fungera utan dem (U-034).

## 6. Antaganden och luckor som påverkar modellen

Befintliga poster: A-001, A-002, A-003, A-004, A-005 samt U-003, U-004, U-006, U-007, U-008, U-009, U-010, U-012, U-014, U-016, U-017, U-018, U-019, U-020, U-021, U-028, U-034.

**Diskuteras i gruppen:** ska U-035 och U-036 läggas in i A/E/U-loggen? De finns inte där ännu.

| ID (förslag) | Fråga | Varför | Vem kan svara |
|---|---|---|---|
| U-035 | Vem driftar identitetstjänsten (P2), och används samma tjänst för patienter och personal? | Avgör trust boundaries och vem som kan ändra behörigheter | IT-ansvarig, IT-leverantör |
| U-036 | Är patientportalen skild från journalsystemet och interna system i nätet, eller ligger allt i samma nät? | Avgör var gränsen mellan portal och journal går | IT-ansvarig, IT-leverantör |

### Tre största luckorna i modellen

1. Vi vet inte hur patienten identifieras vid inloggning (U-009).
2. Vi vet inte var behörigheten till en viss journal eller ett visst provsvar kontrolleras (U-007, A-002).
3. Vi vet inte om nätet är uppdelat mellan portal, journalsystem och laboratorium (U-018, U-020).

**Diskuteras i gruppen:** är det rätt tre luckor att lyfta på måndag?

## 7. Nästa steg inför Boiler Room 14 december

- Ta med diagrammet och följ patientinloggningen (DF-01 till DF-03) och åtkomst till laboratoriesvar (DF-04 till DF-07) från aktör till resultat.
- Markera i diagrammet vad modellen faktiskt visar och vad gruppen bara antar. Streckade linjer är antaganden.
- Prioritera frågor: U-006, U-007, U-008, U-009 och U-011 (från Boiler Room 7 december), samt U-017, U-018 och U-020 för diagrammet.

**Diskuteras i gruppen:** vem i gruppen som ställer frågorna och i vilken ordning.

## 8. Granskning

- Skrivet av: Claude (utkast). Granskare i gruppen: [namn]. Granskad: [datum].
- Diagrammet är gjort med Graphviz (`.dot`) och kan redigeras i textfilen.
