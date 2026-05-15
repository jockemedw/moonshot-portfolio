# Skills Inventory

> Skapad: 2026-05-15
> Scope: Claude Code skills för moonshot-portföljprocess (Fas 2a–5)
> Verifierade repos via GitHub API och WebSearch

---

## Befintliga skills att hämta direkt

| Skill-namn | Källa/URL | Vad den gör | Direkt användbar för fas | Status |
|-----------|-----------|------------|------------------------|--------|
| `sector-overview` | [anthropics/financial-services – equity-research](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/equity-research/skills/sector-overview) | Skapar sektorslandskapsrapporter: marknadsdynamik, konkurrenssituation, nyckelaktörer, tematiska trender. Steg-för-steg workflow från scope-definition till rapportassembling. | **Fas 2b** (tematisk discovery) | [VERIFIERAD] |
| `idea-generation` | [anthropics/financial-services – equity-research](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/equity-research/skills/idea-generation) | Systematisk aktiescreening och idégenerering. Kvantitativa screens (value/growth/quality/special situation), tematisk sweep, idépresentation per kandidat. | **Fas 3** (bolagsscreening) | [VERIFIERAD] |
| `thesis-tracker` | [anthropics/financial-services – equity-research](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/equity-research/skills/thesis-tracker) | Underhåller och uppdaterar investeringsteses per bolag. Trackar datapunkter, katalysatorer och tes-milstolpar. Flaggar om tesen fortfarande håller. | **Fas 4** (due diligence) + **Fas 5** (portföljmonitorering) | [VERIFIERAD] |
| `competitive-analysis` | [anthropics/financial-services – financial-analysis](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/financial-analysis/skills/competitive-analysis) | Ramverk för konkurrenslandskaps-decks: marknadspositionering, konkurrentdjupdykning, komparativ analys. Triggar på "competitive landscape", "peer comparison", "market map". | **Fas 2b** + **Fas 4** | [VERIFIERAD] |
| `deal-sourcing` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/deal-sourcing) | 3-stegs sourcing-pipeline: discovery av målbolag → CRM-check → outreach-utkast. Stöder sektor/geografi/deal-parametrar. Adapteras till börsscouting istf PE-targeting. | **Fas 3** (bolagsscreening) | [VERIFIERAD] |
| `deal-screening` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/deal-screening) | Snabb genomgång av inkommande deal flow mot investeringskriterier. Pass/fail-ramverk, ett-sida screening-memo. Triggar på "screen this", "should we look at this". | **Fas 3** (initial screening) | [VERIFIERAD] |
| `dd-checklist` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/dd-checklist) | Genererar och trackar DD-checklistor anpassade till bolagets sektor, deal-typ och komplexitet. Täcker alla workstreams med request lists, status-tracking och red flag-eskalering. | **Fas 4** (due diligence) | [VERIFIERAD] |
| `dd-meeting-prep` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/dd-meeting-prep) | Förbereder DD-möten med management, expert network-samtal, kundreferences och rådgivarsessioner. Genererar riktade frågelistor, benchmarks att referera, red flags att proba. | **Fas 4** (due diligence) | [VERIFIERAD] |
| `ic-memo` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/ic-memo) | Skriver strukturerade investment committee-memos. Syntetiserar DD-fynd, finansiell analys och deal-villkor till ett IC-färdigt dokument med formell rekommendation. | **Fas 5** (portföljkonstruktion / position thesis) | [VERIFIERAD] |
| `returns-analysis` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/returns-analysis) | Bygger IRR/MOIC-sensitivitetstabeller. Modellerar returns över entry multiple, leverage, exit multiple, tillväxt och hållperiod. Scenariostresstest. | **Fas 5** (position sizing och avkastningsmål) | [VERIFIERAD] |
| `portfolio-monitoring` | [anthropics/financial-services – private-equity](https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/private-equity/skills/portfolio-monitoring) | Trackar och analyserar portföljbolagets prestanda mot plan. Extraherar KPI:er, flaggar budgetavvikelser, producerar sammanfattande dashboards. | **Fas 5** (portföljmonitorering post-konstruktion) | [VERIFIERAD] |
| `sec-s1-analysis` | [OctagonAI/skills](https://github.com/OctagonAI/skills/tree/main/skills/sec-s1-analysis) | Analyserar S-1 prospekt för IPO-bolag via Octagon MCP. Extraherar affärsmodell, riskfaktorer, use of proceeds, kapitalisering, huvudägare och tillväxtmöjligheter. Använder extern MCP. | **Fas 4** (due diligence – börsnoterade) | [VERIFIERAD] |
| `sec-risk-factors` | [OctagonAI/skills](https://github.com/OctagonAI/skills/tree/main/skills/sec-risk-factors) | Extraherar och sammanfattar riskfaktorer från SEC-filings. Kategoriserar affärsrisker, identifierar nya/materiella risker, jämför riskprofiler mellan bolag eller tidsperioder. | **Fas 4** (due diligence – börsnoterade USA) | [VERIFIERAD] |
| `financial-analyst-master` | [OctagonAI/skills](https://github.com/OctagonAI/skills/tree/main/skills/financial-analyst-master) | Orkestrar alla Octagon finansanalys-skills. Full bolagsanalys, coverage-rapporter, DD, investeringsrekommendationer med kvantitativt stöd. Kräver Octagon MCP. | **Fas 4** (deep dive) | [VERIFIERAD] |
| `theme-detector` | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills/tree/main/skills/theme-detector) | Detekterar och analyserar trending marknadsteman. Identifierar bullish/bearish narrativ, sektorrotation, livscykelanalys för teman. Kräver marknadsdataverktyg. | **Fas 2b** (tematisk discovery) | [VERIFIERAD] |
| `macro-regime-detector` | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills/tree/main/skills/macro-regime-detector) | Detekterar strukturella makroregimskiften (1–2 år horisont) via cross-asset ratio-analys. Yield curve, krediter, storleksfaktor, equity-bond-relation, sektorrotation. | **Fas 2a** (kategorivärdering) | [VERIFIERAD] |
| `startup-competitors` | [ferdinandobons/startup-skill](https://github.com/ferdinandobons/startup-skill/tree/main/startup-competitors) | Deep competitive intelligence: produktjämförelser, prissättning, kunsentiment, GTM-strategi, tillväxtsignaler via webbdata. Producerar battle cards, feature matrix. | **Fas 4** (konkurrensanalys) | [VERIFIERAD] |
| `deep-research` | [199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill) | 8-fas research-pipeline med källkredibilitetsskorning, citation-tracking, evidence persistence och automatiserad validering. Enterprise-grade djupanalys. | **Fas 2b** + **Fas 4** | [VERIFIERAD] |

---

## Skills att anpassa

| Befintlig skill | Källa | Vad behöver ändras | Anpassad version för fas |
|----------------|-------|-------------------|------------------------|
| `idea-generation` | anthropics/financial-services – equity-research | Screens är byggda för börspublic equity. Behöver moonshot-filter: teknologisk mognadsgrad (TRL), runway/cash burn, patent-IP, pre-revenue markers, global geografisk scope (Norden + EU + UK + Kanada + Australien + USA). Kvantitativa finansiella metrics saknar relevans; ersätts med tematiska och fundamentala early-stage-indikatorer. | **Fas 3** → `moonshot-screener` |
| `deal-screening` | anthropics/financial-services – private-equity | Byggt för PE/CIM-material (deal flow från intermediaries). Vår process sourcear börsnoterade och semi-publika bolag. Behöver anpassas för: screener-output istf CIM, pass/fail mot moonshot-kriterier (10x-potential, tidshorsont, kontrariärt läge). | **Fas 3** → `moonshot-screening-memo` |
| `dd-checklist` | anthropics/financial-services – private-equity | PE-checklistor täcker SPA, data room, representations & warranties. Vårt scope är publika/semi-publika bolag – DD-fokus är teknologisk mognad (TRL), IP-stack, team-bakgrund, burn rate, konkurrentlandskap, regulatoriska triggers. Behöver anpassning av workstream-kategorier. | **Fas 4** → `moonshot-dd-checklist` |
| `ic-memo` | anthropics/financial-services – private-equity | Skriven för PE deal approval med EBITDA-fokus. Vår version behöver: pre-revenue framework, teknologisk differentiering, kontrariärt case (vad är marknaden fel på?), katalysatorlista, riskkategorier för early stage. | **Fas 5** → `moonshot-investment-memo` |
| `sector-overview` | anthropics/financial-services – equity-research | Solid men generisk. Behöver tillägg av strukturellt skifte-lens: vad är det teknologiskiftet som driver kategorin? Vilka är de 2–3 icke-uppenbara vinnarna? Moonshot-specifikt: hög osäkerhet, lång horisont, teknikrisk. | **Fas 2b** → `category-structural-shift` |
| `thesis-tracker` | anthropics/financial-services – equity-research | Bra grundstruktur. Behöver moonshot-specifika milestone-typer: klinisk fas, regulatorisk trigger, teknik-TRL-steg, burn rate-checkpoints, partnerskapsavtal, nyemission. | **Fas 4–5** → `moonshot-thesis-tracker` |

---

## Skills att bygga från scratch

| Skill-namn | Syfte | Prioritet | Relevant fas |
|-----------|-------|-----------|-------------|
| `moonshot-category-evaluator` | Utvärdera 8–12 kategorier mot portföljkriterier (10x-potential, 2–10 år horisont, tillräckligt stort marknadstak, kontrariärt tillfälle, global tillgänglighet). Producerar ett rang-ordnat category shortlist med explicit motivering. Ingen liknande skill existerar. | **KRITISK** | **Fas 2a** |
| `structural-shift-mapper` | Identifiera de 2–3 tektoniska skiften inom en vald kategori som skapar asymmetriska möjligheter. Input: kategori. Output: skiftbeskrivning, vinnare/förlorare-karta, icke-uppenbara exponeringar, geografisk variation (varför Norden/EU kan ha edge). | **KRITISK** | **Fas 2b** |
| `global-moonshot-screener` | Screena bolag per tema mot moonshot-kriterier globalt (USA + Norden + EU + UK + Kanada + Australien). Kriterier: pre-revenue eller tidig revenue, teknologisk differentiering, adresserbar marknad $1B+, stark IP-position, trovärdigt team. Output: longlist per tema med motivering. | **KRITISK** | **Fas 3** |
| `contrarian-challenger` | Utmana en investering med systematisk "bear case"-analys. Vad har marknaden prissatt in? Vad är de tre starkaste argumenten mot? Vilka antaganden är mest känsliga? Kräver explicit svar på bear-caset innan man kan gå vidare till portföljbeslut. | **HÖG** | **Fas 4** |
| `trl-assessment` | Strukturerat ramverk för att bedöma teknologisk mognadsgrad (TRL 1–9) för deep tech/biotech/klimatbolag. Input: bolag + teknikbeskrivning. Output: TRL-estimat, evidens, risker vid varje steg, typisk tidshorisont till kommersialisering. | **HÖG** | **Fas 4** |
| `team-ip-evaluator` | Systematisk bedömning av grundarteam (domänexpertis, track record, skin-in-the-game, board-kvalitet) och IP-stack (patent, pub record, exclusivity, defensibility). Output: team-score och IP-defensibility-rating. | **HÖG** | **Fas 4** |
| `runway-burn-analyzer` | Analysera cash runway, burn rate och finansieringsbehov för pre-revenue bolag. Estimerar antal kvartal till nästa kapitalbehov, utspädningsrisk, typiska finansieringsrundor för sektorn. Viktigt för timing av inträde och exit-planering. | **MEDIUM** | **Fas 4** |
| `portfolio-constructor` | Bygger portföljallokering för 10–20 moonshots baserat på: risknivå per bolag, sektorspridning, geografisk spridning, katalysator-timing, total position sizing. Applicerar Kelly-kriteriet eller modifierade varianter. Output: allokerings-tabell med motivering. | **HÖG** | **Fas 5** |
| `catalyst-calendar` | Spårar kommande katalysatorer per bolag: kliniska data-readouts, regulatoriska beslut (FDA/EMA), kvartalsrapporter, patent-beslut, partnerskapsbesked, tech-milstolpar. Liknande `catalyst-calendar` finns i equity-research men saknar pre-revenue/deep-tech-specifik logik. | **MEDIUM** | **Fas 4–5** |
| `geographic-opportunity-mapper` | Identifierar geografiska edge-möjligheter: varför är ett bolag i Sverige/Finland/Israel/Australien undervärderat vs. US-peers? Täcker börsspecifika dynamiker (AIM, TSXV, ASX, Nasdaq First North), valutarisk, regulatoriska fördelar, forskningsmiljö. | **MEDIUM** | **Fas 3** |

---

## Rekommenderad implementation-ordning

### INNAN fas 2a börjar (kritiska skills):
Dessa tre skills behövs för att genomföra själva kategorivärderingen och tematisk discovery. Utan dem kan inte processen starta strukturerat.

1. **`moonshot-category-evaluator`** — Fas 2a kan inte genomföras utan ett ramverk för att jämföra kategorier mot portföljkriterier. Bygg denna först.
2. **`structural-shift-mapper`** — Fas 2b kräver ett sätt att systematiskt identifiera tektoniska skiften per kategori. Anpassa `sector-overview` → hämta direkt från `anthropics/financial-services` som bas.
3. **Installera `sector-overview` + `competitive-analysis`** — Hämtas direkt från `anthropics/financial-services`. Ger omedelbar grundkapacitet för sektorsanalys i Fas 2b utan byggarbete.

### Inför fas 3 (bolagsscreening):
4. **`global-moonshot-screener`** — Nytt, kritiskt. Utan detta är screening ad hoc.
5. **Installera `deal-sourcing`** — Hämtas direkt, ger strukturerat sourcing-workflow. Minimal anpassning.
6. **Anpassa `deal-screening`** → `moonshot-screening-memo`

### Inför fas 4 (due diligence):
7. **`contrarian-challenger`** — Bygg innan first DD starts. Förhindrar confirmation bias.
8. **`trl-assessment`** — Kritiskt för deep tech, biotech, klimat.
9. **`team-ip-evaluator`** — Bygg parallellt med TRL.
10. **Anpassa `dd-checklist`** → `moonshot-dd-checklist`
11. **Installera `dd-meeting-prep` + `deep-research`** — Hämtas direkt.
12. **`runway-burn-analyzer`** — Kan vänta till första faktiska DD.

### Inför fas 5 (portföljkonstruktion):
13. **`portfolio-constructor`** — Nytt. Behövs när man har 10–20 screened kandidater.
14. **Anpassa `ic-memo`** → `moonshot-investment-memo`
15. **`catalyst-calendar`** — Kan vänta; installera `thesis-tracker` direkt istället.
16. **`geographic-opportunity-mapper`** — Lägre prioritet; kan byggas iterativt.

---

## Skills-format

Baserat på genomgång av `anthropics/financial-services`, `OctagonAI/skills`, `tradermonty/claude-trading-skills` och `ferdinandobons/startup-skill` används följande standard:

### Mappstruktur
```
skill-name/
├── SKILL.md          # Obligatorisk — huvud-skillfil med YAML frontmatter
├── references/       # Valfri — referensdokument, exempeloutputs, checklistor
├── scripts/          # Valfri — körbara Python/JS-skript om automation behövs
└── assets/           # Valfri — bilder, templates
```

### SKILL.md-format
```yaml
---
name: skill-name
description: En-menings beskrivning optimerad för skill discovery (~150 tecken). Inkludera trigger-fraser som "Use when..." och "Triggers on...". Avgörande: Claude använder denna för att avgöra när skillsen är relevant.
---

# Skill Title

## Workflow

### Step 1: [Steg-titel]
[Instruktion]

### Step 2: ...

## Output
[Vad produceras]

## Important Notes
[Undantag, guardrails, best practices]
```

### Nyckelprinciper från befintliga skills:
- **Description är kritisk** — Första raden (YAML-frontmatter) är det enda Claude läser vid skill-discovery. Maximal information per tecken. Inkludera trigger-phrases.
- **Workflows är steg-för-steg** — Varje skill har ett numrerat workflow, inte fria instruktioner.
- **Output-specifikation** — Varje skill specificerar exakt vad som produceras (markdown-tabell, memo, Excel, etc.).
- **Guardrails explicit** — Alla skills avslutar med "Important Notes" som täcker edge cases och vad som kräver mänsklig review.
- **Triggerfraser** — Lista explicit vilka fraser som ska aktivera skillsen: `"Triggers on 'screen this deal', 'review this CIM'..."`.

---

## Källhänvisningar

Repos verifierade via GitHub API:
- [anthropics/financial-services](https://github.com/anthropics/financial-services) — Officiellt Anthropic-repo, 40+ skills i 7 vertikaler [VERIFIERAD]
- [OctagonAI/skills](https://github.com/OctagonAI/skills) — 60+ SEC/financial analytics skills med Octagon MCP [VERIFIERAD]
- [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) — 50+ trading/macro skills, aktiv community [VERIFIERAD]
- [ferdinandobons/startup-skill](https://github.com/ferdinandobons/startup-skill) — Startup-focused competitive intelligence och pitch [VERIFIERAD]
- [199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill) — Enterprise deep research med citation tracking [VERIFIERAD]
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — Kurerad lista med community skills [VERIFIERAD]
