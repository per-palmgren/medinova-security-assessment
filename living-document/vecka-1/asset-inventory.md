# Asset inventory och intressenter – utkast inför workshop 9/12

> **Status:** Utkast (AI-genererat, se `egna-mappar/Per/vecka-1/ai-log.md`). Bygger **bara** på klientbriefingen i kursmaterialet och Boiler Room 7/12. Nästan allt om teknik är andrahandsuppgifter från en säljare och därför antaganden eller unknowns. Prioriteringen är ett förslag som gruppen ska diskutera och motivera.

Källor: **KB** = klientbriefing i kursmaterialet ("Börja här" avsnitt 2, Boiler Room-presentationen). **BR** = Boiler Room 7/12, `living-document/boiler-room/2026-12-07-boiler-room.md`.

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

> Fråga till gruppen: Är AS-005 (identiteter) egentligen högre prioriterad, eftersom den skyddar AS-001–AS-004? Motivera valet i Living Document.

## 2. CIA-konsekvenser för de tre viktigaste tillgångarna

| Tillgång | Konfidentialitet (röjs) | Riktighet (ändras/felaktig) | Tillgänglighet (finns inte) |
|----------|-------------------------|-----------------------------|-----------------------------|
| **AS-001 Patientjournaler** | Känsliga hälsouppgifter sprids; skada för patienter, förlorat förtroende, rättsliga följder | Fel diagnos, läkemedel eller behandling – direkt patientsäkerhetsrisk | Vården kan inte se underlag; besök skjuts upp eller sker med risk |
| **AS-002 Bokning** | Röjer vem som besöker en specialistklinik (kan i sig vara känsligt) | Dubbelbokningar, missade besök, fel patient på fel tid | Inga nya besök; har hänt i två dagar (E-003) |
| **AS-003 Remisser** | Röjer hälsouppgifter och vårdbehov | Fel prioritering eller fel patient får vård | Patienter når inte MediNova; påverkar relationen till regionerna (E-004) |

**Undvik:** hoppa inte till kontroller ("inför MFA"). Dokumentera värde, beroende, konsekvens och det vi inte vet.

## 3. Intressenter

| Intressent | Intresse / påverkan | Källa |
|------------|---------------------|-------|
| Patienter | Vård, integritet, tillgång till portal och bokning | KB |
| Klinisk personal (läkare, sköterskor) | Behöver journal och bokning för att ge vård | BR, A-002 |
| Ledning / VD | Ansvarar för verksamheten och avbrott | BR |
| Administrativ personal och försäljning | Använder M365, bokning, försäljningssystem | E-001, E-005 |
| IT-leverantör (okänd) | Driftar delar av IT; åtkomst okänd | KB, E-007, U-006 |
| Microsoft | Leverantör av M365 | E-008 |
| Betalleverantör (okänd) | Hanterar betalningar | KB |
| Regioner och landsting | Kunder och remittenter | E-004 |
| 1177 | Patientflöde in | E-009 |
| Myndigheter (t.ex. Socialstyrelsen, IVO, IMY) | Tillsyn – vilka som faktiskt gäller ska utredas vecka 2 | BR (Socialstyrelsen nämndes) |

## 4. Nya unknowns att lägga in i A/E/U

| ID (förslag) | Fråga | Varför |
|--------------|-------|--------|
| U-015 | Vem äger respektive tillgång AS-001–AS-010 hos MediNova? | Asset inventory kräver ägare |
| U-016 | Vilken betalleverantör används, och passerar kortdata MediNovas system? | Betalflödet i diagrammet; PCI DSS vecka 2 |
| U-017 | Vilket system används för journal och bokning, och är de samma system? | Avgör hur många tillgångar och dataflöden det finns |
