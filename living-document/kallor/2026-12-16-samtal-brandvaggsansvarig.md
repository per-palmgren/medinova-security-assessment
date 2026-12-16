# Samtal med brandväggsansvarig (Robert), 2026-12-16

> **Källa:** Gruppens anteckningar från samtal med Robert, som hanterar brandväggar hos MediNova.
> **Tillförlitlighet:** Förstahand om nät, brandväggar och identitet (hans område). Andrahand eller gissning om journalsystem och lagring av patientdata, vilket han själv sa.
> **Används som källa för:** E-021–E-028, A-011–A-012, U-037–U-041 i AEU-loggen.

## Nät och patientinloggning

- Patientportalen står i en demilitariserad zon (DMZ). All trafik utifrån kommer in via publika internet.
- Patienttrafiken passerar en webbapplikationsbrandvägg (WAF), som leder vidare till Entra ID.
- Patienter autentiseras bara mot Entra ID. De finns inte i den lokala Active Directory. Det är avsiktligt, eftersom externa personer inte ska logga in på de interna nätverken.
- Personalen finns i lokal Active Directory, som synkas mot Entra ID "vid behov".
- Entra ID finns bara i molnet. Det finns ingen lokal instans.
- Miljön är hybrid, med både lokala delar och molndelar. De kör mycket Microsoft, utom labbutrustningen.
- Han tror att patientdata och lagring inte körs på Microsoft, men sa själv att det inte är hans område.
- När patienten har autentiserats får hen tillgång till sina egna patientdata, som skickas till patienten.

## Identitetsmiljöns historik och förvaltning

- De började med en vanlig lokal Windows-domän (Active Directory). Entra ID har kommit till efter hand, i takt med molnapplikationerna.
- De tittade på ADFS (federerad autentisering) men gick aldrig vidare. Bolaget är litet, ungefär 60 personer, och får inga företagsavtal på sådant.
- Det finns ingen enhetlig modell för förvaltning och drift av Active Directory och Entra ID. De har fått följa Microsofts produktlivscykel.
- Installationen är "kluven", med två olika generationer av produkter.
- Tidigare synkade de inloggningsuppgifter mellan Active Directory och Entra ID med egna, krångliga skript.

## Administratörs- och leverantörskonton

- Hanteringsnätverket (Management Network) och administrationssystemen (Admin Systems) har särskilda skyddade konton. Det är bara ett eller två, och de är till leverantörerna.
- Han har funderat på om leverantörskontona borde ligga i Active Directory för att kunna styra behörigheter där, men har inte hunnit kontrollera det. Han har nyligen arbetat med en säkerhetsgranskning.

## Auktorisering: var kontrolleras att patienten bara ser sin egen journal?

- Han sa att det "måste finnas" en applikation som hanterar det, och att de tror sig ha ett system som kallas EHR (elektroniskt journalsystem). Det skulle innehålla logiken som matchar rätt uppgifter mot rätt identitet.
- Han vet inte vem som sköter applikationen och gissar att det är någon på hälsodata.
- Han sa själv "jag tror". Det är alltså ett antagande med låg säkerhet, inte ett bekräftat faktum.
