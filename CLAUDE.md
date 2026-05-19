# Moonshot Portfolio — Claude Code Guide

## Projektöversikt

Pre-revenue moonshot-portfölj, 10–20 bolag globalt, 10x+ asymmetrisk potential. Fas 1 (meta-research) klar. Skills och MCPs installerade.

## Nästa steg — rekommenderad ordning

1. ~~**Kör `moonshot-category-evaluator`**~~ → ✓ Klart 2026-05-18 (`research/fas2a/category-evaluation.md`)
   - Shortlist: Klinisk-fas biotek, Rymd/SpaceTech, Klimattech (kräver dekomposition), Nya halvledare, Deep tech materials

2. ~~**Bygg `structural-shift-mapper`**~~ → ✓ Klart 2026-05-19 (`docs/superpowers/skills/structural-shift-mapper/SKILL.md`)

3. **Kör Fas 2b** → `research/fas2b/themes.md`
   - Använd `structural-shift-mapper` mot de 5 shortlistade kategorierna
   - Producerar 5–10 investerbara teman med tes, vinnare/förlorare-karta, prematuritets-check
   - Klimattech dekomponeras i Steg 0 innan mapping

4. **Bygg `global-moonshot-screener`**, sedan kör Fas 3 (bolagsscreening)

## Installerade MCPs

| MCP | Status | Syfte |
|-----|--------|-------|
| `alphavantage` | ✓ Connected | Kurser, fundamentals, nyheter (USA) |
| `sec-edgar` | ✓ Connected | SEC-filings för US-noterade bolag |
| `avanza-mcp` | ✓ Connected | Svenska kurser, nordiska small caps |
| EODHD | Ej installerad | Nordisk full täckning — installera inför Fas 3 |

## Installerade skills

| Skill | Fas | Status |
|-------|-----|--------|
| `moonshot-category-evaluator` | 2a | ✓ Installerad (`moonshot@local`) |
| `structural-shift-mapper` | 2b | ✓ Installerad (`docs/superpowers/skills/`) |
| `global-moonshot-screener` | 3 | Ej byggd |
| `contrarian-challenger` | 4 | Ej byggd |
| `trl-assessment` | 4 | Ej byggd |
| `team-ip-evaluator` | 4 | Ej byggd |
| `portfolio-constructor` | 5 | Ej byggd |

## Viktiga filer

- `research/fas1/SETUP-RECOMMENDATION.md` — MCPs, skills, research-sidor, metodologiska beslut
- `docs/superpowers/plans/2026-05-14-moonshot-portfolio-research.md` — fullständig fasplan
- `docs/superpowers/specs/2026-05-14-moonshot-portfolio-design.md` — processdesign
- `Handover.md` — projektbakgrund och constraints
