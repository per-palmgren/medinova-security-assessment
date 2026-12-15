# STRIDE – avgränsning och förtroendegränser (vecka 2)

> **Status:** Utkast skrivet av Per tillsammans med Claude (AI), 2026-12-15. Inte granskat av gruppen.
> Avgränsningen är ett **förslag** inför STRIDE-genomgången 16/12 och bygger på nulägesdiagrammet. Gruppen beslutar.

Diagram: [nuläget](../../diagrams/data-flows/vecka-2/vecka-2-medinova-nulaget.png) · [önskat läge](../../diagrams/data-flows/vecka-2/vecka-2-medinova-onskat-lage.png)
Hothypoteser: [vecka-2-stride-hypoteser.md](vecka-2-stride-hypoteser.md)
Logg: [AEU-loggen](../../living-document/AEU-Logg/assumptions-evidence-unknowns.md)

---

## 1. Slutsats: STRIDE avgränsas till patientens väg till sina provsvar

**Förslag:** Den första STRIDE-genomgången täcker bara flödet där en patient loggar in via internet och läser sina provsvar i journalen, alltså **DF-01 till DF-07**. Det går genom tre zoner: Publik zon, Identitetszon och Journalzon.

| I avgränsningen | Element |
|---|---|
| Extern entitet | Patient |
| Processer | Patientportal, Identitetstjänst, Journalsystem |
| Datalager | Konton, Journaldatabas |
| Dataflöden | DF-01 inloggning, DF-02, DF-03, token tillbaka, DF-04 begäran, DF-05 med token, DF-06, provsvar tillbaka, DF-07 visning |
| Förtroendegränser | G1–G4 (se avsnitt 3) |

### Varför just detta område

1. **Det är den enda vägen från internet till patientdata.** Patientportalen nås utifrån (E-014), och hälsodata är MediNovas mest skyddsvärda tillgång.
2. **Den största luckan i modellen ligger här.** Nulägesdiagrammet säger rakt ut: *"VI VET INTE var det kontrolleras vem som får se vilken patients journal"* (U-035).
3. **Flera öppna frågor hör hemma här:** U-009 (patientinloggning, redan märkt "ska analyseras med STRIDE 16/12"), U-035 (behörighetskontroll), U-036 (överbelastning) och U-018 (var hälsodatan lagras).
4. **Tre av sex befintliga hothypoteser gäller redan flödet:** Spoofing DF-01, Information Disclosure DF-05 och Denial of Service DF-01.
5. **Området är litet nog att gå igenom ordentligt.** Det rymmer tre processer och två datalager, i stället för hela diagrammet på en gång.

### Utanför den här omgången (och varför)

| Område | Flöden | Motivering | Föreslås |
|---|---|---|---|
| Administratörsåtkomst (IT-leverantör, internt IT-team) | DF-15a–d, DF-18 | Viktigt, men nästan allt är okänt (U-006, U-008) och streckat. Kräver svar från Boiler Room först | **Nästa STRIDE-omgång** |
| Personalens väg till journalen | DF-11a–b | Samma behörighetsfråga som patientflödet, men inloggningen är okänd | Omgång 2, tillsammans med admin |
| Labb och utrustning | DF-13, DF-17 | Mottagaren av DF-17 är okänd (U-020) | Senare |
| Externa parter | DF-10, DF-14, DF-12 | Inga kända protokoll eller avtal (U-005, U-016, U-021) | Senare |

**Följd för hothypoteserna:** Raderna Tampering (DF-13), Repudiation (DF-11) och Elevation of Privilege (DF-15) ligger utanför avgränsningen. De behålls som hypoteser men parkeras. För den här omgången behöver T, R och E skrivas om för DF-01–DF-07 (se avsnitt 5).

---

## 2. Två kritiska tjänster och två flöden

**Journalsystemet** är navet för patientdata. **Identitetstjänsten** avgör vem som får komma åt allt annat. Båda ligger i avgränsningen.

### Flöde A: Patientinloggning (Identitetstjänst)

`Patient → DF-01 → Patientportal → DF-02 → Identitetstjänst → DF-03 → Konton → svar → token → Patientportal`

- **G1:** Patient → Patientportal (internet → Publik zon)
- **G2:** Patientportal → Identitetstjänst (Publik zon → Identitetszon)

### Flöde B: Patienten läser sina provsvar (Journalsystem)

`Patient → DF-04 → Patientportal → DF-05 med token → Journalsystem → DF-06 → Journaldatabas → svar → provsvar tillbaka → Patientportal → DF-07 → Patient`

