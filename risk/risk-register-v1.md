# Risk Register v1 – MediNova


Nivåer enligt kursens Risk Scoring Rubric: 1–4 Low, 5–9 Moderate, 10–16 High, 17–25 Critical.

## Översikt

| Risk ID | Risk title | Hot | Sannolikhet | Konsekvens | Poäng | Nivå | Risk owner |
|---|---|---|---|---|---|---|---|
| R-01 | Kontoövertagande i patientportalen med stulet lösenord | T-01 | 4 | 4 | 16 | High | IT-ansvarig |
| R-02 | Patient ser en annan patients provsvar | T-02 | 3 | 5 | 15 | High | Förvaltaren av journalsystemet (okänd, U-037) |
| R-03 | Åtkomst till patientjournaler kan inte spåras | T-03 | 4 | 4 | 16 | High | Verksamhetschef |
| R-04 | Övertaget administratörskonto hos IT-leverantören | T-04 | 3 | 5 | 15 | High | IT-ansvarig |

## R-01 – Kontoövertagande i patientportalen

| Field | Innehåll |
|---|---|
| **Risk ID** | R-01 |
| **Risk title** | Kontoövertagande i patientportalen med stulet lösenord |
| **Affected asset** | AS-004 Patientportalen, AS-005 Identiteter och inloggning, AS-011 Provresultaten |
| **Component** | Patientportalen och Entra ID, DF-01 till DF-03 |
| **Threat category** | Spoofing (STRIDE), [T-01](../threat-model/threat-records/T-01-patient-account-takeover.md) |
| **Threat scenario** | En angripare loggar in som en riktig patient med patientens stulna användarnamn och lösenord och läser patientens provsvar. |
| **Vulnerability / weakness** | Ett lösenord kan räcka för att logga in. Det är inte bekräftat (U-009). |
| **Attack path** | Angriparen får tag på lösenordet, till exempel genom nätfiske eller en tidigare läcka, och loggar in över internet. WAF:en släpper igenom begäran eftersom den ser ut som en vanlig inloggning. Entra ID utfärdar en token och portalen visar provsvaren. |
| **Potential consequences** | Patientens hälsouppgifter röjs. Angriparen kan boka eller avboka i patientens namn. Personuppgiftsincident som kan behöva anmälas till IMY, och skadat förtroende. |
| **Existing controls** | Portalen står i en DMZ (E-021). En WAF finns (E-022). Patienter finns bara i Entra ID, inte i lokal AD (E-023). Inloggning i flera steg och spärr efter misslyckade försök är inte verifierade. |
| **Likelihood** | 4 |
| **Impact** | 4 |
| **Initial risk score** | 16 – High |
| **Proposed treatment** | Reduce. Kräv inloggning i flera steg för patienter, och spärra eller fördröj inloggningen efter upprepade misslyckade försök. |
| **Risk owner** | IT-ansvarig, tillsammans med den som förvaltar Entra ID |
| **Assumptions / unknowns** | U-009 (om flera steg krävs), U-014 (om åtkomst loggas). Flerfaktorsautentisering är ett föreskriftskrav för patienters egen åtkomst (HSLF-FS 2016:40, 4 kap. 11 §). Kravet visar inte att skyddet finns. Om det visar sig finnas ska sannolikheten sänkas. |
| **Residual risk** | Inte bedömd. Bedöms när åtgärderna är införda och testade. Gruppens förväntade nivå: 2 × 4 = 8, Moderate. | 
| **Change trigger** | Bekräftas det att flerfaktorsautentisering redan krävs för patienter sänks sannolikheten från 4 till 2 (2 × 4 = 8, Moderate) (U-009). Visar loggar att patientkonton har tagits över höjs sannolikheten från 4 till 5 (5 × 4 = 20, Critical). Bekräftas det att enbart lösenord räcker är sannolikheten kvar på 4, eftersom bedömningen redan utgår från det (A-013). Visar det sig att provsvar inte visas i portalen omprövas konsekvensen. |

## R-02 – Patient ser en annan patients provsvar

