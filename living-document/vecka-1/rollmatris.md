# Roll- och ansvarsmatris – utkast inför workshop 9/12

> **Status:** Utkast (AI-genererat, se `egna-mappar/Per/vecka-1/ai-log.md`). Rollbeskrivningarna bygger på studieguiden, inte på jobbannonserna. **Verifiera och komplettera mot jobbannonserna i Canvas på workshopen** – det är där kursen vill att ni översätter HR-språk till ansvar.

## 1. Rollerna – vad äger, analyserar, beslutar och samarbetar de om?

| Roll | Äger | Analyserar | Beslutar / rekommenderar | Samarbetar med | Typ av arbete |
|------|------|-----------|--------------------------|----------------|---------------|
| **SOC-analytiker** | Larm, triage och den tekniska utredningen av händelser | Loggar, larm, tekniska spår (t.ex. inloggningar, nätverkstrafik) | Eskalerar och föreslår tekniska åtgärder; beslutar inte om verksamhetsrisk | Informationssäkerhetsansvarig, IT-leverantör | Operativ incidenthantering, teknisk analys |
| **Informationssäkerhetsansvarig (ISO)** | Organisationens informationssäkerhetsarbete, policy och klassning | Risker för verksamhetens information, konsekvens för C/I/A | Prioriterar åtgärder och tar fram beslutsunderlag till ledningen | Ledning, GRC, SOC, verksamhetschefer | Styrning |
| **GRC-/processpecialist** | Processer, regelefterlevnad, avtal och kontrollramverk | Om krav (lag, avtal, standard) uppfylls och vem som äger vad | Föreslår processer, roller och kontroller; följer upp efterlevnad | ISO, jurist/dataskyddsombud, leverantörsansvarig | Styrning, process |
| **Cybersäkerhetsrådgivare** | Rådet till kunden och helhetsbilden | Kundens situation, behov och vilka alternativ som finns | Rekommenderar; kunden beslutar | Kundens ledning, alla interna roller | Rådgivning, kommunikation |

**Begreppsgräns:** teknisk evidens (SOC) ≠ beslutsunderlag (ISO/rådgivare). En SOC-analytiker kan se en inloggning som tekniskt korrekt medan en ISO bedömer att samma åtkomst bryter mot behörighetsprincipen.

## 2. Vem leder och vem stödjer i MediNova-situationer?

Situationerna bygger på det vi vet från Boiler Room 7/12 (se `living-document/boiler-room/2026-12-07-boiler-room.md`).

| Situation | Leder | Stödjer | Varför | Kopplade A/E/U |
|-----------|-------|---------|--------|----------------|
| Tjänsterna ligger nere i två dagar igen | ISO (konsekvens och prioritering) | SOC (orsak), GRC (SLA mot leverantör), rådgivare (kommunikation med ledning) | Avbrottet är främst en verksamhetsfråga; tekniken förklarar orsaken | E-003, U-001, U-002 |
| Ingen vet vem som hanterar säkerhetshändelser | GRC (process och ansvar) | ISO (policy), SOC (hur hanteringen ska fungera tekniskt) | Det saknas en process och en ägare, inte en teknisk lösning | U-011 |
| Oklart vilken åtkomst IT-leverantören har | GRC (avtal och SLA) | SOC (vad syns i loggar), ISO (risk) | Svaret finns i avtal först; tekniken verifierar | E-007, A-004, U-006 |
| Misstänkt obehörig läsning av journal | SOC (teknisk utredning) | ISO (konsekvens och anmälningsplikt), GRC (behörighetsprocess) | Kräver teknisk evidens från loggar innan beslut | A-002, U-014 |
| Ledningen frågar "är vi säkra?" | Cybersäkerhetsrådgivare | ISO och GRC levererar underlag | Rollen kommunicerar med ledningen och behöver underlag från andra | – |

## 3. Att välja ansvar för (exit ticket)

Varje student väljer en roll att fördjupa sig i. Fyll i:

| Student | Roll | Varför |
|---------|------|--------|
| **Martin Clarensius** | **SOC-analytiker** | Jag vill bygga en teknisk grund i larm, loggar och utredning. På sikt vill jag arbeta som informationssäkerhetsansvarig eller cybersäkerhetsrådgivare. |
| Oliver Lundstedt | | |
| Per Palmgren |**SOC-analytikier** | Jag är noggrann, stresstålig och gillar detektivarbetet i att spåra avvikelser och analysera säkerhetslarm för att skydda gruppens miljö mot hot." jag vill lära mig mer om rollen i stort. Utöver de verktyg vi redan arbetat med. 
 |
| Liibaan Abdulle | | |

## 4. Kontrollfrågor (studieguiden)

- Varför kan en SOC-analytiker och en ISO bedöma samma händelse olika?
- När behövs teknisk evidens, och när behövs styrning eller beslutsunderlag?
- Vilken roll kommunicerar med kund eller ledning, och vilket underlag behöver den?
