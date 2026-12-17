# Applicability matrix v1 – MediNova


## Översikt

| # | Instrument | Type | Preliminary status | Avgörande fråga |
|---|---|---|---|---|
| 1 | GDPR | Regulation | Likely relevant | Var lagras hälsodata, och vilka är biträden? (U-018, U-006) |
| 2 | Patientdatalagen och HSLF-FS 2016:40 | National law | Likely relevant | Uppfylls kraven på flerfaktorsautentisering och loggning? (U-009, U-014) |
| 3 | NIS2 / cybersäkerhetslagen | Directive/national law | Likely relevant | Hur många årsarbetskrafter har MediNova? (U-033) |
| 4 | PCI DSS | Industry standard | Potentially/conditionally relevant | Tar MediNova emot kortbetalningar, och hur? (U-016) |
| 5 | CER / lagen om motståndskraft | Directive/national law | Potentially/conditionally relevant | Har en myndighet pekat ut MediNova? |
| 6 | DORA | Regulation | Not established from available facts | Finns finansiell verksamhet eller finansiella kunder? |
| 7 | CRA | Regulation | Not established from available facts | Säljer eller tillhandahåller MediNova egna digitala produkter? |
| 8 | ISO/IEC 27001 | Management-system standard | Potentially/conditionally relevant | Krävs den i avtal, eller vill ledningen använda den? |

## 1. GDPR