| Field | Innehåll |
|---|---|
| **Risk ID** | R-02 |
| **Risk title** | Patient ser en annan patients provsvar |
| **Affected asset** | AS-001 Patientjournaler, AS-011 Provresultaten |
| **Component** | Patientportalen och journalsystemet, DF-04 till DF-07 |
| **Threat category** | Information Disclosure (STRIDE), [T-02](../threat-model/threat-records/T-02-patient-views-another-patients-lab-results.md) |
| **Threat scenario** | En inloggad patient ändrar patient-ID i en begäran och får se någon annans provsvar. |
| **Vulnerability / weakness** | Systemet kanske inte kontrollerar att provsvaren tillhör den inloggade patienten (U-035). |
| **Attack path** | Angriparen loggar in med sitt eget konto, hittar ett ID i begäran, byter till en annan patients ID och skickar den igen. Att begäran innehåller ett ID som går att ändra är inte bekräftat. |
| **Potential consequences** | Många patienters provsvar kan läsas av en enda person. Personuppgiftsincident som kan behöva anmälas till IMY, och skadat förtroende. |
| **Existing controls** | Inloggning krävs (E-022, E-023). Kontroll av vem som äger provsvaret är inte verifierad. Brandväggsansvarig tror att journalsystemet gör den (A-012, låg säkerhet). En WAF finns (E-022), men det är okänt om den stoppar ett ändrat ID (U-043). |
| **Likelihood** | 3 |
| **Impact** | 5 |
| **Initial risk score** | 15 – High |
| **Proposed treatment** | Reduce. Kontrollera på serversidan vid varje begäran att provsvaret tillhör den inloggade patienten. Utgå från identiteten i sessionen, aldrig från ett ID som patienten skickar. Testa kontrollen i testmiljö och granska loggar efter tidigare obehörig åtkomst. |
| **Risk owner** | Förvaltaren av journalsystemet. Personen är okänd (U-037). |
| **Assumptions / unknowns** | A-012, U-035, U-037, U-041 (hur journalsystemet vet vilken patient som är inloggad) och U-043 (om WAF:en stoppar ett ändrat ID). Det är inte känt om svagheten finns eller har utnyttjats. Muntliga uppgifter 16/12 (E-029, E-030) tyder på att det kan ha hänt. De är inte verifierade, så sannolikheten är kvar på 3. Se U-048. |
| **Residual risk** | Preliminär bedömning: 1 × 5 = 5, Moderate, förutsatt att kontrollen är införd och testad. Bedöms om efter testet. |
| **Change trigger** | Bekräftar loggen att en patient har sett en annan patients uppgifter höjs sannolikheten från 3 till 4 (4 × 5 = 20, Critical) (U-048). Visar ett test att kontrollen finns och fungerar sänks sannolikheten. |

## R-03 – Åtkomst till patientjournaler kan inte spåras

| Field | Innehåll |
|---|---|
| **Risk ID** | R-03 |
| **Risk title** | Åtkomst till patientjournaler kan inte spåras |
| **Affected asset** | AS-001 Patientjournaler |
| **Component** | Journalsystemet och journaldatabasen. T-03 anger DF-04 till DF-07. STRIDE-hypotesen anger DF-11 (personalens åtkomst). Gruppen behöver välja eller ta med båda. |
| **Threat category** | Repudiation (STRIDE), [T-03](../threat-model/threat-records/T-03-repudiation-patient-record-access.md) |
| **Threat scenario** | En användare läser en patients journal och nekar sedan till det. MediNova kan inte visa vem som har läst vad. |
| **Vulnerability / weakness** | Loggar över åtkomst kan saknas eller vara ofullständiga (U-014). |
| **Attack path** | En användare öppnar en journal utan att behöva den i arbetet. Åtkomsten loggas inte med identitet, patient och tidpunkt. När användaren nekar finns inget som går att kontrollera. |
| **Potential consequences** | Obehörig läsning upptäcks inte och kan inte utredas. Incidentutredningar försenas, och det blir oklart vem som är ansvarig. |
| **Existing controls** | Inga verifierade. Om åtkomst loggas och om loggar granskas är okänt (U-014). |
| **Likelihood** | 4 |
| **Impact** | 4 |
| **Initial risk score** | 16 – High |
| **Proposed treatment** | Reduce. Logga varje åtkomst med användare, patient, tidpunkt och åtgärd. Skydda loggen mot ändring och granska den regelbundet. |
| **Risk owner** | Verksamhetschefen ansvarar för granskningen. Journalsystemets förvaltare (U-037) tar fram loggen. |
| **Assumptions / unknowns** | U-014. Hur länge loggar sparas och vem som äger dem är okänt. Loggning, stickprovskontroller och lagring i minst fem år är föreskriftskrav (HSLF-FS 2016:40, 4 kap. 9–9 b §§). Kravet visar inte att det görs. |
| **Residual risk** | Inte bedömd. Bedöms när loggning och granskning är införda och testade. Gruppens förväntade nivå: 2 × 3 = 6, Moderate. |
| **Change trigger** | **Likelihood increases:** If an investigation or log review shows that patient record access is not logged consistently, or that logs can be modified or deleted without detection. **Likelihood decreases:** If verification confirms that all patient record access through DF-04–DF-07 and DF-11 is logged with user identity, patient record, timestamp and action, and that logs are protected and regularly reviewed. **Impact changes:** If the investigation shows that access logs are available and sufficient to identify affected users and patient records, reassess the impact. If logging gaps prevent investigations, the impact may remain high. |

