# Assumptions, Evidence & Unknowns Log

Mall för ett spårbart och evidensbaserat säkerhetsarbete i MediNova-fallet. Konverterad från kursens .docx-mall till Markdown.

> **Syfte:** Mallen hjälper teamet att hålla isär vad ni vet, vad ni antar och vad ni ännu behöver ta reda på. Den ska uppdateras genom hela kursen och användas som underlag för analys, beslut och rekommendationer.

| | |
|---|---|
| **Team** | Martin Clarensius, Oliver Lundstedt, Per Palmgren, Liibaan Abdulle |
| **Week / sprint** | Vecka 1 · Preparation I |
| **Date** | 2026-12-07 |
| **Case owner** | [namn] |
| **Review status** | Draft (Draft / Reviewed / Closed) |
| **Reviewed by** |  |

## Arbetsprincip

- **Evidence:** Något som kan granskas: klientunderlag, diagram, logg, intervjuanteckning, skärmbild, systemdokumentation eller annan namngiven källa.
- **Assumption:** En tillfällig tolkning som behövs för att arbetet ska kunna gå vidare, men som ännu inte är verifierad.
- **Unknown:** En informationslucka som kan påverka analysen, riskbedömningen eller beslutet och därför behöver hanteras öppet.

## Grundregler

- Skriv en post när ett antagande eller en informationslucka kan påverka ett senare resultat.
- Ange källan så precist att en annan person kan hitta och granska den.
- Blanda inte observation och tolkning. Dokumentera dem separat.
- Ange säkerhetsgrad och förklara vad som skulle kunna ändra bedömningen.
- Koppla poster till relevanta tillgångar, dataflöden, risker, beslut eller åtgärder med ID.
- Stäng inte en post genom att radera den. Uppdatera status och dokumentera vad som verifierade eller avfärdade den.

> **Viktig gräns:** Evidence stödjer en tolkning, men innebär inte automatiskt att teamet har tillräckligt underlag eller mandat för ett beslut eller en åtgärd.

## 1. Masterlogg

Teamets gemensamma index. Varje post har ett unikt ID: E-001, A-001 eller U-001. Samlad vy för uppföljning och prioritering.

