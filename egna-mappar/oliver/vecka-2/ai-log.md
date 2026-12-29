# AI-use log – Kurs 3 (ITSX26), Oliver, vecka 2

Personlig AI-logg för 14–20 december 2026. Fälten och reglerna är desamma som i [vecka 1](../vecka-1/ai-log.md).

---

## Loggposter

### 2026-12-16 · #10 · Genomgång av aktiviteten i gruppens repo

| Fält | Innehåll |
|---|---|
| **Tool and purpose** | Claude (Claude Code med GitHub-åtkomst). Syfte: få en överblick över gruppens senaste ändringar inför det fortsatta arbetet med hotmodellen. |
| **Input scope** | Commits, pull requests och issues i gruppens repo från den 11 december och framåt. Endast fiktiva MediNova-fakta. |
| **Relevant output** | Sammanfattning av nya dataflödesdiagram, STRIDE-utkastet, T-01 och nya unknowns. Förklaring av issue #40 om arbetsavtal och roller. |
| **Verification** | Sammanfattningen bygger på repots historik. |
| **Decision** | Accept som överblick. Issue #40 hanterades av Oliver samma dag. |
| **Owner/date** | Oliver, 2026-12-16 |

### 2026-12-17 · #11 · Threat record T-04: leverantörens administratörskonto

| Fält | Innehåll |
|---|---|
| **Tool and purpose** | Claude (Claude Code med GitHub-åtkomst). Syfte: hitta ett hot som inte överlappade gruppens andra threat records och ta fram ett utkast. |
| **Input scope** | T-01 till T-03, STRIDE-hypoteserna och A/E/U-loggen i gruppens repo. Endast fiktiva MediNova-fakta. |
| **Relevant output** | Förslag på Elevation of Privilege, där en angripare tar över IT-leverantörens administratörskonto. Utkast till T-04 på engelska, skrivet av Claude, och en genomgång på svenska fält för fält. |
| **Verification** | Utkastet bygger på E-027, A-004 och öppna unknowns. Oliver bad att få läsa utkastet innan det lades upp. Granskat och mergat av en annan gruppmedlem (PR 59). |
| **Decision** | Accept. Oliver valde att använda förslaget och lade fram det för gruppens granskning. |
| **Owner/date** | Oliver, 2026-12-17 |

### 2026-12-17 · #12 · Förslag på åtgärder och prioritering av hoten

| Fält | Innehåll |
|---|---|
| **Tool and purpose** | Claude. Syfte: få förslag på åtgärder för T-01 till T-04 och på vilken risk som bör prioriteras. |
| **Input scope** | Gruppens fyra threat records. Endast fiktiva MediNova-fakta. |
| **Relevant output** | Åtgärdsförslag per hot, till exempel MFA, ägarkontroll på serversidan, loggning och minsta behörighet. Förslag att prioritera T-04 och reducera risken, med T-02 som alternativ. |
| **Verification** | Förslaget om T-04 vilar på antaganden som inte är bekräftade (A-004, U-008). |
| **Decision** | Förslag till gruppens diskussion. Prioriteringen beslutas av gruppen, inte av AI. |
| **Owner/date** | Oliver, 2026-12-17 |
