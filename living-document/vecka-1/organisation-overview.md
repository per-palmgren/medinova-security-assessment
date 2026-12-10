# Organisationsöversikt – MediNova (del 1 i Living Document)

> **Status:** Utkast skrivet av Claude (AI) utifrån repot, kursmaterialet och mötesanteckningarna. Inte granskat av gruppen.
> Allt som står här kommer från en namngiven källa. Det som inte är känt står som unknown med ID.
> Källor: faktabladet i kursmaterialet (Workshop 4, Medinova Fact Sheet), Boiler Room 7 december (`living-document/boiler-room.md/2026-12-07-mötesanteckningar.md`) och mötessammanfattningen 9 december (`living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf`). E-, A- och U-ID:n finns i `living-document/AEU-Logg/assumptions-evidence-unknowns.md`.

## Kort om MediNova

MediNova är en vårdgivare med cirka 60 anställda som erbjuder provtagning, diagnostik och laboratorieanalys. Patienterna når verksamheten genom en patientportal. IT-driften är outsourcad, och det är oklart vem som ansvarar för säkerheten. Bokning, journal, laboratorium och portal är det som framför allt måste fungera.

## 1. Vad MediNova är

| Uppgift | Källa |
|---|---|
| Fiktivt svenskt bolag, cirka 60 anställda, växer. Verkar främst i Sverige. | Faktabladet, Mötessammanfattningen |
| Vårdgivare som erbjuder provtagning, diagnostik och laboratorieanalys till allmänheten. Egen laboratorieverksamhet. Ingen heltäckande vård och ingen akutvård. | Mötessammanfattningen (E-010) |
| Faktabladet beskriver också medicinska konsultationer och en specialistklinik som ger digitala vårdtjänster. | Faktabladet |
| Aktivt i fyra regioner. Tre är nämnda: Skåne län, Västra Götaland och södra Stockholm. Kunderna är vårdtagare i dessa regioner. | Mötessammanfattningen (E-011), U-022 |
| Anslutet till primärvården, valbart som vårdgivare i 1177 och anslutet till Försäkringskassan (sjukintyg, sjukersättning, patientersättning). | Mötessammanfattningen (E-012) |
| Skyldigt att delta i journalföring. Medicinsk personal har delegerats rätt att ställa diagnoser, remittera vidare och utföra blodprovsanalyser. | Mötessammanfattningen (E-013) |
| Personal: läkare, sjuksköterskor, laboratoriepersonal, administrativ personal och ett litet IT-team. | Faktabladet |

**Motsägelse att följa upp:** Faktabladet säger "ett litet IT-team", medan Mötessammanfattningen och Boiler Room säger att IT-driften är outsourcad. Det är oklart vad IT-teamet gör och vad leverantören gör (U-003, U-006).

**Diskuteras i gruppen:** hur vi beskriver IT-driften tills vi har fått svar.

## 2. Tjänster och målgrupper

| Tjänst | Vem använder den | Källa |
|---|---|---|
| Patientportal: bokning, vårdärenden, remissbegäran, begäran att få träffa läkare, chatt med administrativ personal, identifiering av patienten, hänvisning till andra vårdgivare | Patienter (portalen nås utifrån) | Mötessammanfattningen (E-014) |
| Elektroniska patientjournaler och laboratorieresultat | Klinisk personal, patienter via portalen | Faktabladet, Mötessammanfattningen |
| Provtagning och laboratorieanalys | Patienter, klinisk personal och laboratoriepersonal | Mötessammanfattningen |
| Betalning av besök, kopplad till tidbokning och patientadministration | Patienter, administrativ personal | Mötessammanfattningen (E-015) |
| Microsoft 365 som arbetsplattform (e-post och Teams) | All personal | Mötessammanfattningen, Boiler Room (E-005, E-008) |
| Remittering och vidarehänvisning, till exempel till sekundärvården | Klinisk personal, regioner | Mötessammanfattningen (E-013) |

## 3. Vad måste fungera

Utifrån vad representanten sa (Mötessammanfattningen) och intervjun med säljaren (Boiler Room). Allt som rör hur länge ett avbrott kan pågå är oklart.

- Bokning, remittering och betalning för besök (E-002). Säljaren nämnde också "tidsskrivning" men menade kanske tidbokning eller journalskrivning (U-013).
- Patientportalen, journalsystemet och laboratoriet.
- Anslutningarna till primärvården, 1177 och Försäkringskassan.
- Microsoft 365 och den outsourcade IT-leverantörens drift.
- Nät, el, journalsystem och e-legitimation nämndes inte, men verksamheten kan inte fungera utan dem. Vilka system det är vet vi inte (U-034).
- Tjänsterna har legat nere i två dagar tidigare (E-003). Säljaren sa både att en dag per kvartal går att överleva och att systemet måste fungera hela tiden (A-006, U-001). Reservrutin nämndes inte (U-002).

**Diskuteras i gruppen:** vilken tjänst som är viktigast och hur långt avbrott vi antar att den tål. Uppgifterna från Boiler Room säger emot varandra.

## 4. Information som MediNova hanterar

Enligt Faktabladet: patienters namn och kontaktuppgifter, personidentitet, journaler och hälsoinformation, laboratorie- och diagnostikresultat, uppgifter om anställda, betalnings- och finansiell information samt användarkonton och inloggningsdata.

