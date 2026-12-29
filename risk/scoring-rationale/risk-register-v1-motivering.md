# Motivering av poäng – Risk Register v1

Hör till [risk-register-v1.md](../risk-register-v1.md). Riskerna R-01, R-02 och R-03 bygger på threat records T-01, T-02 och T-03. Motiveringen skrevs av Martin Clarensius i `risk/README.md` och flyttades hit 17/12. Motiveringen för R-04 (T-04) står sist. Gruppen är överens om poängen 3 × 5 = 15 och om IT-ansvarig som ägare (29/12). Nivån med åtgärd är fortfarande ett förslag.

Nivåer enligt kursens Risk Scoring Rubric: 1–4 Low, 5–9 Moderate, 10–16 High, 17–25 Critical.

**Inherent risk (utan åtgärd)**

| Hot | Sannolikhet | Motivering sannolikhet | Konsekvens | Motivering konsekvens | Uträkning | Nivå |
|---|---|---|---|---|---|---|
| T-01 Kontoövertagande med stulet lösenord | 4 | Portalen nås från internet (E-021). Patienter loggar in bara mot Entra ID (E-022, E-023), och troligen räcker lösenordet (antagande, U-009). Nätfiske och återanvända lösenord är vanliga. | 4 | En patients hälsodata och provsvar röjs, och angriparen kan boka eller avboka i patientens namn. Inloggningen ser legitim ut och upptäcks kanske inte. Gäller en patient per övertaget konto. | 4 × 4 = 16 | High |
| T-02 Patient ser andras provsvar | 3 | Det är okänt om kontrollen finns (U-035). Att den finns bygger på en gissning med låg säkerhet (A-012). Angriparen behöver bara vara inloggad och ändra ett ID i begäran. | 5 | Många patienters provsvar kan läsas av en enda person. Det är en personuppgiftsincident som kan behöva anmälas till IMY och skadar förtroendet för MediNova. | 3 × 5 = 15 | High |
| T-03 Åtkomst till journaler kan inte spåras | 4 | Det är okänt om åtkomst loggas (U-014). Utan logg finns inget som avskräcker personal eller andra från att läsa journaler av nyfikenhet. | 4 | Obehörig läsning av journaler upptäcks inte och kan inte utredas. MediNova kan inte visa vem som läst vad, vilket krävs vid en incident. | 4 × 4 = 16 | High |

**Preliminär residual risk (med åtgärd)**

| Hot | Sannolikhet | Konsekvens | Uträkning | Nivå | Vad åtgärden ändrar |
|---|---|---|---|---|---|
| T-01 | 2 | 4 | 2 × 4 = 8 | Moderate | Sannolikheten sjunker eftersom lösenordet inte räcker. Konsekvensen är densamma om angriparen ändå lurar patienten att lämna ut koden. |
| T-02 | 1 | 5 | 1 × 5 = 5 | Moderate | Sannolikheten sjunker om kontrollen finns och testas. Konsekvensen är densamma om kontrollen fallerar. |
| T-03 | 2 | 3 | 2 × 3 = 6 | Moderate | Sannolikheten sjunker eftersom loggen avskräcker. Konsekvensen sjunker eftersom åtkomsten kan utredas i efterhand. Förutsätter att loggen granskas. |

**Varför åtgärderna fungerar**

- **T-01:** Hotet bygger på att lösenordet räcker. Med ett extra steg kan angriparen inte logga in med bara lösenordet, och spärren gör det svårare att gissa sig fram.
- **T-02:** Hotet bygger på att systemet litar på patient-ID:t i begäran. Kontrollen tar bort just den möjligheten.
- **T-03:** Hotet bygger på att det inte finns något bevis. En logg som inte går att ändra ger beviset, och vetskapen om att loggen granskas avskräcker.

**Att undersöka**

- **T-01:** Vilken inloggningsmetod som passar patienter, till exempel BankID, och vad den kostar i licenser (U-009).
- **T-02:** Om kontrollen redan finns (U-035, A-012). Ett test i en testmiljö skulle göra antagandet till evidens.
- **T-03:** Om loggning redan finns (U-014).

## R-04 (T-04)

| | Sannolikhet | Konsekvens | Uträkning | Nivå | Motivering |
|---|---|---|---|---|---|
| Utan åtgärd | 3 | 5 | 3 × 5 = 15 | High | Scenariot är realistiskt. Det finns bara ett eller två leverantörskonton och de beskrivs som särskilt skyddade (E-027), vilket talar mot en fyra. Vi vet inte vad skyddet består av eller om MFA krävs (U-008, U-039), vilket talar mot en tvåa. Konsekvensen är 5 eftersom kontot når journalsystemet, identitetstjänsten och patientportalen samtidigt. |
| Med åtgärd (förslag) | 2 | 5 | 2 × 5 = 10 | High | MFA, personliga konton och åtkomst bara vid behov sänker sannolikheten. Konsekvensen är densamma om ett administratörskonto ändå tas över. |

**Vad som skulle ändra bedömningen:** Besked om MFA redan krävs, om kontona är delade och vad säkerhetsgranskningen visade (U-008, U-039, U-040).
