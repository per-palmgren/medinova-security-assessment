# MediNova Security Assessment

Gruppens gemensamma repo för ITSX26 Kurs 3 – Grundläggande IT-säkerhet och Threat Modelling (7 dec 2026 – 5 feb 2027).

## Grupp
| Namn | Roll som undersöks | Ansvar vecka 1 |
|------|--------------------|----------------|
| Martin Clarensius | SOC-analytiker | [ansvar] |
| Oliver Lundstedt | Security Officer | [ansvar] |
| Per Palmgren | SOC-analytiker | [ansvar] |
| Liibaan Abdulle | Cybersäkerhetsrådgivare | [ansvar] |

Roller att välja mellan: SOC-analytiker, informationssäkerhetsansvarig, GRC-/processpecialist, cybersäkerhetsrådgivare. Se `living-document/vecka-1/rollmatris.md`.

## Var finns vad (vecka 1)
| Artefakt | Fil | Extra |
|----------|-----|-------|
| Living Document | `living-document/medinova-security-assessment.docx` |  |
| A/E/U-logg (kursens mall) | `living-document/AEU-Logg/assumptions-evidence-unknowns.md` |  |
| Boiler Room 7/12 | `living-document/boiler-room/2026-12-07-boiler-room.md` |
| Mötessammanfattning 9/12 | `living-document/kallor/2026-12-09-motessammanfattning-medinova.pdf` |  |
| Rollmatris | `living-document/vecka-1/rollmatris.md` |  |
| Asset inventory | `living-document/vecka-1/asset-inventory.md` |  |
| Task board | `team/task-board-export/vecka-1-task-board.md` |  |
| Working agreement | `team/working-agreement.md` |  |
| AI-use log | `egna-mappar/<namn>/` | en individuell logg per person i gruppen |

## Struktur
| Mapp | Innehåll | Byggs främst |
|------|----------|--------------|
| `living-document/` | Living Document och A/E/U-loggen | Hela kursen |
| `diagrams/system-context/` | Systemkontextdiagram (PNG + redigerbar källa) | Preparation I |
| `diagrams/data-flows/` | Dataflödesdiagram, numrerade flöden | Preparation I |
| `threat-model/threat-records/` | Threat records | Preparation II |
| `threat-model/stride-review/` | STRIDE-genomgång och peer review | Preparation II |
| `risk/` | Risk Register v1/v2 och motivering av poäng | Preparation II → |
| `compliance/applicability-matrix/` | GDPR, NIS2, DORA, PCI DSS, CER, CRA, ISO 27001 | Prep II / Async / Post-incident |
| `team/` | Working agreement och export av task board | Preparation I |
| `ai/` | Ligger under egna-mappar/studentnamn/vecka-* | Hela kursen |

## Arbetsregler
- Ett Living Document – inga konkurrerande versioner.
- Spara alltid redigerbar källa till diagram, inte bara PNG.
- Antaganden markeras som antaganden (A-xxx), luckor som unknowns (U-xxx), evidens med källa (E-xxx).
- Radera inte gamla A/E/U-poster – ändra status och motivera.
- All AI-användning loggas i den egna AI-loggen under `egna-mappar/<namn>/`.

## Underlag från kurs 2
Länk till tidigare teamrepo: https://github.com/Martin-Clarensius/kurs2-ankorna