| ID | Typ | Påstående / fråga | Källa eller grund | Koppling | Säkerhet | Påverkan om fel / obesvarad | Ägare | Nästa steg | Status / datum |
|---|---|---|---|---|---|---|---|---|---|
| E-001 | Evidence | Intervjupersonen arbetar med B2B-försäljning mot regioner och landsting, har inte åtkomst till hela systemet och beskriver sig som icke-teknisk. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Alla poster nedan | Hög | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-002 | Evidence | Enligt intervjupersonen måste bokning, "tidsskrivning", remittering och betalning fungera för att ta emot patienter. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-001, U-013 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-003 | Evidence | MediNovas tjänster har tidigare legat nere i två dagar. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-001, U-002 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-004 | Evidence | MediNova arbetar mot myndigheter och landsting. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-005 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-005 | Evidence | Intervjupersonen har åtkomst till försäljning, prognoser, budgetutfall, e-post och sina egna Teams-kanaler. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-007 | Hög | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-006 | Evidence | Intervjupersonen loggar in i e-posten med engångskod från en app i telefonen. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | A-001, U-008 | Hög | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-007 | Evidence | Det finns en kontaktperson hos IT-leverantören, ett SLA och en ansvarig hos MediNova. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-006 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-008 | Evidence | Microsoft är leverantör. MediNova använder inte Inera. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-004, U-005, U-006 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| E-009 | Evidence | Kliniken finns på 1177, och visst patientflöde kommer därifrån. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | U-005 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-07 |
| A-001 | Assumption | All personal med åtkomst till patientsystem, e-post och Teams använder MFA. | E-006, andrahandsuppgift |  | Låg | Risken för kontokapning underskattas. | [namn] | Fråga IT-ansvarig, se MFA-policy. | Open · 2026-12-07 |
| A-002 | Assumption | Bara läkare och sköterskor har åtkomst till patientdata, och läkare bara till egna patienter. | Andrahandsuppgift |  | Låg | Obehörig åtkomst till journaler missas i hotanalysen. | [namn] | Fråga IT-ansvarig eller verksamhetschef, se behörighetsmodell. | Open · 2026-12-07 |
| A-003 | Assumption | Patientdata lagras i Sverige och inte i molntjänster. | Andrahandsuppgift, motsägs av M365 |  | Låg | Fel trust boundaries i diagrammet. | [namn] | Fråga IT-ansvarig, se avtal och systemdokumentation. | Open · 2026-12-07 |
| A-004 | Assumption | IT-leverantören kan logga in när som helst, men bara på de tjänster de levererar. | Andrahandsuppgift |  | Låg | Leverantörsåtkomst underskattas eller överskattas. | [namn] | Se SLA och avtal, fråga kontaktpersonen. | Open · 2026-12-07 |
| A-005 | Assumption | Det finns säkerhetskopior av journaler. | "Det måste det ju finnas" |  | Låg | Återställning efter incident kan vara omöjlig. | [namn] | Fråga IT-leverantören, se backuprutin. | Open · 2026-12-07 |
| A-006 | Assumption | Ett avbrott på en dag per kvartal är acceptabelt. | Motsägs av "måste fungera hela tiden" |  | Låg | Fel prioritering av availability. | [namn] | Fråga VD eller verksamhetschef. | Open · 2026-12-07 |
| U-001 | Unknown | Hur länge klarar varje kritisk tjänst ett avbrott, och vilken är mest kritisk? | Boiler Room 7/12 |  | Hög | Prioritering av tillgångar och availability-risk. | [namn] | Fråga VD, verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-002 | Unknown | Vilken reservrutin finns när systemen ligger nere? | Boiler Room 7/12 |  | Hög | Avgör konsekvensen av ett avbrott. | [namn] | Fråga Verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-003 | Unknown | Har MediNova en egen IT-avdelning, eller avses IT-leverantören? | Boiler Room 7/12 |  | Hög | Påverkar ansvar, diagram och trust boundaries. | [namn] | Fråga VD, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-004 | Unknown | Lagras eller skickas patientdata via M365 (e-post, Teams)? | Boiler Room 7/12 |  | Hög | Motsägelse mot "inget i molnet". Påverkar dataflöden. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-005 | Unknown | Vilka externa parter delas patientdata med (1177, regioner, labb, andra)? | Boiler Room 7/12 |  | Hög | Dataflöden och trust boundaries. | [namn] | Fråga IT-ansvarig, verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-006 | Unknown | Vem är IT-driftsleverantören, vilka tjänster levererar de och vilken åtkomst har de? | Boiler Room 7/12 |  | Hög | Största externa beroendet. | [namn] | Fråga IT-ansvarig, SLA (Boiler Room 14/12) | Open · 2026-12-07 |
| U-007 | Unknown | Vem beslutar om behörigheter och administratörskonton? | Boiler Room 7/12 |  | Hög | Ägarskap för IAM. | [namn] | Fråga VD, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-008 | Unknown | Gäller MFA även administratörs- och leverantörskonton? | Boiler Room 7/12 |  | Hög | Kritiskt för hotanalysen. | [namn] | Fråga IT-ansvarig, IT-leverantör (Boiler Room 14/12) | Open · 2026-12-07 |
| U-009 | Unknown | Hur loggar patienter in i portalen? | Boiler Room 7/12 |  | Hög | Ska analyseras med STRIDE 16/12. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-010 | Unknown | Hur är diagnostikutrustningen uppkopplad, och vem underhåller den? | Boiler Room 7/12 |  | Hög | Nätverksgränser och leverantörsåtkomst. | [namn] | Fråga IT-ansvarig, medicinteknik (Boiler Room 14/12) | Open · 2026-12-07 |
| U-011 | Unknown | Vem upptäcker och hanterar säkerhetshändelser, och hur rapporterar personalen? | Boiler Room 7/12 |  | Hög | Incidentförmåga inför Detect-fasen. | [namn] | Fråga VD, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-012 | Unknown | Vem ansvarar för backuper, var lagras de och testas återläsning? | Boiler Room 7/12 |  | Medel | Recover-fasen: backup exists ≠ backup is trusted. | [namn] | Fråga IT-leverantör (Boiler Room 14/12) | Open · 2026-12-07 |
| U-013 | Unknown | Vad menades med "tidsskrivning": tidbokning eller journalskrivning? | Boiler Room 7/12 |  | Låg | Påverkar vilka tjänster som är kritiska. | [namn] | Fråga Intervjupersonen (Boiler Room 14/12) | Open · 2026-12-07 |
| U-014 | Unknown | Loggas åtkomst till patientdata, så att det syns vem som läst vad? | Boiler Room 7/12 |  | Medel | Spårbarhet och repudiation i STRIDE. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-015 | Unknown | Vem äger respektive tillgång (AS-001–AS-010) hos MediNova? | Asset inventory-utkast 8/12 |  | Hög | Asset inventory kräver ägare. | [namn] | Fråga VD, verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-016 | Unknown | Vilken betalleverantör används, och passerar kortdata MediNovas system? | Asset inventory-utkast 8/12 |  | Medel | Betalflödet i diagrammet; PCI DSS vecka 2. | [namn] | Fråga IT-ansvarig, ekonomi (Boiler Room 14/12) | Open · 2026-12-07 |
| U-017 | Unknown | Vilket system används för journal och bokning, och är de samma system? | Asset inventory-utkast 8/12 |  | Hög | Avgör antal tillgångar och dataflöden. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |

> **Prioritera:** Hantera först poster med hög möjlig påverkan och låg säkerhetsgrad. De utgör ofta de största analysriskerna.

## 2. Evidenslogg

Registrera material som faktiskt stödjer en observation. Bedöm källans tillförlitlighet och bevarandet av spårbarhet.

| Evidence ID | Observation | Källa / plats | Insamlad av / datum | Tillförlitlighet | Relaterade ID | Kommentar |
|---|---|---|---|---|---|---|
| E-001 | Intervjupersonen arbetar med B2B-försäljning mot regioner och landsting, har inte åtkomst till hela systemet och beskriver sig som icke-teknisk. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Hög (förstahand) | Alla poster nedan |  |
| E-002 | Enligt intervjupersonen måste bokning, "tidsskrivning", remittering och betalning fungera för att ta emot patienter. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Medel | U-001, U-013 |  |
| E-003 | MediNovas tjänster har tidigare legat nere i två dagar. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Medel | U-001, U-002 |  |
| E-004 | MediNova arbetar mot myndigheter och landsting. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Medel | U-005 |  |
| E-005 | Intervjupersonen har åtkomst till försäljning, prognoser, budgetutfall, e-post och sina egna Teams-kanaler. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Hög (förstahand) | U-007 |  |
| E-006 | Intervjupersonen loggar in i e-posten med engångskod från en app i telefonen. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Hög (förstahand) | A-001, U-008 |  |
| E-007 | Det finns en kontaktperson hos IT-leverantören, ett SLA och en ansvarig hos MediNova. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Medel | U-006 |  |
| E-008 | Microsoft är leverantör. MediNova använder inte Inera. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Medel | U-004, U-005, U-006 |  |
| E-009 | Kliniken finns på 1177, och visst patientflöde kommer därifrån. | Boiler Room 7/12, intervju med MediNova-anställd (säljare). living-document/boiler-room/2026-12-07-boiler-room.md | Oliver Lundstedt · 2026-12-07 | Medel | U-005 |  |

## 3. Antagandelogg

Dokumentera den tolkning teamet använder tills bättre information finns. Antagandet ska kunna verifieras, avfärdas eller revideras.

| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
|---|---|---|---|---|---|---|
| A-001 | All personal med åtkomst till patientsystem, e-post och Teams använder MFA. | E-006, andrahandsuppgift | Låg | Risken för kontokapning underskattas. | Fråga IT-ansvarig, se MFA-policy. | [namn] · Open |
| A-002 | Bara läkare och sköterskor har åtkomst till patientdata, och läkare bara till egna patienter. | Andrahandsuppgift | Låg | Obehörig åtkomst till journaler missas i hotanalysen. | Fråga IT-ansvarig eller verksamhetschef, se behörighetsmodell. | [namn] · Open |
| A-003 | Patientdata lagras i Sverige och inte i molntjänster. | Andrahandsuppgift, motsägs av M365 | Låg | Fel trust boundaries i diagrammet. | Fråga IT-ansvarig, se avtal och systemdokumentation. | [namn] · Open |
| A-004 | IT-leverantören kan logga in när som helst, men bara på de tjänster de levererar. | Andrahandsuppgift | Låg | Leverantörsåtkomst underskattas eller överskattas. | Se SLA och avtal, fråga kontaktpersonen. | [namn] · Open |
| A-005 | Det finns säkerhetskopior av journaler. | "Det måste det ju finnas" | Låg | Återställning efter incident kan vara omöjlig. | Fråga IT-leverantören, se backuprutin. | [namn] · Open |
| A-006 | Ett avbrott på en dag per kvartal är acceptabelt. | Motsägs av "måste fungera hela tiden" | Låg | Fel prioritering av availability. | Fråga VD eller verksamhetschef. | [namn] · Open |

## 4. Unknowns-logg

Formulera informationsluckan som en konkret fråga. Beskriv varför svaret behövs och hur teamet tänker få fram det.

| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
|---|---|---|---|---|---|---|
| U-001 | Hur länge klarar varje kritisk tjänst ett avbrott, och vilken är mest kritisk? | Prioritering av tillgångar och availability-risk. | Hög | VD, verksamhetschef | 2026-12-14 | Öppen |
| U-002 | Vilken reservrutin finns när systemen ligger nere? | Avgör konsekvensen av ett avbrott. | Hög | Verksamhetschef | 2026-12-14 | Öppen |
| U-003 | Har MediNova en egen IT-avdelning, eller avses IT-leverantören? | Påverkar ansvar, diagram och trust boundaries. | Hög | VD, IT-ansvarig | 2026-12-14 | Öppen |
| U-004 | Lagras eller skickas patientdata via M365 (e-post, Teams)? | Motsägelse mot "inget i molnet". Påverkar dataflöden. | Hög | IT-ansvarig | 2026-12-14 | Öppen |
| U-005 | Vilka externa parter delas patientdata med (1177, regioner, labb, andra)? | Dataflöden och trust boundaries. | Hög | IT-ansvarig, verksamhetschef | 2026-12-14 | Öppen |
| U-006 | Vem är IT-driftsleverantören, vilka tjänster levererar de och vilken åtkomst har de? | Största externa beroendet. | Hög | IT-ansvarig, SLA | 2026-12-14 | Öppen |
| U-007 | Vem beslutar om behörigheter och administratörskonton? | Ägarskap för IAM. | Hög | VD, IT-ansvarig | 2026-12-14 | Öppen |
| U-008 | Gäller MFA även administratörs- och leverantörskonton? | Kritiskt för hotanalysen. | Hög | IT-ansvarig, IT-leverantör | 2026-12-14 | Öppen |
| U-009 | Hur loggar patienter in i portalen? | Ska analyseras med STRIDE 16/12. | Hög | IT-ansvarig | 2026-12-14 | Öppen |
| U-010 | Hur är diagnostikutrustningen uppkopplad, och vem underhåller den? | Nätverksgränser och leverantörsåtkomst. | Hög | IT-ansvarig, medicinteknik | 2026-12-14 | Öppen |
| U-011 | Vem upptäcker och hanterar säkerhetshändelser, och hur rapporterar personalen? | Incidentförmåga inför Detect-fasen. | Hög | VD, IT-ansvarig | 2026-12-14 | Öppen |
| U-012 | Vem ansvarar för backuper, var lagras de och testas återläsning? | Recover-fasen: backup exists ≠ backup is trusted. | Medel | IT-leverantör | 2026-12-14 | Öppen |
| U-013 | Vad menades med "tidsskrivning": tidbokning eller journalskrivning? | Påverkar vilka tjänster som är kritiska. | Låg | Intervjupersonen | 2026-12-14 | Öppen |
| U-014 | Loggas åtkomst till patientdata, så att det syns vem som läst vad? | Spårbarhet och repudiation i STRIDE. | Medel | IT-ansvarig | 2026-12-14 | Öppen |
| U-015 | Vem äger respektive tillgång (AS-001–AS-010) hos MediNova? | Asset inventory kräver ägare. | Hög | VD, verksamhetschef | 2026-12-14 | Öppen |
| U-016 | Vilken betalleverantör används, och passerar kortdata MediNovas system? | Betalflödet i diagrammet; PCI DSS vecka 2. | Medel | IT-ansvarig, ekonomi | 2026-12-14 | Öppen |
| U-017 | Vilket system används för journal och bokning, och är de samma system? | Avgör antal tillgångar och dataflöden. | Hög | IT-ansvarig | 2026-12-14 | Öppen |

## 5. Veckovis review

- [ ] Vilka nya evidensposter har tillkommit och vilka tidigare slutsatser påverkas?
- [ ] Vilka antaganden har verifierats, avfärdats eller behöver revideras?
- [ ] Vilka unknowns blockerar analys eller beslut?
- [ ] Vilken post har högst kombination av påverkan och osäkerhet?
- [ ] Vilka risker, beslut eller åtgärder behöver uppdateras i det levande dokumentet?
- [ ] Kan en utomstående följa kedjan från källa till slutsats?

### Statusvärden

| Open | In progress | Verified | Rejected | Closed |
|---|---|---|---|---|
| Obehandlad | Aktiv kontroll | Bekräftad | Avfärdad | Hanterad och spårad |

### Säkerhetsgrad

- **Hög:** direkt och verifierbar källa.
- **Medel:** rimligt stöd men viss osäkerhet.
- **Låg:** indirekt stöd eller väsentliga luckor.

> **Definition of Done:** En post får stängas först när utfallet är dokumenterat, relaterade artefakter har uppdaterats och källa eller beslut kan följas i efterhand.
