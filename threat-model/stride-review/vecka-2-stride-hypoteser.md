# STRIDE – första hothypoteser (vecka 2)

> **Status:** Utkast skrivet av Claude (AI) tillsammans med Martin. Inte granskat av gruppen.
> Hoten är hypoteser utifrån nuläget, inte konstaterade brister. Inget är testat.

Diagram: [nuläget](../../diagrams/data-flows/vecka-2-medinova-nulaget.png)
Logg: [AEU-loggen](../../living-document/AEU-Logg/assumptions-evidence-unknowns.md)

| STRIDE | Dataflöde | Möjligt hot | Det här vet vi inte | Möjlig lösning |
|---|---|---|---|---|
| **Spoofing** | DF-01 | Någon loggar in som en patient med ett stulet lösenord | Hur loggar patienter in i portalen, och krävs flera steg? **(U-009)** | Inloggning i flera steg, till exempel BankID, och spärr efter många felaktiga försök |
| **Tampering** | DF-13 | Ett provsvar ändras på vägen från laboratoriet till journalen | Hur är utrustningen kopplad till journalsystemet, och hur skyddas provsvaren på vägen? **(U-020)** | Krypterad överföring, kontroll av att svaret inte har ändrats, och bara godkänd utrustning får skicka |
| **Repudiation** | DF-11 | En anställd nekar till att ha läst eller ändrat en journal, och det går inte att bevisa | Loggas åtkomsten, så att det syns vem som har läst vad? **(U-014)** | Personliga konton och en logg som användaren inte själv kan ändra, som granskas regelbundet |
| **Information Disclosure** | DF-05 | En inloggad patient ändrar ett ID och ser någon annans provsvar | Var kontrolleras att en patient bara kan se sina egna uppgifter? **(U-035)** | Journalsystemet kontrollerar vid varje begäran att uppgiften tillhör den inloggade patienten |
| **Denial of Service** | DF-01 | Portalen överbelastas så att patienter inte kommer åt den | Har patientportalen skydd mot överbelastning? **(U-036)** | Skydd som filtrerar och begränsar antalet anrop, övervakning som larmar och en reservrutin för bokning |
| **Elevation of Privilege** | DF-15 | Någon tar över leverantörens konto och får administratörsrätt | Vilken åtkomst har IT-leverantören, och vad får deras konto göra? **(U-006)** | Minsta möjliga behörighet, inloggning i flera steg och åtkomst som bara öppnas när den behövs |
