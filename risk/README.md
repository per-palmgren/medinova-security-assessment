# Risk

- `risk-register-v1.xlsx` – påbörjas Preparation II (17/12)
- `scoring-rationale/` – motivering av likelihood (1–5) och impact (1–5)

## Riskpoäng och motivering

Risk = sannolikhet (1–5) × konsekvens (1–5). Nivåer: 1–5 låg, 6–12 medel, 15–25 hög. Gränserna är ett antagande och ska stämmas av mot Risk Scoring Rubric.

**Inherent risk (utan åtgärd)**

| Hot | Sannolikhet | Motivering sannolikhet | Konsekvens | Motivering konsekvens | Uträkning | Nivå |
|---|---|---|---|---|---|---|
| T-01 Kontoövertagande med stulet lösenord | 4 | Portalen nås från internet (E-021). Patienter loggar in bara mot Entra ID (E-022, E-023), och troligen räcker lösenordet (antagande, U-009). Nätfiske och återanvända lösenord är vanliga. | 4 | En patients hälsodata och provsvar röjs, och angriparen kan boka eller avboka i patientens namn. Inloggningen ser legitim ut och upptäcks kanske inte. Gäller en patient per övertaget konto. | 4 × 4 = 16 | Hög |
| T-02 Patient ser andras provsvar | 3 | Det är okänt om kontrollen finns (U-035). Att den finns bygger på en gissning med låg säkerhet (A-012). Angriparen behöver bara vara inloggad och ändra ett ID i begäran. | 5 | Många patienters provsvar kan läsas av en enda person. Det är en personuppgiftsincident som kan behöva anmälas till IMY och skadar förtroendet för MediNova. | 3 × 5 = 15 | Hög |
| T-03 Åtkomst till journaler kan inte spåras | 4 | Det är okänt om åtkomst loggas (U-014). Utan logg finns inget som avskräcker personal eller andra från att läsa journaler av nyfikenhet. | 4 | Obehörig läsning av journaler upptäcks inte och kan inte utredas. MediNova kan inte visa vem som läst vad, vilket krävs vid en incident. | 4 × 4 = 16 | Hög |

**Preliminär residual risk (med åtgärd)**

| Hot | Sannolikhet | Konsekvens | Uträkning | Nivå | Vad åtgärden ändrar |
|---|---|---|---|---|---|
| T-01 | 2 | 4 | 2 × 4 = 8 | Medel (nedre delen) | Sannolikheten sjunker eftersom lösenordet inte räcker. Konsekvensen är densamma om angriparen ändå lurar patienten att lämna ut koden. |
| T-02 | 1 | 5 | 1 × 5 = 5 | Låg | Sannolikheten sjunker om kontrollen finns och testas. Konsekvensen är densamma om kontrollen fallerar. |
| T-03 | 2 | 3 | 2 × 3 = 6 | Medel | Sannolikheten sjunker eftersom loggen avskräcker. Konsekvensen sjunker eftersom åtkomsten kan utredas i efterhand. Förutsätter att loggen granskas. |

## Åtgärder

| Hot | Åtgärd | Treatment | Owner | Preliminär residual risk |
|---|---|---|---|---|
| T-01 Kontoövertagande med stulet lösenord | Kräv inloggning i flera steg för patienter i Entra ID och spärra eller fördröj inloggningen efter upprepade felaktiga försök. | Reduce (minskar sannolikheten) | IT-ansvarig, tillsammans med den som förvaltar Entra ID | Låg till medel. Kvar finns risken att någon lurar patienten att lämna ut både lösenord och kod. |
| T-02 Patient ser andras provsvar | Journalsystemet kontrollerar vid varje begäran att provsvaren tillhör den inloggade patienten. Kontrollen ska utgå från identiteten i sessionen och aldrig från ett ID som patienten själv skickar. | Reduce (minskar sannolikheten) | Förvaltaren av journalsystemet (U-037). Personen är okänd, och det är i sig en lucka. | Låg, om kontrollen finns och testas |
| T-03 Åtkomst till journaler kan inte spåras | Logga varje gång någon läser eller ändrar en journal, med vem, vilken patient, när och vad som gjordes. Loggen ska skyddas så att användarna inte kan ändra den, och någon ska granska den regelbundet. | Reduce (minskar sannolikheten och gör det möjligt att utreda i efterhand) | Journalsystemets förvaltare tar fram loggen. Verksamhetschefen ansvarar för att den granskas. | Medel. En logg som ingen läser hjälper inte, så åtgärden förutsätter tid och rutin för granskning. |

**Varför åtgärderna fungerar**

- **T-01:** Hotet bygger på att lösenordet räcker. Med ett extra steg kan angriparen inte logga in med bara lösenordet, och spärren gör det svårare att gissa sig fram.
- **T-02:** Hotet bygger på att systemet litar på patient-ID:t i begäran. Kontrollen tar bort just den möjligheten.
- **T-03:** Hotet bygger på att det inte finns något bevis. En logg som inte går att ändra ger beviset, och vetskapen om att loggen granskas avskräcker.

**Att undersöka**

- **T-01:** Vilken inloggningsmetod som passar patienter, till exempel BankID, och vad den kostar i licenser (U-009).
- **T-02:** Om kontrollen redan finns (U-035, A-012). Ett test i en testmiljö skulle göra antagandet till evidens.
- **T-03:** Om loggning redan finns (U-014).
