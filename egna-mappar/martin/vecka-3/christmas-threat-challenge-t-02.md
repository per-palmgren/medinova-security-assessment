# Christmas Threat Challenge: T-02 Patient ser en annan patients provsvar

**1. Vad kan hända?**
En patient som är inloggad på sitt eget konto byter ID i en begäran om provsvar och får se en annan patients provsvar.

**2. Var?**
I flödet DF-04 till DF-07: patient, patientportal, journalsystem, journaldatabas och tillbaka. Den svaga punkten är DF-05, där portalen hämtar provsvar från journalsystemet.

**3. Hur?**
1. Angriparen loggar in som sig själv via Entra ID.
2. Angriparen begär sina provsvar och hittar ett ID i begäran.
3. Angriparen byter till en annan patients ID och skickar begäran igen.
4. Portalen skickar den vidare. Journalsystemet lämnar ut svaret utan att kontrollera vem det tillhör.

**4. Vad måste vara sant?**
- Portalen går att nå från internet.
- Patienter kan se provsvar i portalen.
- Begäran innehåller ett ID som patienten kan ändra och som kan gissas eller hittas.
- Kontrollen av vem provsvaret tillhör saknas eller är felaktig i alla led.

**5. Vilka fakta stödjer scenariot?**
- Portalen står i en DMZ och trafiken kommer in via internet (E-021).
- Trafiken går genom en webbapplikationsbrandvägg till Entra ID (E-022).
- Patienter autentiseras bara mot Entra ID (E-023).

Fakta visar att en patient kan nå portalen och logga in. De visar **inte** att svagheten finns.

**6. Vad antar vi?**
- Provsvar visas i portalen så som i kursens dataflöde.
- Begäran innehåller ett ID som går att ändra.
- Journalsystemet kontrollerar vem uppgiften tillhör (A-012, låg säkerhet). Hotet bygger på att detta kan vara fel.

**7. Vad vet vi inte?**
- Var kontrollen görs (U-035).
- Hur journalsystemet vet vilken patient som är inloggad, när identiteten kommer från Entra ID i molnet (U-041, E-025).
- Vem som förvaltar journalsystemet (U-037).
- Om åtkomst loggas (U-014).
- Om brandväggen upptäcker att någon byter ID (U-043).

**8. Varför Information Disclosure?**
Följden är att hälsouppgifter når någon som inte får se dem. Angriparen använder sitt eget konto och utger sig inte för att vara någon annan, så det är inte Spoofing.

**9. Vilken åtgärd, och hur hjälper den?**
Kontroll på serversidan vid varje begäran att provsvaret tillhör den inloggade patienten. Identiteten hämtas från sessionen, aldrig från ett ID som patienten skickar. Det stoppar steg 4: ett bytt ID ger inget svar. Nekade försök loggas så att de kan upptäckas. Åtgärden sänker sannolikheten, men konsekvensen är densamma om den misslyckas.

**10. Vad skulle få oss att ändra bedömningen?**
- **Förkasta:** patienter kan inte se provsvar i portalen.
- **Sänka sannolikheten:** ett test med två testpatienter visar att bytt ID alltid nekas.
- **Höja sannolikheten:** testet lyckas, eller loggar visar att någon har läst andras svar.