## R-04 – Övertaget administratörskonto hos IT-leverantören

| Field | Innehåll |
|---|---|
| **Risk ID** | R-04 |
| **Risk title** | Övertaget administratörskonto hos IT-leverantören |
| **Affected asset** | AS-001 Patientjournaler, AS-004 Patientportalen, AS-005 Identiteter och inloggning |
| **Component** | Hanteringsnätverket och admininloggningen, DF-15a till DF-15d |
| **Threat category** | Elevation of Privilege (STRIDE), [T-04](../threat-model/threat-records/T-04-vendor-admin-account-takeover.md) |
| **Threat scenario** | En angripare tar över ett av leverantörens administratörskonton och når journalsystemet, identitetstjänsten och patientportalen. |
| **Vulnerability / weakness** | Flerfaktorsautentisering för leverantörskonton är inte bekräftad (U-008, U-039). Kontona kan vara delade (U-039) och leverantören kan troligen logga in när som helst (A-004, låg säkerhet). |
| **Attack path** | Angriparen får tag på inloggningsuppgifterna, till exempel genom nätfiske mot en anställd hos leverantören, loggar in på distans som leverantören och använder kontots rättigheter. |
| **Potential consequences** | Patientdata kan kopieras i stor mängd, konton och journaler kan ändras och system kan stängas av eller krypteras. Aktiviteten kan se ut som vanligt leverantörsarbete. |
| **Existing controls** | Ett eller två särskilt skyddade leverantörskonton (E-027). Vad skyddet består av är okänt. Det finns ett SLA (E-007), men innehållet är inte granskat (U-006). |
| **Likelihood** | 3. Få konton gör angreppsytan liten, men skyddet och åtkomsttiderna är inte verifierade. |
| **Impact** | 5. Kontot når flera centrala system samtidigt, så konfidentialitet, riktighet och tillgänglighet påverkas. |
| **Initial risk score** | 15 – High |
| **Proposed treatment** | Reduce. Kräv flerfaktorsautentisering och personliga konton. Begränsa kontona till de system leverantören förvaltar. Öppna åtkomsten bara när den behövs och är godkänd. Logga och granska alla admininloggningar. |
| **Risk owner** | IT-ansvarig. Vem som beslutar om administratörskonton är okänt (U-007). |
| **Assumptions / unknowns** | A-004, U-006, U-007, U-008, U-014, U-039, U-040. |
| **Residual risk** | Inte bedömd. Bedöms när åtgärderna är införda och testade. Förslag på förväntad nivå, inte beslutat av gruppen: 2 × 5 = 10, High. |
| **Change trigger** | Bekräftas det att flerfaktorsautentisering redan krävs och att kontona är personliga sänks sannolikheten från 3 till 2 (2 × 5 = 10, High) (U-008, U-039). Visar det sig att flerfaktorsautentisering saknas eller att kontona delas höjs sannolikheten från 3 till 4 (4 × 5 = 20, Critical). Resultatet av säkerhetsgranskningen kan ändra sannolikheten åt båda hållen (U-040). Når kontot färre system än vi antar omprövas konsekvensen (U-006). |

## Gruppen behöver besluta

1. Om R-03 gäller patientportalen (DF-04 till DF-07), personalens åtkomst (DF-11) eller båda. Förslag: båda, eftersom scenariot (någon läser en journal och det går inte att visa vem) och åtgärden (logga varje åtkomst) är desamma.
2. Vem som granskar registret. Ingen granskar sin egen del enligt rollavtalet.
