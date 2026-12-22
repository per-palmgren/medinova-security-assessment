# Manus: T-02 Patient ser en annan patients provsvar

**Vad kan hända?**
Jag har utrett T-02. En patient som är inloggad på sitt eget konto byter ett ID i en begäran och får se någon annans provsvar.

**Hur går det till?**
Patienten loggar in genom Entra ID och begär sina provsvar. I begäran finns ett ID. Patienten byter det och skickar igen. Kontrollerar ingen vem svaret tillhör, så lämnar journalsystemet ut det.

**Vad vet vi?**
Portalen nås via internet, trafiken går genom en brandvägg för webbtrafik och patienterna loggar in med Entra ID. Det visar att man kan nå portalen, men inte att svagheten finns.

**Vad antar vi, och vad vet vi inte?**
Vi antar att det finns ett ID som går att ändra. Vi vet inte var behörigheten kontrolleras, eller om brandväggen stoppar ett bytt ID.

**Varför Information Disclosure?**
Hälsouppgifter når någon som inte får se dem. Det är inte Spoofing, eftersom patienten använder sitt eget konto.

**Vad föreslår vi?**
Servern kontrollerar vid varje begäran att provsvaret tillhör den inloggade patienten. Då ger ett bytt ID inget svar.

**Vad skulle få oss att ändra oss?**
Visar ett test med två testpatienter att bytt ID alltid nekas, sänker vi sannolikheten. Lyckas testet, höjer vi den.
