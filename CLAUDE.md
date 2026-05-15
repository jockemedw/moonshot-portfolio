# Moonshot Portfolio — Claude Code Guide

## Projektöversikt

Pre-revenue moonshot-portfölj, 10–20 bolag globalt, 10x+ asymmetrisk potential. Fas 1 (meta-research) klar. Skills och MCPs installerade.

## Nästa steg — rekommenderad ordning

1. **Kör `moonshot-category-evaluator`** → spara output till `research/fas2a/category-evaluation.md`
   - Använd `/moonshot-category-evaluator` i Claude Code
   - Producerar category shortlist (3–5 kategorier) som låser upp allt nedan

2. **Bygg `structural-shift-mapper`** — anpassas mot kategorierna från steg 1

3. **Kör Fas 2b** → `research/fas2b/themes.md`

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
| `structural-shift-mapper` | 2b | Ej byggd |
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
