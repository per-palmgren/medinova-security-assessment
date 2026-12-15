# Assumptions, Evidence & Unknowns Log

Mall för ett spårbart och evidensbaserat säkerhetsarbete i MediNova-fallet. Konverterad från kursens .docx-mall till Markdown.

> **Syfte:** Mallen hjälper teamet att hålla isär vad ni vet, vad ni antar och vad ni ännu behöver ta reda på. Den ska uppdateras genom hela kursen och användas som underlag för analys, beslut och rekommendationer.

| | |
|---|---|
| **Team** | Martin Clarensius, Oliver Lundstedt, Per Palmgren, Liibaan Abdulle |
| **Week / sprint** | Vecka 1 · Preparation I |
| **Date** | 2026-12-07 |
| **Case owner** | Per Palmgren |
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
| E-010 | Evidence | MediNova erbjuder provtagning och har ett eget laboratorium där proverna analyseras. Ingen heltäckande vård och ingen akutvård. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-020 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-011 | Evidence | MediNova är aktivt i fyra regioner. Tre nämndes: Skåne län, Västra Götaland och södra Stockholm. Kunderna är vårdtagare i dessa regioner. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | E-004, U-022 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-012 | Evidence | MediNova är anslutet till primärvården, valbart som vårdgivare i 1177 och anslutet till Försäkringskassan (sjukintyg, sjukersättning, patientersättning). | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | E-009, U-005, U-021 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-013 | Evidence | Medicinsk personal har delegerats rätt att ställa diagnoser, remittera patienter vidare och utföra blodprovsanalyser. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | A-002 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-014 | Evidence | Patientportalen nås utifrån och används för bokning, vårdärenden, remissbegäran, chatt med administrativ personal, identifiering av patienten och hänvisning till andra vårdgivare. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-009, U-019 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-015 | Evidence | Betalsystem är kopplade till tidbokning och patientadministration. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-016 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-016 | Evidence | Hälsodata lagras elektroniskt. MediNova använder Microsoft 365, ansluten diagnosutrustning och en outsourcad IT-leverantör som sköter driften. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-018, U-020, U-006 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-017 | Evidence | Personal har sedan två till tre år använt AI-chattbottar, och användningen har varit utbredd. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-023, U-024 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-018 | Evidence | Personal har fått sms som utger sig för att komma från klinikchefen och ber mottagaren kontakta honom på WhatsApp. Representanten svarade inte. Det har hänt "lite grann". | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-025, U-026, U-027, U-030 | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-019 | Evidence | IT-leverantören säger att systemen är säkra. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-028 | Hög (att påståendet finns) | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| E-020 | Evidence | Ledningen vill förstå om nuvarande säkerhetsarrangemang är tillräckliga. Uppdraget är i grunden en gapanalys. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | – | Medel | – | [namn] | Koppla till asset/dataflöde | Open · 2026-12-09 |
| A-001 | Assumption | All personal med åtkomst till patientsystem, e-post och Teams använder MFA. | E-006, andrahandsuppgift |  | Låg | Risken för kontokapning underskattas. | [namn] | Fråga IT-ansvarig, se MFA-policy. | Open · 2026-12-07 |
| A-002 | Assumption | Bara läkare och sköterskor har åtkomst till patientdata, och läkare bara till egna patienter. | Andrahandsuppgift |  | Låg | Obehörig åtkomst till journaler missas i hotanalysen. | [namn] | Fråga IT-ansvarig eller verksamhetschef, se behörighetsmodell. | Open · 2026-12-07 |
| A-003 | Assumption | Patientdata lagras i Sverige och inte i molntjänster. | Andrahandsuppgift, motsägs av M365 |  | Låg | Fel trust boundaries i diagrammet. | [namn] | Fråga IT-ansvarig, se avtal och systemdokumentation. | Open · 2026-12-07 |
| A-004 | Assumption | IT-leverantören kan logga in när som helst, men bara på de tjänster de levererar. | Andrahandsuppgift |  | Låg | Leverantörsåtkomst underskattas eller överskattas. | [namn] | Se SLA och avtal, fråga kontaktpersonen. | Open · 2026-12-07 |
| A-005 | Assumption | Det finns säkerhetskopior av journaler. | "Det måste det ju finnas" |  | Låg | Återställning efter incident kan vara omöjlig. | [namn] | Fråga IT-leverantören, se backuprutin. | Open · 2026-12-07 |
| A-006 | Assumption | Ett avbrott på en dag per kvartal är acceptabelt. | Motsägs av "måste fungera hela tiden" |  | Låg | Fel prioritering av availability. | [namn] | Fråga VD eller verksamhetschef. | Open · 2026-12-07 |
| A-007 | Assumption | Personal använder gratisversioner av ChatGPT och liknande verktyg. | IT-chefens uttalande på personalmöte, återgivet av representanten (andrahand) |  | Låg | Röjande av patientdata till tredje part underskattas eller överskattas. | [namn] | Fråga IT-chef, se licenser och loggar (U-024). | Open · 2026-12-09 |
| A-008 | Assumption | Det finns riktlinjer för AI-användning. | Representanten "tror" det |  | Låg | Styrning antas finnas fast den saknas. | [namn] | Begär dokumentet (U-023). | Open · 2026-12-09 |
| A-009 | Assumption | Inmatad data i gratisversioner av AI-tjänster kan användas för träning. | Hörsägen enligt representanten |  | Låg | Fel bedömning av konfidentialitetsrisken. | [namn] | Kontrollera tjänsternas aktuella villkor. | Open · 2026-12-09 |
| A-010 | Assumption | GDPR och patientdatalagen är relevanta för MediNova; PCI DSS endast om MediNova hanterar kortuppgifter själva. | Mötessammanfattningen, ej fastställt |  | Medel | Fel krav i gapanalysen. | [namn] | Applicability matrix vecka 2 med officiella källor (U-016). | In progress · 2026-12-09; 9/12: stärkt av gruppens sammanställning i mötessammanfattning v2 (patientdatalagen, HSLF-FS 2016:40, ev. cybersäkerhetslagen) – verifieras mot officiella källor vecka 2. |
| U-001 | Unknown | Hur länge klarar varje kritisk tjänst ett avbrott, och vilken är mest kritisk? | Boiler Room 7/12 |  | Hög | Prioritering av tillgångar och availability-risk. | [namn] | Fråga VD, verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-002 | Unknown | Vilken reservrutin finns när systemen ligger nere? | Boiler Room 7/12 |  | Hög | Avgör konsekvensen av ett avbrott. | [namn] | Fråga Verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07. 9/12: återkommer i mötessammanfattning v2 ("Finns det reservrutiner och backup, och har de testats?"). |
| U-003 | Unknown | Har MediNova en egen IT-avdelning, eller avses IT-leverantören? | Boiler Room 7/12 |  | Hög | Påverkar ansvar, diagram och trust boundaries. | [namn] | Fråga VD, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-004 | Unknown | Lagras eller skickas patientdata via M365 (e-post, Teams)? | Boiler Room 7/12 |  | Hög | Motsägelse mot "inget i molnet". Påverkar dataflöden. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-005 | Unknown | Vilka externa parter delas patientdata med (1177, regioner, labb, andra)? | Boiler Room 7/12 |  | Hög | Dataflöden och trust boundaries. | [namn] | Fråga IT-ansvarig, verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-006 | Unknown | Vem är IT-driftsleverantören, vilka tjänster levererar de och vilken åtkomst har de? | Boiler Room 7/12 |  | Hög | Största externa beroendet. | [namn] | Fråga IT-ansvarig, SLA (Boiler Room 14/12) | Open · 2026-12-07; 9/12: fortfarande obesvarad (mötessammanfattning 9/12). Ställd som: "Vilka behörigheter har IT-leverantören i systemen?" |
| U-007 | Unknown | Vem beslutar om behörigheter och administratörskonton? | Boiler Room 7/12 |  | Hög | Ägarskap för IAM. | [namn] | Fråga VD, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-008 | Unknown | Gäller MFA även administratörs- och leverantörskonton? | Boiler Room 7/12 |  | Hög | Kritiskt för hotanalysen. | [namn] | Fråga IT-ansvarig, IT-leverantör (Boiler Room 14/12) | Open · 2026-12-07 |
| U-009 | Unknown | Hur loggar patienter in i portalen? Krävs inloggning i flera steg? | Boiler Room 7/12 |  | Hög | Ska analyseras med STRIDE 16/12. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07; 9/12: fortfarande obesvarad (mötessammanfattning 9/12). Ställd som: "Hur loggar patienterna in i portalen, och vilken identifieringsmetod används?" |
| U-010 | Unknown | Hur är diagnostikutrustningen uppkopplad, och vem underhåller den? | Boiler Room 7/12 |  | Hög | Nätverksgränser och leverantörsåtkomst. | [namn] | Fråga IT-ansvarig, medicinteknik (Boiler Room 14/12) | Open · 2026-12-07 |
| U-011 | Unknown | Vem upptäcker och hanterar säkerhetshändelser, och hur rapporterar personalen? | Boiler Room 7/12 |  | Hög | Incidentförmåga inför Detect-fasen. | [namn] | Fråga VD, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-012 | Unknown | Vem ansvarar för backuper, var lagras de och testas återläsning? | Boiler Room 7/12 |  | Medel | Recover-fasen: backup exists ≠ backup is trusted. | [namn] | Fråga IT-leverantör (Boiler Room 14/12) | Open · 2026-12-07. 9/12: återkommer i mötessammanfattning v2 ("Finns det reservrutiner och backup, och har de testats?"). |
| U-013 | Unknown | Vad menades med "tidsskrivning": tidbokning eller journalskrivning? | Boiler Room 7/12 |  | Låg | Påverkar vilka tjänster som är kritiska. | [namn] | Fråga Intervjupersonen (Boiler Room 14/12) | Open · 2026-12-07 |
| U-014 | Unknown | Loggas åtkomst till patientdata, så att det syns vem som läst vad? | Boiler Room 7/12 |  | Medel | Spårbarhet och repudiation i STRIDE. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-015 | Unknown | Vem äger respektive tillgång (AS-001–AS-010) hos MediNova? | Asset inventory-utkast 8/12 |  | Hög | Asset inventory kräver ägare. | [namn] | Fråga VD, verksamhetschef (Boiler Room 14/12) | Open · 2026-12-07 |
| U-016 | Unknown | Vilken betalleverantör används, och passerar kortdata MediNovas system? | Asset inventory-utkast 8/12 |  | Medel | Betalflödet i diagrammet; PCI DSS vecka 2. | [namn] | Fråga IT-ansvarig, ekonomi (Boiler Room 14/12) | Open · 2026-12-07; 9/12: fortfarande obesvarad (mötessammanfattning 9/12). Ställd som: "Vilka betaltjänster används, och hanterar Medinova kortuppgifter själva?" |
| U-017 | Unknown | Vilket system används för journal och bokning, och är de samma system? | Asset inventory-utkast 8/12 |  | Hög | Avgör antal tillgångar och dataflöden. | [namn] | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-07 |
| U-018 | Unknown | Var lagras hälsodatan: i molnet, på egna servrar eller hos leverantören? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | A-003, U-004 | Hög | Avgör datalager och trust boundaries i diagrammet. |  | Fråga IT-ansvarig, IT-leverantör (Boiler Room 14/12) | Open · 2026-12-09 |
| U-019 | Unknown | Är chatten med administrativ personal kopplad till journalen, och lagras chattarna? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-005, U-017 | Medel | Möjligt nytt dataflöde och datalager med patientdata. |  | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-020 | Unknown | Hur är laboratoriets analysutrustning och diagnosutrustning kopplad till nätet och till journalsystemet? Hur skyddas provsvaren på vägen? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-010 | Hög | Nätverksgränser, dataflöde till journal och leverantörsåtkomst. |  | Fråga IT-ansvarig, medicinteknik (Boiler Room 14/12) | Open · 2026-12-09 |
| U-021 | Unknown | Vilket journalsystem används, och hur är det anslutet till primärvården, 1177 och Försäkringskassan? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-005, U-017, E-009 | Hög | Externa dataflöden och trust boundaries. |  | Fråga IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-022 | Unknown | Vilken är den fjärde regionen? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | E-004 | Låg | Komplett bild av intressenter och externa parter. |  | Fråga VD, försäljning (Boiler Room 14/12) | Open · 2026-12-09 |
| U-023 | Unknown | Finns det skriftliga riktlinjer för AI-användning, vet personalen om dem och är användningen begränsad eller loggad tekniskt? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) |  | Hög | Styrning kontra faktisk teknisk kontroll; policy ≠ implemented control. |  | Fråga IT-chef, informationssäkerhetsansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-024 | Unknown | Har någon undersökt om patientuppgifter har matats in i AI-verktyg, och vad bygger IT-chefens uttalande på? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-023 | Hög | Möjligt röjande av patientdata till tredje part; uttalande ≠ evidens. |  | Fråga IT-chef (Boiler Room 14/12) | Open · 2026-12-09 |
| U-025 | Unknown | Har någon svarat på eller betalat efter de misstänkta meddelandena? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) |  | Hög | Avgör om det redan finns en incident med ekonomisk skada eller röjda uppgifter. |  | Fråga Ekonomi, berörd personal (Boiler Room 14/12) | Open · 2026-12-09 |
| U-026 | Unknown | Kom de misstänkta meddelandena till privata eller till jobbtelefoner och jobbmejl? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-025 | Hög | Avgör om attacken når MediNovas egna system och vilka kanaler som ingår i modellen. |  | Fråga Berörd personal, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-027 | Unknown | Har personalen fått utbildning i att känna igen sådana försök? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-025, U-011 | Medel | Visar den mänskliga förmågan att upptäcka social manipulation. |  | Fråga HR, informationssäkerhetsansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-028 | Unknown | Finns det någon rapport, något penetrationstest eller avtal som visar vad IT-leverantören faktiskt kontrollerar? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf (obesvarade frågor) | U-006, E-007, A-004 | Hög | Skiljer avtalat ansvar från verifierad kontroll; kan bli stark evidens. |  | Fråga IT-ansvarig, IT-leverantör (Boiler Room 14/12) | Open · 2026-12-09 |
| U-029 | Unknown | Har svar från AI-verktyg använts i patientarbete, och har patientsäkerheten påverkats? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | E-017, U-024 | Hög | Patientsäkerhetsrisk skild från dataskyddsrisken. |  | Fråga Verksamhetschef, medicinskt ansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-030 | Unknown | Hur ofta och hos hur många har de misstänkta meddelandena kommit? | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | E-018, U-025 | Medel | Omfattningen av vilseledningsförsöken. |  | Fråga Klinikchef, IT-ansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-031 | Unknown | Hur snabbt ska systemen vara tillbaka enligt avtalet med IT-leverantören? | Mötessammanfattning 9/12 v2 (avsnittet "Att utreda"), living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | E-007, U-006, U-028 | Hög | Avgör tillgänglighetskonsekvens och Recover-fasen. |  | Fråga IT-ansvarig, SLA (Boiler Room 14/12) | Open · 2026-12-09 |
| U-032 | Unknown | Vad står det om tillgänglighet i avtalen med de fyra regionerna? | Mötessammanfattning 9/12 v2 (avsnittet "Att utreda"), living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | E-011, U-022 | Hög | Avgör om avbrott blir ett avtalsbrott och hur vårdgarantin träffar MediNova. |  | Fråga VD, avtalsansvarig (Boiler Room 14/12) | Open · 2026-12-09 |
| U-033 | Unknown | Omfattas MediNova av cybersäkerhetslagen? | Mötessammanfattning 9/12 v2 (avsnittet "Att utreda"), living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | A-010 | Hög | Avgör tillsyn och krav på incidentrapportering; utreds i applicability matrix vecka 2. |  | Fråga Gruppen (officiella källor), VD (Boiler Room 14/12) | Open · 2026-12-09 |
| U-034 | Unknown | Vilka system och leverantörer står för nät, el, journalsystem och e-legitimation? | Mötessammanfattning 9/12 v2 (avsnittet "Att utreda"), living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | U-009, U-017, U-021 | Medel | Kritiska beroenden som inte nämndes men som verksamheten inte fungerar utan. |  | Fråga IT-ansvarig, IT-leverantör (Boiler Room 14/12) | Open · 2026-12-09 |
| U-035 | Unknown | Var kontrolleras att en patient bara kan se sina egna uppgifter? | STRIDE-förberedelse 14/12, threat-model/stride-review/vecka-2-stride-hypoteser.md | A-002, U-009 | Hög | Obehörig åtkomst till andras provsvar (Information Disclosure, DF-05). |  | Fråga IT-ansvarig | Open · 2026-12-14 |
| U-036 | Unknown | Har patientportalen skydd mot överbelastning? | STRIDE-förberedelse 14/12, threat-model/stride-review/vecka-2-stride-hypoteser.md | U-001, U-002 | Hög | Patienter kan hindras från att använda portalen (Denial of Service, DF-01). |  | Fråga IT-ansvarig, IT-leverantör | Open · 2026-12-14 |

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
| E-010 | MediNova erbjuder provtagning och har ett eget laboratorium där proverna analyseras. Ingen heltäckande vård och ingen akutvård. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | U-020 | Klientuttalande. |
| E-011 | MediNova är aktivt i fyra regioner. Tre nämndes: Skåne län, Västra Götaland och södra Stockholm. Kunderna är vårdtagare i dessa regioner. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | E-004, U-022 | Klientuttalande. Kompletterar E-004. |
| E-012 | MediNova är anslutet till primärvården, valbart som vårdgivare i 1177 och anslutet till Försäkringskassan (sjukintyg, sjukersättning, patientersättning). | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | E-009, U-005, U-021 | Klientuttalande. Externa dataflöden. |
| E-013 | Medicinsk personal har delegerats rätt att ställa diagnoser, remittera patienter vidare och utföra blodprovsanalyser. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | A-002 | Klientuttalande. |
| E-014 | Patientportalen nås utifrån och används för bokning, vårdärenden, remissbegäran, chatt med administrativ personal, identifiering av patienten och hänvisning till andra vårdgivare. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | U-009, U-019 | Klientuttalande. Central komponent för diagrammet. |
| E-015 | Betalsystem är kopplade till tidbokning och patientadministration. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | U-016 | Klientuttalande. |
| E-016 | Hälsodata lagras elektroniskt. MediNova använder Microsoft 365, ansluten diagnosutrustning och en outsourcad IT-leverantör som sköter driften. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | U-018, U-020, U-006 | Bekräftar klientbriefingen. Var datan lagras är okänt (U-018). |
| E-017 | Personal har sedan två till tre år använt AI-chattbottar, och användningen har varit utbredd. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | U-023, U-024 | Sagt som fakta av representanten. |
| E-018 | Personal har fått sms som utger sig för att komma från klinikchefen och ber mottagaren kontakta honom på WhatsApp. Representanten svarade inte. Det har hänt "lite grann". | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | U-025, U-026, U-027, U-030 | Förstahand för representantens eget sms; omfattningen är okänd. |
| E-019 | IT-leverantören säger att systemen är säkra. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Hög (att påståendet finns) | U-028 | Evidens för att påståendet görs, inte för att systemen är säkra. |
| E-020 | Ledningen vill förstå om nuvarande säkerhetsarrangemang är tillräckliga. Uppdraget är i grunden en gapanalys. | Mötessammanfattning 9/12, living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf | Martin Clarensius · 2026-12-09 | Medel | – | Ramar in uppdraget. |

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
| A-007 | Personal använder gratisversioner av ChatGPT och liknande verktyg. | IT-chefens uttalande på personalmöte, återgivet av representanten (andrahand) | Låg | Röjande av patientdata till tredje part underskattas eller överskattas. | Fråga IT-chef, se licenser och loggar (U-024). | [namn] · Open |
| A-008 | Det finns riktlinjer för AI-användning. | Representanten "tror" det | Låg | Styrning antas finnas fast den saknas. | Begär dokumentet (U-023). | [namn] · Open |
| A-009 | Inmatad data i gratisversioner av AI-tjänster kan användas för träning. | Hörsägen enligt representanten | Låg | Fel bedömning av konfidentialitetsrisken. | Kontrollera tjänsternas aktuella villkor. | [namn] · Open |
| A-010 | GDPR och patientdatalagen är relevanta för MediNova; PCI DSS endast om MediNova hanterar kortuppgifter själva. | Mötessammanfattningen, ej fastställt | Medel | Fel krav i gapanalysen. | Applicability matrix vecka 2 med officiella källor (U-016). | [namn] · In progress. 9/12: stärkt av gruppens sammanställning i mötessammanfattning v2 (patientdatalagen, HSLF-FS 2016:40, ev. cybersäkerhetslagen) – verifieras mot officiella källor vecka 2. |

