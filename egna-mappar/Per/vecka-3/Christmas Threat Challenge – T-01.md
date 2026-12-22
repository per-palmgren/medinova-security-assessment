# Threat Challenge: T-01 Kontoövertagande

22 dec. 2026 · @Per

**Vi försvarar T-01 som ett rimligt men inte bevisat hot.** Vägen in stöds av fakta från MediNova. Den avgörande länken, att ett lösenord räcker, är obekräftad (U-009).

| Fråga | Svar |
| --- | --- |
| **1. Vad kan hända?** | En angripare loggar in som en riktig patient med patientens stulna lösenord och läser patientens provsvar. |
| **2. Var?** | Patient → WAF och portal (DF-01) → Entra ID (DF-02) → patientkonto (DF-03). Provsvaren röjs i DF-04 till DF-07. |
| **3. Hur?** | 1) Lösenordet stjäls genom nätfiske eller en läcka. 2) Angriparen loggar in via internet, och WAF:en ser en normal inloggning. 3) Entra ID godkänner lösenordet och ger en session. 4) Portalen visar provsvaren. |
| **4. Vad måste vara sant?** | Portalen nås från internet. Angriparen har rätt lösenord. Lösenordet räcker för att logga in. Kontot ger tillgång till provsvar. |
| **5. Vilka fakta stödjer det?** | Portalen nås från internet (E-014, E-021). Trafiken går via WAF till Entra ID (E-022), patienternas enda inloggning (E-023). |
| **6. Vad antar vi?** | Patienter loggar in med användarnamn och lösenord (A-013, låg säkerhet). Provsvar visas i portalen. Båda bygger på kursmaterialet, inte på uppgifter från MediNova. |
| **7. Vad vet vi inte?** | Krävs flera steg vid inloggning (U-009)? Begränsas upprepade misslyckade försök (U-042)? Loggas åtkomst till patientdata (U-014)? Vem upptäcker ett intrång (U-011)? |
| **8. Varför Spoofing?** | Angriparen utger sig för att vara patienten och systemet godtar det. Autentiseringen brister, och röjda provsvar är följden. I T-02 är rätt person inloggad men ser fel patients data (Information Disclosure). |
| **9. Vilken kontroll, och hur?** | MFA i Entra ID bryter steg 3: ett stulet lösenord räcker inte längre. Patienten kan ändå luras att godkänna inloggningen. Spärr efter misslyckade försök försvårar bara gissning. |
| **10. Vad ändrar bedömningen?** | **Förkasta:** inloggning sker utan lösenord, till exempel med BankID. **Sänk sannolikheten:** MFA krävs redan. **Sänk konsekvensen:** provsvar visas inte i portalen. **Höj sannolikheten:** loggar visar kapade patientkonton. |

Källa: A/E/U-loggen. E = evidens, A = antagande, U = okänt, DF = dataflöde.