| Field | Innehåll |
|---|---|
| **Instrument** | Dataskyddsförordningen, (EU) 2016/679. Särskilt artikel 9, 28, 32, 33 och 34. |
| **Purpose** | Skyddar enskilda när deras personuppgifter behandlas. |
| **Type** | Regulation |
| **Scope conditions** | Behandling av personuppgifter som är helt eller delvis automatiserad, av en verksamhet som är etablerad i EU (artikel 2 och 3). |
| **Known facts** | MediNova är ett svenskt bolag som lagrar hälsodata elektroniskt (E-016) och analyserar prover (E-010). IT-driften är outsourcad (E-016). Patienternas identiteter finns i Entra ID (E-023). |
| **Preliminary status** | Likely relevant |
| **Missing information** | Var hälsodata lagras (U-018). Om patientdata går via Microsoft 365 (U-004) eller har matats in i AI-verktyg (U-024). Vilken åtkomst IT-leverantören har (U-006), och om det finns biträdesavtal. |
| **Source** | [EUR-Lex, (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj) |
| **Next step** | Begär registerförteckning och biträdesavtal. Dokumentera vem som bedömer och anmäler en personuppgiftsincident till IMY inom 72 timmar (artikel 33). |
| **Berörda risker** | R-01, R-02, R-03, R-04 |

## 2. Patientdatalagen och HSLF-FS 2016:40

| Field | Innehåll |
|---|---|
| **Instrument** | Patientdatalagen (2008:355) och Socialstyrelsens föreskrifter HSLF-FS 2016:40, ändrade till och med HSLF-FS 2025:57 (gäller från 2026-02-01). |
| **Purpose** | Reglerar hur vårdgivare behandlar patientuppgifter och för journal. Kompletterar GDPR. |
| **Type** | National law med föreskrifter |
| **Scope conditions** | Vårdgivares behandling av personuppgifter inom hälso- och sjukvården (1 kap. 1 § patientdatalagen). Privata vårdgivare omfattas. |
| **Known facts** | MediNova är vårdgivare med eget laboratorium (E-010) och personal som ställer diagnoser och remitterar (E-013). Patienter når portalen utifrån (E-014). |
| **Preliminary status** | Likely relevant |
| **Missing information** | Om patienter loggar in med flera faktorer (U-009). Om åtkomst loggas och granskas (U-014). Hur behörigheter tilldelas (A-002, U-007). |
| **Source** | [Patientdatalagen](https://data.riksdagen.se/dokument/sfs-2008-355.text), 2 kap. 6 § och 4 kap. 2–3 §§. [HSLF-FS 2016:40](https://socialstyrelsen.se/kunskapsstod-och-regler/regler-och-riktlinjer/foreskrifter-och-allmanna-rad/konsoliderade-foreskrifter/201640-om-journalforing-och-behandling-av-personuppgifter-i-halso--och-sjukvarden/), 3 kap. 15 § och 4 kap. 9–11 §§. |
| **Next step** | Jämför MediNova med tre krav: flerfaktorsautentisering för patientens egen åtkomst (4 kap. 11 §), loggning av varje åtkomst (4 kap. 9–9 a §§) samt stickprov och lagring av loggar i minst fem år (4 kap. 9 b §). |
| **Berörda risker** | R-01, R-02, R-03 |

## 3. NIS2 / cybersäkerhetslagen

| Field | Innehåll |
|---|---|
| **Instrument** | Cybersäkerhetslagen (2025:1506), som genomför NIS 2-direktivet (EU) 2022/2555. I kraft sedan 2026-01-15. |
| **Purpose** | Höjer cybersäkerheten i samhällsviktiga sektorer genom krav på säkerhetsåtgärder och incidentrapportering. |
| **Type** | Directive/national law |
| **Scope conditions** | Tre villkor (1 kap. 4 §): verksamheten omfattas av bilaga 1 eller 2 till NIS 2, är etablerad i Sverige och är minst ett medelstort företag. Mindre verksamheter kan omfattas i vissa fall, till exempel om en störning kan påverka liv och hälsa (1 kap. 5 §). |
| **Known facts** | Sektor: vårdgivare (E-010), och hälso- och sjukvård finns i bilaga 1. Etablering: svenskt bolag. Storlek: cirka 60 anställda (E-028). Ett företag med minst 50 årsarbetskrafter räknas inte som litet enligt EU:s definition. |
| **Preliminary status** | Likely relevant. Alla tre villkoren ser ut att vara uppfyllda, men storleken är ungefärlig och ligger nära gränsen. |
| **Missing information** | Antal årsarbetskrafter, omsättning och balansomslutning. Om MediNova ingår i en koncern. Om bolaget redan har anmält sig. |
| **Source** | [Cybersäkerhetslagen](https://data.riksdagen.se/dokument/sfs-2025-1506.text), 1 kap. 4–5 och 9 §§, 2 kap. 2–8 §§. [Cybersäkerhetsförordningen (2025:1507)](https://data.riksdagen.se/dokument/sfs-2025-1507.text), 7 § (IVO är tillsynsmyndighet för vårdgivare). [Rekommendation 2003/361/EG](https://eur-lex.europa.eu/eli/reco/2003/361/oj), artikel 2 i bilagan. |
| **Next step** | Fråga VD om storlek och anmälan. Om lagen gäller: kontrollera att MediNova kan rapportera en betydande incident inom 24 timmar, göra en incidentanmälan inom 72 timmar och lämna slutrapport inom en månad (2 kap. 5–8 §§). |
| **Berörda risker** | R-01, R-02, R-03, R-04 |

## 4. PCI DSS

| Field | Innehåll |
|---|---|
| **Instrument** | Payment Card Industry Data Security Standard |
| **Purpose** | Skyddar kortuppgifter vid betalning. |
| **Type** | Industry standard. Gäller genom avtal med inlösare och kortnätverk, inte genom lag. |
| **Scope conditions** | Verksamheten lagrar, behandlar eller överför kortuppgifter, själv eller genom en leverantör. |
| **Known facts** | Betalsystem är kopplade till tidbokning och patientadministration (E-015). Betalleverantören är okänd (U-016). |
| **Preliminary status** | Potentially/conditionally relevant |
| **Missing information** | Om patienter betalar med kort. Om kortuppgifter passerar portalen eller bara hanteras av leverantören. Vad avtalet med inlösaren kräver (U-016). |
| **Source** | [PCI SSC, FAQ 1092](https://www.pcisecuritystandards.org/faqs/1092/) |
| **Next step** | Fråga IT-ansvarig och ekonomi. Om betalningen är helt utlagd har MediNova ändå kvar ett ansvar för att leverantören uppfyller kraven. |
| **Berörda risker** | Ingen ännu. DF-10 är inte hotanalyserat. |

## 5. CER / lagen om motståndskraft

| Field | Innehåll |
|---|---|
| **Instrument** | Lagen (2026:2139) om motståndskraft hos kritiska verksamhetsutövare, som genomför CER-direktivet (EU) 2022/2557. Träder i kraft 2027-01-01. |
| **Purpose** | Stärker förmågan att upprätthålla samhällsviktiga tjänster vid alla typer av störningar, inte bara cyberangrepp. |
| **Type** | Directive/national law |
| **Scope conditions** | Gäller först när en myndighet har beslutat att verksamheten är kritisk (2 kap. 1 §). Det kräver bland annat en samhällsviktig tjänst, kritisk infrastruktur i Sverige och en betydande störande effekt vid en incident (2 kap. 2 §). |
| **Known facts** | Hälso- och sjukvård är en av sektorerna. MediNova har cirka 60 anställda (E-028) och ingen akutvård (E-010). |
| **Preliminary status** | Potentially/conditionally relevant. Inget i underlaget tyder på att MediNova har pekats ut. |
| **Missing information** | Om MediNova har fått eller väntar ett beslut. Hur beroende regionerna är av MediNovas analyser (U-032). |
| **Source** | [Riksdagen, betänkande 2026/27:FöU4](https://www.riksdagen.se/sv/dokument-och-lagar/dokument/_he01f%C3%B6u4/). Lagtext: [lagen.nu, 2026:2139](https://lagen.nu/2026:2139) (inte en officiell källa, jämför med Svensk författningssamling). |
| **Next step** | Fråga VD om något beslut har kommit. Bevaka efter 1 januari 2027. Ett utpekande gör också MediNova till väsentlig verksamhetsutövare enligt cybersäkerhetslagen. |
| **Berörda risker** | Ingen ännu |

## 6. DORA

| Field | Innehåll |
|---|---|
| **Instrument** | Förordning (EU) 2022/2554 om digital operativ motståndskraft för finanssektorn |
| **Purpose** | Säkrar att finansiella företag klarar IT-störningar. |
| **Type** | Regulation |
| **Scope conditions** | Finansiella entiteter och deras tredjepartsleverantörer av IKT-tjänster (artikel 2). |
| **Known facts** | MediNova är vårdgivare (E-010). Att ta betalt för besök (E-015) gör inte bolaget till en finansiell entitet. |
| **Preliminary status** | Not established from available facts |
| **Missing information** | Om MediNova har finansiell verksamhet eller säljer IT-tjänster till finansiella företag. Inget tyder på det. |
| **Source** | [EUR-Lex, (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj), artikel 2 |
| **Next step** | Dokumentera varför DORA inte bedöms gälla. Betalleverantören kan omfattas, men det är leverantörens ansvar. |
| **Berörda risker** | Ingen |

## 7. CRA

| Field | Innehåll |
|---|---|
| **Instrument** | Cyberresiliensförordningen, (EU) 2024/2847 |
| **Purpose** | Ställer säkerhetskrav på produkter med digitala element under hela livscykeln. |
| **Type** | Regulation. Tillämpas fullt ut från 2027-12-11, men rapporteringskraven i artikel 14 gäller sedan 2026-09-11 (artikel 71). |
| **Scope conditions** | Riktar sig främst till tillverkare, importörer och distributörer av produkter med digitala element på EU-marknaden. Produkter som omfattas av förordningarna om medicinteknik, (EU) 2017/745 och 2017/746, är undantagna (artikel 2.2). |
| **Known facts** | MediNova använder ansluten diagnosutrustning (E-016) och har en patientportal (E-014). Inget visar att bolaget tillverkar eller säljer produkter. |
| **Preliminary status** | Not established from available facts |
| **Missing information** | Vem som har utvecklat portalen, och om MediNova tillhandahåller en egen app. |
| **Source** | [EUR-Lex, (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), artikel 2, 14 och 71 |
| **Next step** | Fråga vem som utvecklar portalen. Använd CRA som stöd när MediNova ställer krav vid inköp. |
| **Berörda risker** | Ingen |

## 8. ISO/IEC 27001

| Field | Innehåll |
|---|---|
| **Instrument** | ISO/IEC 27001:2022 |
| **Purpose** | Kraven på ett ledningssystem för informationssäkerhet. |
| **Type** | Management-system standard |
| **Scope conditions** | Frivillig. Kan användas av alla organisationer oavsett storlek och bransch. Blir bindande om ett avtal kräver den. |
| **Known facts** | Ledningen vill veta om säkerheten räcker, och uppdraget är en gapanalys (E-020). IT-leverantören säger att systemen är säkra, men har inte visat underlag (E-019). |
| **Preliminary status** | Potentially/conditionally relevant, som ramverk och inte som lagkrav |
| **Missing information** | Om avtalen med regionerna kräver certifiering (U-032). Om IT-leverantören är certifierad, och för vilken omfattning (U-028). |
| **Source** | [ISO, 27001](https://www.iso.org/standard/27001) |
| **Next step** | Fråga efter leverantörens certifikat. Låt gruppen avgöra om standarden ska vara struktur för gapanalysen. |
| **Berörda risker** | Alla, som stöd för styrning |

## Förslag till uppdateringar i AEU-loggen

| ID | Förslag |
|---|---|
| A-010 | Formuleringen om PCI DSS är för snäv. Standarden kan vara relevant även när betalningen är utlagd på en leverantör. |
| U-009 | Höj vikten: flerfaktorsautentisering för patienters egen åtkomst är ett föreskriftskrav (HSLF-FS 2016:40, 4 kap. 11 §). |
| U-014 | Höj prioriteten från Medel till Hög: loggning och kontroll av åtkomst är lagkrav (4 kap. 3 § patientdatalagen). |
| U-033 | Ändra till In progress: lagen är sannolikt relevant. Kvar att bekräfta är antal årsarbetskrafter och ekonomiska uppgifter. |
