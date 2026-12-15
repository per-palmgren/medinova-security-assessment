# Asset inventory och intressenter 

Källor: **KB** = klientbriefing i kursmaterialet ("Börja här" avsnitt 2, Boiler Room-presentationen). **BR** = Boiler Room 7/12, `living-document/boiler-room.md/2026-12-07-mötesanteckningar.md`.

## 1. Tillgångar

| ID | Tillgång | Typ | Ägare / intressent | Verksamhetsvärde | Prio (förslag) | Källa / A/E/U |
|----|----------|-----|--------------------|------------------|----------------|---------------|
| AS-001 | Patientjournaler (elektroniska) | Information + system | Okänd ägare (U-007); läkare, sköterskor, patienter | Grunden för vården; känsliga personuppgifter | **1** | KB; A-002, A-003 |
| AS-002 | Bokning och tidshantering (personal och patientens egen bokning) | Tjänst | Okänd ägare; patienter, personal | Utan bokning inga besök | **2** | E-002, E-003, U-013 |
| AS-003 | Remisshantering | Tjänst + information | Okänd ägare; regioner/landsting, remitterande vård | Patientflöde in; MediNova arbetar mot regioner | **3** | E-002, E-004, U-005 |
| AS-004 | Patientportalen | System | Okänd ägare och leverantör; patienter | Patientkontakt, nås från internet | 4 | KB; U-009 |
| AS-005 | Identiteter och inloggning (personalkonton, MFA-app) | Information + system | IT-avdelning/IT-leverantör? (U-003, U-007) | Styr all åtkomst till övriga tillgångar | 4 | E-006, A-001, U-007, U-008 |
| AS-006 | Betaltjänst för besök | Tjänst | Okänd betalleverantör; patienter | Intäkter; kritisk enligt intervjun | 5 | KB; E-002 |
| AS-007 | Microsoft 365 (e-post, Teams) | System | Microsoft (E-008), okänd intern ägare | Kommunikation; kan innehålla patientdata (U-004) | 5 | KB; E-005, U-004 |
| AS-008 | Uppkopplad diagnostikutrustning | System | Okänd underhållare (U-010) | Diagnostik; okänd koppling till nätet | 6 | KB; U-010 |
| AS-009 | Säkerhetskopior | Information | Okänd ägare (U-012) | Förmåga att återställa efter incident | 6 | A-005, U-012 |
| AS-010 | Kontinuitetsförmåga (reservrutiner) | Förmåga | Verksamhetschef? | Vård kan fortsätta vid avbrott; ingen rutin nämndes | 6 | U-002 |
| AS-011 | Laboratoriet och provresultaten | Förmåga + information | Okänd ägare (U-015); patienter, laboratoriepersonal, läkare | Provtagning och analys är en kärntjänst; svaren styr medicinska bedömningar | **2** (förslag) | E-010, U-020 |

**Diskuteras i gruppen:** var laboratoriet (AS-011) ska ligga i prioritetsordningen. Vårt förslag är 2, eftersom mötet 9 december visade att provtagning och analys är en kärntjänst. Det var inte känt när AS-001 till AS-010 prioriterades.

> **Diskuteras i gruppen:** Är AS-005 (identiteter) egentligen högre prioriterad, eftersom den skyddar AS-001–AS-004? Motivera valet i Living Document.

## 2. CIA-konsekvenser för de tre viktigaste tillgångarna

| Tillgång | Konfidentialitet (röjs) | Riktighet (ändras/felaktig) | Tillgänglighet (finns inte) |
|----------|-------------------------|-----------------------------|-----------------------------|
| **AS-001 Patientjournaler** | Känsliga hälsouppgifter sprids; skada för patienter, förlorat förtroende, rättsliga följder | Fel diagnos, läkemedel eller behandling – direkt patientsäkerhetsrisk | Vården kan inte se underlag; besök skjuts upp eller sker med risk |
| **AS-002 Bokning** | Röjer vem som besöker en specialistklinik (kan i sig vara känsligt) | Dubbelbokningar, missade besök, fel patient på fel tid | Inga nya besök; har hänt i två dagar (E-003) |
| **AS-003 Remisser** | Röjer hälsouppgifter och vårdbehov | Fel prioritering eller fel patient får vård | Patienter når inte MediNova; påverkar relationen till regionerna (E-004) |
| **AS-011 Laboratoriet** | Känsliga provresultat sprids | Fel provsvar kan leda till fel bedömning av patienten | Prover kan inte analyseras och svar försenas |

**Diskuteras i gruppen:** vilka tillgångar som ska räknas som de viktigaste. Tabellen visar nu fyra.

**Undvik:** hoppa inte till kontroller ("inför MFA"). Dokumentera värde, beroende, konsekvens och det vi inte vet.

## 3. Intressentkarta

"Påverkas" betyder att intressenten drabbas om något går fel. "Påverkar" betyder att intressenten kan förändra hur säkert det är.

| Intressent | Påverkar eller påverkas | Hur nära | Intresse eller roll | Källa |
|---|---|---|---|---|
| Patienter | Påverkas | Direkt | Vård, integritet, tillgång till portal och bokning | KB, E-014 |
| Klinisk personal och laboratoriepersonal | Båda | Direkt | Behöver journal, laboratorium och bokning för att ge vård | BR, A-002, E-010, E-013 |
| Administrativ personal och försäljning | Båda | Direkt | Bokning, chatt, Microsoft 365, försäljningssystem | E-001, E-005, E-014 |
| Ledning och verkställande direktör | Påverkar | Direkt | Ansvarar för verksamheten och beslutar om säkerheten | BR, E-020 |
| IT-leverantör (namn okänt) | Påverkar | Extern, driftar systemen | Åtkomstens omfattning är okänd | KB, E-007, E-016, U-006 |
| Microsoft | Påverkar | Extern | Leverantör av Microsoft 365 | E-008 |
| Betalleverantör (namn okänt) | Påverkar | Extern | Hanterar betalningar | KB, E-015, U-016 |
| Regioner och landsting | Båda | Extern | Kunder och remittenter | E-004, E-011 |
| 1177, primärvården och Försäkringskassan | Båda | Extern | Patientflöde, intyg och ersättning | E-009, E-012 |
| Tillsynsmyndigheter (till exempel Socialstyrelsen, IVO, IMY) | Påverkar | Extern | Tillsyn. Vilka som gäller utreds vecka 2 | BR, U-033 |

**Diskuteras i gruppen:** om ledningen och IT-leverantören är de två som påverkar säkerheten mest, och hur vi i så fall motiverar det.

## 4. Unknowns från detta arbete

U-015 till U-017 är inlagda i A/E/U-loggen.

| ID | Fråga | Varför |
|--------------|-------|--------|
| U-015 | Vem äger respektive tillgång AS-001–AS-010 hos MediNova? | Asset inventory kräver ägare |
| U-016 | Vilken betalleverantör används, och passerar kortdata MediNovas system? | Betalflödet i diagrammet; PCI DSS vecka 2 |
| U-017 | Vilket system används för journal och bokning, och är de samma system? | Avgör hur många tillgångar och dataflöden det finns |