Var informationen lagras är okänt (U-018). Intervjupersonen i Boiler Room antog att inget lagras i molnet, men MediNova använder Microsoft 365 (A-003, U-004).

## 5. Intressenter

| Intressent | Intresse eller påverkan | Källa |
|---|---|---|
| Patienter | Vård, integritet, tillgång till portal och bokning | Faktabladet, Mötessammanfattningen |
| Klinisk personal (läkare, sjuksköterskor, laboratoriepersonal) | Behöver journal, laboratoriesystem och bokning för att ge vård | Mötessammanfattningen, Faktabladet |
| Administrativ personal och försäljning | Chatt i portalen, bokning, Microsoft 365, försäljningsuppgifter | Mötessammanfattningen, Boiler Room (E-005) |
| Ledning och verkställande direktör, klinikchef, IT-chef | Ansvarar för verksamheten. Vill veta om säkerheten är tillräcklig (uppdraget är en gapanalys, E-020) | Boiler Room, Mötessammanfattningen |
| IT-leverantör (outsourcad, namn okänt) | Driftar systemen. Säger att systemen är säkra (E-019). Åtkomst okänd | Mötessammanfattningen, Boiler Room (E-007), U-006, U-028 |
| Microsoft | Leverantör av Microsoft 365 | Boiler Room (E-008) |
| Betalleverantör (okänd) | Hanterar betalning | Faktabladet, U-016 |
| Regioner och landsting (fyra regioner) | Kunder och remittenter | Boiler Room (E-004), Mötessammanfattningen (E-011) |
| 1177, primärvården och Försäkringskassan | Patientflöde, journal, intyg och ersättning | Mötessammanfattningen (E-012) |
| Tillsynsmyndigheter: Socialstyrelsen, Inspektionen för vård och omsorg | Tillsyn. Vilka som gäller utreds vecka 2 | Boiler Room, Mötessammanfattningen (U-033) |

Hur intressenterna påverkar eller påverkas står i intressentkartan i `asset-inventory.md`, avsnitt 3.

## 6. Ansvar

| Fråga | Läge |
|---|---|
| Vem äger respektive tillgång (AS-001–AS-011) | Okänt (U-015) |
| Vem beslutar om behörigheter och administratörskonton | Okänt (U-007) |
| Vem upptäcker och hanterar säkerhetshändelser | Okänt. "Det finns en kurre som håller på med det" (U-011) |
| Vem ansvarar för säkerhetskopior | Okänt (U-012) |
| Vem sköter driften | Outsourcad IT-leverantör, med kontaktperson, serviceavtal och en ansvarig hos MediNova (E-007). Namn och avtalsinnehåll okänt (U-006, U-031) |

## 7. Kritiska konsekvenser

Detta är gruppens slutsatser utifrån Mötessammanfattningen, inte uppgifter från MediNova. Hur allvarligt det blir beror på backup och reservrutiner, som vi inte känner till.

| Om detta stannar | Sannolik följd |
|---|---|
| Bokningssystemet | Patienter kan inte boka eller avboka, och besök kan missas |
| Patientportalen | Inga remissbegäranden, ingen chatt och ingen identifiering via portalen |
| Journalen och medicinska data | Personalen når inte tidigare uppgifter, vilket påverkar patientsäkerheten. Provsvar kan inte registreras eller delas |
| Laboratoriet | Prover kan inte analyseras och provsvar försenas |
| Betalning | Besök kan inte faktureras |
| Försäkringskassans anslutning | Sjukintyg och underlag försenas, vilket drabbar patientens ersättning |
| Anslutningen till primärvården och 1177 | MediNova blir sämre som valbar vårdgivare |

Om information i stället röjs eller förvanskas (till exempel journaler eller provsvar) gäller konsekvenserna i `living-document/vecka-1/asset-inventory.md`, avsnitt 2 (konfidentialitet, riktighet, tillgänglighet).

**Diskuteras i gruppen:** stämmer konsekvenserna ovan med hur gruppen ser det? De är våra egna slutsatser och inte uppgifter från MediNova.

## 8. Risker som nämndes, men inte är utredda

Båda är hörsägen från representanten och är inte bekräftade (Mötessammanfattningen).

- Personalen har använt AI-chattbottar i två till tre år. Hur mycket som matats in är okänt (E-017, A-007–A-009, U-023, U-024, U-029).
- Personal har fått meddelanden som utger sig för att vara klinikchefen (E-018, U-025–U-027, U-030).

## 9. Det som inte är känt och som påverkar översikten

U-001 till U-003 (avbrott, reservrutin, IT-avdelning eller leverantör), U-006 (leverantör), U-011 (hantering av säkerhetshändelser), U-015 (ägare), U-018 (lagring), U-022 (fjärde regionen), U-031 och U-032 (avtal om tillgänglighet), U-033 (cybersäkerhetslagen) och U-034 (nät, el, journalsystem, e-legitimation).

## 10. Granskning

- Skrivet av: Claude (utkast). Granskare i gruppen: [namn]. Granskad: [datum].
- AI-användningen ska loggas i den egna AI-loggen under `egna-mappar/<namn>/`.