- **G1:** Patient → Patientportal (internet → Publik zon)
- **G3:** Patientportal → Journalsystem (Publik zon → Journalzon)
- **G4:** Journalsystem → Journaldatabas (process → datalager). Båda ligger i samma zon, så gränsen är inte ritad.
- På vägen tillbaka korsar provsvaren G3 och G1 igen, och känsliga hälsodata lämnar MediNova mot internet.

---

## 3. Var förtroendet ändras

| ID | Gräns | Flöden som korsar | Vad ändras | Status i diagrammet |
|---|---|---|---|---|
| G1 | Internet → Publik zon | DF-01, DF-04, DF-07 | Från okänd användare till "någon som påstår sig vara patient" | Antagen gräns (röd streckad) |
| G2 | Publik zon → Identitetszon | DF-02, token | Portalen ber om identitet och får tillbaka ett token | Antagen gräns |
| G3 | Publik zon → Journalzon | DF-05, provsvar tillbaka | Portalen går **direkt** till journalen med token, utan att passera Identitetszonen | Antagen gräns. Behörighetskontroll okänd |
| G4 | Journalsystem → Journaldatabas | DF-06, svar | Applikation → lagrad patientdata | **Inte ritad.** Samma zon |

Alla zoner i nulägesdiagrammet är **antagna** förtroendegränser. Det är okänt om nätet faktiskt är uppdelat så.

---

## 4. Luckor i modellen

Gårdagens tre luckor, stämda av mot det nya nulägesdiagrammet:

| # | Lucka (14/12) | Läge i nya diagrammet | Kvar att ta reda på |
|---|---|---|---|
| 1 | Den interna zonen var en enda antagen, platt zon | **Delvis åtgärdad.** Nu finns separata zoner: identitet, journal, labb, utrustning och administration | Om zonerna finns i verkligheten. Ingen gräns mellan Journalsystem och Journaldatabas (G4) |
| 2 | Ingen behörighetskedja: hur vet Journalsystemet vilken patient som får se vilken journal? | **Synliggjord men obesvarad.** DF-05 bär nu ett token, och diagrammet frågar uttryckligen "Var kontrolleras behörighet?" | U-035, U-009. Önskat läge (förbättring 1) föreslår kontroll av token och behörighet i Journalsystemet vid varje begäran |
| 3 | Externa och privilegierade flöden in mot journalen var bara antaganden | **Tydligare men fortfarande streckade.** DF-15 är uppdelat i 15a–d via Adminåtkomst, med inloggning okänd. DF-12 till M365 går nu via Identitetstjänsten | U-006, U-008, U-004. Ligger utanför den här STRIDE-omgången |

Nya luckor som rör avgränsningen:

- **Ingen loggning i nuläget.** Det finns ingen central logg för vem som läste vad (U-014). Det försvagar Repudiation för hela flödet. Önskat läge, förbättring 5, lägger till en.
- **Okänd tokenhantering.** Det framgår inte hur token valideras, hur länge det gäller eller om portalen kan ändra det på vägen.
- **Okänd lagringsplats.** Det är oklart om inloggningstjänsten och journaldatabasen ligger lokalt eller i molnet (U-018), och det påverkar om G2 och G4 egentligen är externa gränser.

---

## 5. STRIDE-frågor att ta med 16/12 (inom avgränsningen)

| STRIDE | Element | Fråga att utreda | AEU |
|---|---|---|---|
| Spoofing | DF-01, Patientportal | Kan någon logga in som en annan patient, till exempel med ett stulet lösenord? | U-009 |
| Tampering | DF-05 (token) | Kan token eller patient-ID ändras mellan portalen och journalen? | U-035 |
| Repudiation | DF-04–DF-07 | Går det att se i efterhand vilken patient som hämtade vilka provsvar? | U-014 |
| Information Disclosure | DF-05, DF-06 | Kan en inloggad patient se någon annans provsvar? Är provsvaren skyddade på vägen till internet? | U-035 |
| Denial of Service | Patientportal, DF-01 | Kan portalen överbelastas så att patienter inte når provsvar eller bokning? | U-036, U-001 |
| Elevation of Privilege | Journalsystem | Kan en patient nå funktioner som är avsedda för personal genom portalen? | U-035, A-002 |

---

## 6. Att besluta i gruppen

- [ ] Godkänner vi avgränsningen DF-01–DF-07 för den första STRIDE-omgången?
- [ ] Ska administratörsåtkomsten (DF-15, DF-18) vara omgång 2?
- [ ] Vem flyttar de parkerade hypoteserna (T DF-13, R DF-11, E DF-15) och skriver nya rader för DF-01–DF-07?
- [ ] Ska G4 (Journalsystem → Journaldatabas) ritas in som egen gräns i nulägesdiagrammet?