## 4. Unknowns-logg

Formulera informationsluckan som en konkret fråga. Beskriv varför svaret behövs och hur teamet tänker få fram det.

| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
|---|---|---|---|---|---|---|
| U-001 | Hur länge klarar varje kritisk tjänst ett avbrott, och vilken är mest kritisk? | Prioritering av tillgångar och availability-risk. | Hög | VD, verksamhetschef | 2026-12-14 | Öppen |
| U-002 | Vilken reservrutin finns när systemen ligger nere? | Avgör konsekvensen av ett avbrott. | Hög | Verksamhetschef | 2026-12-14 | Öppen. 9/12: återkommer i mötessammanfattning v2 ("Finns det reservrutiner och backup, och har de testats?"). |
| U-003 | Har MediNova en egen IT-avdelning, eller avses IT-leverantören? | Påverkar ansvar, diagram och trust boundaries. | Hög | VD, IT-ansvarig | 2026-12-14 | Öppen |
| U-004 | Lagras eller skickas patientdata via M365 (e-post, Teams)? | Motsägelse mot "inget i molnet". Påverkar dataflöden. | Hög | IT-ansvarig | 2026-12-14 | Öppen |
| U-005 | Vilka externa parter delas patientdata med (1177, regioner, labb, andra)? | Dataflöden och trust boundaries. | Hög | IT-ansvarig, verksamhetschef | 2026-12-14 | Öppen |
| U-006 | Vem är IT-driftsleverantören, vilka tjänster levererar de och vilken åtkomst har de? | Största externa beroendet. | Hög | IT-ansvarig, SLA | 2026-12-14 | Öppen. 9/12: fortfarande obesvarad (mötessammanfattning 9/12). Ställd som: "Vilka behörigheter har IT-leverantören i systemen?" |
| U-007 | Vem beslutar om behörigheter och administratörskonton? | Ägarskap för IAM. | Hög | VD, IT-ansvarig | 2026-12-14 | Öppen |
| U-008 | Gäller MFA även administratörs- och leverantörskonton? | Kritiskt för hotanalysen. | Hög | IT-ansvarig, IT-leverantör | 2026-12-14 | Öppen |
| U-009 | Hur loggar patienter in i portalen? Krävs inloggning i flera steg? | Ska analyseras med STRIDE 16/12. | Hög | IT-ansvarig | 2026-12-14 | Öppen. 9/12: fortfarande obesvarad (mötessammanfattning 9/12). Ställd som: "Hur loggar patienterna in i portalen, och vilken identifieringsmetod används?" |
| U-010 | Hur är diagnostikutrustningen uppkopplad, och vem underhåller den? | Nätverksgränser och leverantörsåtkomst. | Hög | IT-ansvarig, medicinteknik | 2026-12-14 | Öppen |
| U-011 | Vem upptäcker och hanterar säkerhetshändelser, och hur rapporterar personalen? | Incidentförmåga inför Detect-fasen. | Hög | VD, IT-ansvarig | 2026-12-14 | Öppen |
| U-012 | Vem ansvarar för backuper, var lagras de och testas återläsning? | Recover-fasen: backup exists ≠ backup is trusted. | Medel | IT-leverantör | 2026-12-14 | Öppen. 9/12: återkommer i mötessammanfattning v2 ("Finns det reservrutiner och backup, och har de testats?"). |
| U-013 | Vad menades med "tidsskrivning": tidbokning eller journalskrivning? | Påverkar vilka tjänster som är kritiska. | Låg | Intervjupersonen | 2026-12-14 | Öppen |
| U-014 | Loggas åtkomst till patientdata, så att det syns vem som läst vad? | Spårbarhet och repudiation i STRIDE. | Medel | IT-ansvarig | 2026-12-14 | Öppen |
| U-015 | Vem äger respektive tillgång (AS-001–AS-010) hos MediNova? | Asset inventory kräver ägare. | Hög | VD, verksamhetschef | 2026-12-14 | Öppen |
| U-016 | Vilken betalleverantör används, och passerar kortdata MediNovas system? | Betalflödet i diagrammet; PCI DSS vecka 2. | Medel | IT-ansvarig, ekonomi | 2026-12-14 | Öppen. 9/12: fortfarande obesvarad (mötessammanfattning 9/12). Ställd som: "Vilka betaltjänster används, och hanterar Medinova kortuppgifter själva?" |
| U-017 | Vilket system används för journal och bokning, och är de samma system? | Avgör antal tillgångar och dataflöden. | Hög | IT-ansvarig | 2026-12-14 | Öppen |
| U-018 | Var lagras hälsodatan: i molnet, på egna servrar eller hos leverantören? | Avgör datalager och trust boundaries i diagrammet. | Hög | IT-ansvarig, IT-leverantör | 2026-12-14 | Öppen. Relaterad: A-003, U-004 |
| U-019 | Är chatten med administrativ personal kopplad till journalen, och lagras chattarna? | Möjligt nytt dataflöde och datalager med patientdata. | Medel | IT-ansvarig | 2026-12-14 | Öppen. Relaterad: U-005, U-017 |
| U-020 | Hur är laboratoriets analysutrustning och diagnosutrustning kopplad till nätet och till journalsystemet? Hur skyddas provsvaren på vägen? | Nätverksgränser, dataflöde till journal och leverantörsåtkomst. | Hög | IT-ansvarig, medicinteknik | 2026-12-14 | Öppen. Relaterad: U-010 |
| U-021 | Vilket journalsystem används, och hur är det anslutet till primärvården, 1177 och Försäkringskassan? | Externa dataflöden och trust boundaries. | Hög | IT-ansvarig | 2026-12-14 | Öppen. Relaterad: U-005, U-017, E-009 |
| U-022 | Vilken är den fjärde regionen? | Komplett bild av intressenter och externa parter. | Låg | VD, försäljning | 2026-12-14 | Öppen. Relaterad: E-004 |
| U-023 | Finns det skriftliga riktlinjer för AI-användning, vet personalen om dem och är användningen begränsad eller loggad tekniskt? | Styrning kontra faktisk teknisk kontroll; policy ≠ implemented control. | Hög | IT-chef, informationssäkerhetsansvarig | 2026-12-14 | Öppen |
| U-024 | Har någon undersökt om patientuppgifter har matats in i AI-verktyg, och vad bygger IT-chefens uttalande på? | Möjligt röjande av patientdata till tredje part; uttalande ≠ evidens. | Hög | IT-chef | 2026-12-14 | Öppen. Relaterad: U-023 |
| U-025 | Har någon svarat på eller betalat efter de misstänkta meddelandena? | Avgör om det redan finns en incident med ekonomisk skada eller röjda uppgifter. | Hög | Ekonomi, berörd personal | 2026-12-14 | Öppen |
| U-026 | Kom de misstänkta meddelandena till privata eller till jobbtelefoner och jobbmejl? | Avgör om attacken når MediNovas egna system och vilka kanaler som ingår i modellen. | Hög | Berörd personal, IT-ansvarig | 2026-12-14 | Öppen. Relaterad: U-025 |
| U-027 | Har personalen fått utbildning i att känna igen sådana försök? | Visar den mänskliga förmågan att upptäcka social manipulation. | Medel | HR, informationssäkerhetsansvarig | 2026-12-14 | Öppen. Relaterad: U-025, U-011 |
| U-028 | Finns det någon rapport, något penetrationstest eller avtal som visar vad IT-leverantören faktiskt kontrollerar? | Skiljer avtalat ansvar från verifierad kontroll; kan bli stark evidens. | Hög | IT-ansvarig, IT-leverantör | 2026-12-14 | Öppen. Relaterad: U-006, E-007, A-004 |
| U-029 | Har svar från AI-verktyg använts i patientarbete, och har patientsäkerheten påverkats? | Patientsäkerhetsrisk skild från dataskyddsrisken. | Hög | Verksamhetschef, medicinskt ansvarig | 2026-12-14 | Öppen. Relaterad: E-017, U-024 |
| U-030 | Hur ofta och hos hur många har de misstänkta meddelandena kommit? | Omfattningen av vilseledningsförsöken. | Medel | Klinikchef, IT-ansvarig | 2026-12-14 | Öppen. Relaterad: E-018, U-025 |
| U-031 | Hur snabbt ska systemen vara tillbaka enligt avtalet med IT-leverantören? | Avgör tillgänglighetskonsekvens och Recover-fasen. | Hög | IT-ansvarig, SLA | 2026-12-14 | Öppen. Relaterad: E-007, U-006, U-028 |
| U-032 | Vad står det om tillgänglighet i avtalen med de fyra regionerna? | Avgör om avbrott blir ett avtalsbrott och hur vårdgarantin träffar MediNova. | Hög | VD, avtalsansvarig | 2026-12-14 | Öppen. Relaterad: E-011, U-022 |
| U-033 | Omfattas MediNova av cybersäkerhetslagen? | Avgör tillsyn och krav på incidentrapportering; utreds i applicability matrix vecka 2. | Hög | Gruppen (officiella källor), VD | 2026-12-14 | Öppen. Relaterad: A-010 |
| U-034 | Vilka system och leverantörer står för nät, el, journalsystem och e-legitimation? | Kritiska beroenden som inte nämndes men som verksamheten inte fungerar utan. | Medel | IT-ansvarig, IT-leverantör | 2026-12-14 | Öppen. Relaterad: U-009, U-017, U-021 |
| U-035 | Var kontrolleras att en patient bara kan se sina egna uppgifter? | Avgör risken att en patient ser någon annans provsvar (DF-05). | Hög | IT-ansvarig |  | Öppen. Relaterad: A-002, U-009 |
| U-036 | Har patientportalen skydd mot överbelastning? | Avgör risken att patienter inte kommer åt portalen (DF-01). | Hög | IT-ansvarig, IT-leverantör |  | Öppen. Relaterad: U-001, U-002 |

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
