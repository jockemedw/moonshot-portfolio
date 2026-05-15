# Setup-rekommendation — Moonshot Research Stack

*Fas 1 slutförd: 2026-05-15. Dessa åtgärder krävs innan Fas 2a kan starta.*

---

## Del 1: MCPs att installera (prioritetsordning)

### Obligatoriska (installera nu)

#### 1. Alpha Vantage MCP (officiell, remote)
- **Varför:** Gratis ingångspunkt med bred täckning — real-time kurser, fundamentals, nyheter, 50+ tekniska indikatorer. Enklast att starta med och testar MCP-infrastrukturen utan kostnad.
- **Hur installera i Claude Code:**
  ```bash
  claude mcp add -t http alphavantage "https://mcp.alphavantage.co/mcp?apikey=YOUR_API_KEY"
  ```
  Skaffa gratis API-nyckel på: https://www.alphavantage.co/support/#api-key
- **Hur installera i Claude.ai:** Settings > Connectors > Add custom connector > klistra in URL: `https://mcp.alphavantage.co/mcp?apikey=YOUR_API_KEY`
- **Kostnad:** Gratis (25 premium-anrop/dag, 500 standard-anrop/dag)

#### 2. SEC EDGAR MCP (gratis, ingen nyckel)
- **Varför:** Kritisk för alla US-noterade moonshots. Ger direkt access till 10-K/10-Q/8-K/S-1 för pre-revenue bolag. Gratis och ingen API-nyckel krävs. Täcker pre-IPO filings centralt för vår process.
- **Hur installera i Claude Code:**
  ```bash
  pip install sec-edgar-mcp
  claude mcp add sec-edgar -- python -m sec_edgar_mcp
  ```
  OBS: `pip install` ensamt registrerar INTE servern — `claude mcp add`-steget är obligatoriskt.
- **Hur installera i Claude.ai:** Ej direkt via officiell marketplace. Använd edgar.tools custom connector om nödvändigt.
- **Kostnad:** Gratis (MIT-licens, öppen källkod)

#### 3. EODHD MCP (remote hosted, betald)
- **Varför:** Bäst nordisk täckning av alla MCP-alternativ. Nasdaq Stockholm bekräftat via CBOE Europe-avtal. 120 000+ aktier globalt, 77 verktyg inkl. fundamentals och insidertransaktioner. Primär källa för nordiska moonshots.
- **Hur installera i Claude Code:**
  ```bash
  claude mcp add -t http eodhd "https://mcpv2.eodhd.dev/v1/mcp?apikey=YOUR_API_KEY"
  ```
  Skaffa API-nyckel på: https://eodhd.com/
- **Hur installera i Claude.ai:** Settings > Connectors > Add custom connector > klistra in: `https://mcpv2.eodhd.dev/v1/mcp?apikey=YOUR_API_KEY`
- **Kostnad:** $19.99/mån (EOD historisk data) | $59.99/mån (fundamentals) | $99.99/mån (all-in-one)
- **Rekommenderat default:** $59.99/mån (All-in-One) — ger fundamentals + First Nordic-täckning.
  Kan nedgraderas till $19.99/mån om budget är tight och nordisk täckning hanteras via Avanza MCP.

#### 4. Avanza MCP (inofficiell, Sverige — gratis)
- **Varför:** Unik nordisk täckning, sannolikt First North (ej explicit bekräftat). Komplement till EODHD för real-time svenska kurser och small-cap data.
- **Hur installera i Claude Code:**
  ```bash
  claude mcp add -s user avanza-mcp -- npx -y avanza-mcp
  # Obs: om ovanstående misslyckas, se manuell config-installation nedan
  ```
  Manuell fallback — lägg till i `~/.claude/claude_desktop_config.json`:
  ```json
  {"mcpServers": {"avanza": {"command": "uvx", "args": ["--prerelease=allow", "avanza-mcp"]}}}
  ```
- **Hur installera i Claude.ai:** Ej via officiell marketplace. Lokal MCP via Claude Desktop config.
- **Kostnad:** Gratis
- **VARNING:** Inofficiellt API — kan tas ned utan förvarning. Säkerhetskopiera alltid med EODHD.

---

### Rekommenderade (installera om budget tillåter)

#### 5. Financial Modeling Prep (FMP) MCP
- **Varför:** 250+ verktyg, SEC-filings, resultatsamtal. Bra komplement till Alpha Vantage för djupare US-analys och earnings transcripts.
- **Hur installera i Claude Code:**
  ```bash
  claude mcp add -e FMP_API_KEY=YOUR_KEY -s user financial-modeling-prep -- npx -y @houtini/fmp-mcp
  ```
  Skaffa API-nyckel på: https://site.financialmodelingprep.com/
- **Hur installera i Claude.ai:** Lokal npm-server, ej hosted remote URL. Kräver Claude Desktop.
- **Kostnad:** Gratis (250 anrop/dag, USA only) | Starter ~$15/mån | Premium för UK/Kanada
- **Prioritet:** Installera inför fas 3 (bolagsscreening)

#### 6. Yahoo Finance MCP (gratis, backup)
- **Varför:** Gratis backup för börsdata. Bred täckning utan nyckel. Bra för snabb faktakoll och komplement vid EODHD-begränsningar.
- **Hur installera i Claude Code:**
  ```bash
  claude mcp add -s user yahoo-finance -- npx -y mcp-yahoo-finance
  # Obs: om ovanstående misslyckas, se manuell config-installation nedan
  ```
  Manuell fallback — lägg till i `~/.claude/claude_desktop_config.json`:
  ```json
  {"mcpServers": {"yahoo-finance": {"command": "uvx", "args": ["mcp-yahoo-finance"]}}}
  ```
- **Hur installera i Claude.ai:** Ej via officiell marketplace.
- **Kostnad:** Gratis

---

### Skippa (motivering)

| MCP/API | Motivering |
|---------|------------|
| **Polygon.io** | Fokus på US-marknaden — ingen nordisk täckning. Alpha Vantage täcker samma use case gratis. |
| **Crunchbase MCP** | $49–99/mån och bristfällig nordisk täckning. Manuell webbaccess på crunchbase.com räcker för fas 2–3. |
| **PitchBook Premium** | ~$20 000+/år. Enterprise-licens. Onåbar kostnad. |
| **LSEG (Refinitiv)** | ~$20 000+/år. Institutionell prissättning. |
| **Anthropic Financial Services Connectors** (S&P, FactSet, Moody's) | Enterprise-program, ej tillgängligt för privatpersoner. |
| **Dealroom API** | Inget MCP-paket — manuell integration krävs. Använd webbgränssnittet gratis istället. |
| **Financial Datasets MCP** | Oklar nordisk täckning, oklar kostnad. Prioritera EODHD + SEC EDGAR istället. |

---

## Del 2: Skills att hämta och installera

### Hämta direkt från befintliga repos

Alla nedanstående repos är verifierade (2026-05-15).

#### 1. `macro-regime-detector` — KRITISK för fas 2a
```bash
git clone https://github.com/tradermonty/claude-trading-skills.git
cp -r claude-trading-skills/skills/macro-regime-detector ./docs/superpowers/
```
Relevant för fas: **2a** (makrokontext för kategorivärdering)

#### 2. `sector-overview` — Hämta för fas 2b
```bash
git clone https://github.com/anthropics/financial-services.git
cp -r financial-services/plugins/vertical-plugins/equity-research/skills/sector-overview ./docs/superpowers/
```
Relevant för fas: **2b** (sektorsanalys)

#### 3. `competitive-analysis` — Hämta för fas 2b + 4
```bash
cp -r financial-services/plugins/vertical-plugins/financial-analysis/skills/competitive-analysis ./docs/superpowers/
```
Relevant för fas: **2b** + **4**

#### 4. `idea-generation` — Hämta för fas 3 (bas för anpassning)
```bash
cp -r financial-services/plugins/vertical-plugins/equity-research/skills/idea-generation ./docs/superpowers/
```
Relevant för fas: **3** (grund för `moonshot-screener`)

#### 5. `deal-sourcing` — Hämta för fas 3
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/deal-sourcing ./docs/superpowers/
```
Relevant för fas: **3**

#### 6. `deal-screening` — Hämta för fas 3 (bas för anpassning)
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/deal-screening ./docs/superpowers/
```
Relevant för fas: **3** (grund för `moonshot-screening-memo`)

#### 7. `dd-checklist` — Hämta för fas 4 (bas för anpassning)
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/dd-checklist ./docs/superpowers/
```
Relevant för fas: **4**

#### 8. `dd-meeting-prep` — Hämta för fas 4
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/dd-meeting-prep ./docs/superpowers/
```
Relevant för fas: **4**

#### 9. `ic-memo` — Hämta för fas 5 (bas för anpassning)
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/ic-memo ./docs/superpowers/
```
Relevant för fas: **5**

#### 10. `thesis-tracker` — Hämta för fas 4–5
```bash
cp -r financial-services/plugins/vertical-plugins/equity-research/skills/thesis-tracker ./docs/superpowers/
```
Relevant för fas: **4–5**

#### 11. `returns-analysis` — Hämta för fas 5
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/returns-analysis ./docs/superpowers/
```
Relevant för fas: **5**

#### 12. `portfolio-monitoring` — Hämta för fas 5
```bash
cp -r financial-services/plugins/vertical-plugins/private-equity/skills/portfolio-monitoring ./docs/superpowers/
```
Relevant för fas: **5**

#### 13. `deep-research` — Hämta för fas 2b + 4
```bash
git clone https://github.com/199-biotechnologies/claude-deep-research-skill.git
cp -r claude-deep-research-skill/. ./docs/superpowers/deep-research/
```
Relevant för fas: **2b** + **4** (enterprise-grade djupanalys med citation-tracking)

#### 14. `theme-detector` — Hämta för fas 2b
```bash
cp -r claude-trading-skills/skills/theme-detector ./docs/superpowers/
```
Relevant för fas: **2b** (tematisk discovery)

#### 15. `startup-competitors` — Hämta för fas 4
```bash
git clone https://github.com/ferdinandobons/startup-skill.git
cp -r startup-skill/startup-competitors ./docs/superpowers/
```
Relevant för fas: **4** (konkurrensanalys)

#### 16. `sec-s1-analysis` + `sec-risk-factors` — Hämta för fas 4
```bash
git clone https://github.com/OctagonAI/skills.git
cp -r skills/skills/sec-s1-analysis ./docs/superpowers/
cp -r skills/skills/sec-risk-factors ./docs/superpowers/
```
OBS: Kräver Octagon MCP (separat tjänst — utvärdera kostnad innan aktivering).
Relevant för fas: **4** (US-noterade bolag)

---

### Skills att bygga (prioritetsordning)

#### 1. `moonshot-category-evaluator` — KRITISK (blockerande för fas 2a)
- **Vad den gör:** Utvärderar 8–12 kategorier mot portföljkriterier (10x-potential, 2–10 år horisont, tillräckligt stort marknadstak, kontrariärt tillfälle, global tillgänglighet). Producerar ett rang-ordnat category shortlist med explicit motivering per kategori.
- **Prioritet:** KRITISK — fas 2a kan inte genomföras strukturerat utan denna
- **Relevant för fas:** 2a
- **Bygger på:** Inga direkta förebilder. Metodologisk grund från SSFF-ramverkets 14-dimensionella analys + portföljkriterier definierade i Fas 1.
- **Viktigt:** Bygg in explicit LLM-bias-skydd (SSFF-finding: 26% accuracy utan motmedel). Obligatoriskt steg: bear case per kategori innan rangordning.

#### 2. `structural-shift-mapper` — KRITISK (blockerande för fas 2b)
- **Vad den gör:** Identifierar de 2–3 tektoniska skiften inom en vald kategori som skapar asymmetriska möjligheter. Output: skiftbeskrivning, vinnare/förlorare-karta, icke-uppenbara exponeringar, geografisk variation.
- **Prioritet:** KRITISK
- **Relevant för fas:** 2b
- **Bygger på:** `sector-overview` (anpassad version)

#### 3. `global-moonshot-screener` — KRITISK (blockerande för fas 3)
- **Vad den gör:** Screener mot moonshot-kriterier globalt (USA + Norden + EU + UK + Kanada + Australien). Kriterier: pre-revenue, teknologisk differentiering, TAM $1B+, IP-position, trovärdigt team. Output: longlist per tema med motivering.
- **Prioritet:** KRITISK
- **Relevant för fas:** 3
- **Bygger på:** `idea-generation` + `deal-screening` (anpassade)

#### 4. `contrarian-challenger` — HÖG (inför fas 4)
- **Vad den gör:** Systematisk bear case-analys. Vad har marknaden prissatt in? Tre starkaste argumenten mot. Känsliga antaganden. Kräver explicit svar på bear-caset innan portföljbeslut.
- **Prioritet:** HÖG
- **Relevant för fas:** 4
- **Bygger på:** Devil's Advocate-prompten från asiancenturystocks.com + AlphaAgents debatt-mekanism

#### 5. `trl-assessment` — HÖG (inför fas 4)
- **Vad den gör:** Strukturerat ramverk för teknologisk mognadsgrad (TRL 1–9) för deep tech/biotech/klimatbolag. Input: bolag + teknikbeskrivning. Output: TRL-estimat, evidens, typisk tidshorisont till kommersialisering.
- **Prioritet:** HÖG
- **Relevant för fas:** 4

#### 6. `team-ip-evaluator` — HÖG (inför fas 4)
- **Vad den gör:** Systematisk bedömning av grundarteam (domänexpertis, track record, board-kvalitet) och IP-stack (patent, exclusivity, defensibility). Output: team-score och IP-defensibility-rating.
- **Prioritet:** HÖG
- **Relevant för fas:** 4
- **Bygger på:** SSFF Level 5-grundaranalys (3,79× framgångssannolikhet)

#### 7. `portfolio-constructor` — HÖG (inför fas 5)
- **Vad den gör:** Bygger portföljallokering för 10–20 moonshots. Risknivå, sektorspridning, geografisk spridning, katalysator-timing, position sizing. Applicerar modifierat Kelly-kriterium.
- **Prioritet:** HÖG
- **Relevant för fas:** 5

#### 8. `runway-burn-analyzer` — MEDIUM (kan vänta till första faktiska DD)
- **Vad den gör:** Analyserar cash runway, burn rate, finansieringsbehov. Estimerar kvartal till nästa kapitalbehov, utspädningsrisk.
- **Prioritet:** MEDIUM
- **Relevant för fas:** 4

#### 9. `catalyst-calendar` — MEDIUM (kan vänta)
- **Vad den gör:** Spårar kommande katalysatorer per bolag: kliniska data-readouts, FDA/EMA-beslut, patent, partnerskap. Pre-revenue/deep-tech-specifik logik.
- **Prioritet:** MEDIUM
- **Relevant för fas:** 4–5

#### 10. `geographic-opportunity-mapper` — MEDIUM (bygg iterativt)
- **Vad den gör:** Identifierar geografisk edge — varför är ett nordiskt/australienskt bolag undervärderat vs US-peers? Täcker AIM, TSXV, ASX, Nasdaq First North.
- **Prioritet:** MEDIUM
- **Relevant för fas:** 3

---

## Del 3: Research-sidor att bokmärka nu

| Prioritet | Resurs | URL | Syfte |
|-----------|--------|-----|-------|
| 1 | **Redeye** | https://redeye.se | Primär nordisk research — unik täckning av First North/Spotlight, 170 bolag, 25 analytiker, gratis grundtillgång |
| 2 | **BPIQ** | https://bpiq.com | Biotek pipeline och FDA-catalyst-screening — $20/mån, catalyst-kalender och Discord |
| 3 | **BiopharmaWatch** | https://biopharmawatch.com/company-screener | PDUFA-kalender, Probability of Approval-scoring, 1 000+ biotekbolag |
| 4 | **FDA Tracker** | https://fdatracker.com | Kliniska trial-catalysts, Burn Rate-verktyg, FDA Calendar |
| 5 | **Dealroom** | https://dealroom.co | Deep tech startup discovery EU/global, freemium |
| 6 | **Placera Forum** | https://forum.placera.se | Nordisk community, BankID-verifierat, bolagsspecifika trådar |
| 7 | **Seeking Alpha Biotech** | https://seekingalpha.com/biotech-stocks | Global biotek-analys, small/micro cap, analytikerartiklar |
| 8 | **Scout AI — ASX Screener** | https://smallcapdata.com/screener | Australienskt ASX small cap, 1 439+ bolag, gratis, katalysatorfokus |
| 9 | **TMX Money Screener** | https://money.tmx.com/stock-screener | Officiell Kanada-screener, TSXV-listade bolag |
| 10 | **Stock Analysis AIM** | https://stockanalysis.com/list/london-stock-exchange-aim | UK AIM, 601 bolag |
| 11 | **Hello Tomorrow** | https://hello-tomorrow.org | Global deep tech discovery, Top 100, investerarnätverk |
| 12 | **Seraphim Space Index** | https://seraphim.vc/seraphim-space-index | SpaceTech-tracker, kvartalsvis, gratis |
| 13 | **7percent / Robot Pigeon** | https://7percent.substack.com | EU frontier tech-trender, gratis |
| 14 | **Space Ambition** | https://spaceambition.substack.com | Non-biotech hard tech (quantum, energi, rymd), gratis |
| 15 | **Redeye Community** | https://community.redeye.se | Nordisk growth company-diskussion, analytiker kommenterar |
| 16 | **Nasdaq Nordic (officiell)** | https://nasdaqomxnordic.com | Officiella First North- och Nasdaq Stockholm-listningar |
| 17 | **ESMA ESEF-portal** | https://data.esma.europa.eu | EU-noterade bolags XBRL-filings (gratis, manuell workaround) |
| 18 | **ClinicalTrials.gov** | https://clinicaltrials.gov | Biotek pre-revenue — kliniska prövningar (gratis REST API) |
| 19 | **Espacenet (EPO)** | https://worldwide.espacenet.com | Patent-portföljer för deep tech/biotech (gratis) |

---

## Del 4: Metodologiska beslut

Baserat på Fas 1-forskning — dessa designbeslut ska vägleda fas 2–5:

1. **Multi-agent med tydliga rollgränser:** Vi använder specialiserade agenter med definierade ansvarsområden (fundamental, sentiment, makro, syntes). Motivering: TradingAgents, AlphaAgents och MarketSenseAI visar konsekvent bättre resultat än single-agent vid genuint separerbara uppgifter. Men vid lika token-budget (2026-rapporten) matchar single-agent — vi kompenserar med tydlig rollseparation snarare än parallell compute. (Källa: arxiv.org/abs/2604.02460)

2. **Human-in-the-loop är standard:** Vi är ett research-beslutsstöd, inte ett trading-system. Latency är irrelevant. Djupare CoT och Tree-of-Thought är alltid att föredra. Alla beslut kräver mänsklig granskning.

3. **Obligatorisk Devil's Advocate:** Varje bolags- och kategorianalys ska innehålla ett explicit bear case-steg. SSFF-forskningen visar att LLMs utan motmedel har 26% accuracy (100% recall) — dvs. förutsäger "framgång" för nästan allt. `contrarian-challenger`-skillet är inte valfritt.

4. **Förankring i daterade källor:** Alla påståenden ska bindas till tidsstämplade citat från verifierbara källor. Alla prompts och retrievals ska loggas. Detta är kritiskt för pre-revenue-bolag med tunn primärdata och hög hallucination-risk.

5. **Grundarvärdering som separat dimension:** Level 5-grundare (serieentreprenörer med exits, top-tier akademisk bakgrund) visar 3,79× högre framgångssannolikhet. `team-ip-evaluator`-skillet är ett obligatoriskt DD-steg, inte valfritt.

6. **TRL-scoring för alla deep tech:** Teknologisk mognadsgrad (TRL 1–9) ska vara ett explicit scoringkriterium för alla bolag utanför "ren" SaaS/marketplace-kategori. Utan TRL-estimat kan vi inte bedöma tidshorisont.

7. **Nordisk First North-täckning är ett öppet problem:** Inget MCP bekräftar explicit First North-täckning. Avanza-MCP är bästa tillgängliga lösning men är inofficiellt. Komplettera alltid med manuell kontroll via nasdaqomxnordic.com för nordiska kandidater.

8. **Biotech-specifika resurser är separata från deep tech:** BPIQ/BiopharmaWatch/FDA Tracker täcker publika biotek-bolag; Dealroom täcker privata deep tech. Det finns ingen gratis resurs som täcker båda. Välj verktyg baserat på bolagets kategori och noteringsstatus.

9. **Europeiska filings kräver manuell workaround:** SEC EDGAR täcker US-noterade bolag automatiskt. EU-noterade bolag kräver manuell access till ESMA:s ESEF-portal (data.esma.europa.eu) eller nationella register. Planera för detta i fas 4 DD.

---

## Del 5: Förändring av processdesign?

Fas 1 har avslöjat tre saker som bör justeras i processdesignen:

**1. Geografisk coverage-strategi behöver expliciteras.**
Ursprungliga processdesignen nämner "USA, Norden, EU, UK, Kanada, Australien" utan att specificera hur täckning skiljer sig per geografi. MCP-landscape visar att täckning är asymmetrisk: USA (SEC EDGAR, FMP, Alpha Vantage) är vältäckt; Norden (EODHD + Avanza) är delvis täckt med kända luckor; Kanada och Australien kräver separata specialverktyg (TMX, Scout AI). Fas 2a bör börja med de kategorier där vår datatillgång är starkast — undvik att starta med kategorier där vi primärt har kandidater i täckningssvaga geografier.

**2. Pre-revenue definitionen behöver preciseras.**
Vår process inkluderar "pre-revenue moonshot-bolag" men akademisk forskning om LLM-assisterad analys fokuserar antingen på börsstora bolag (large-cap) eller onoterade startups. Det finns ett gap för publika/semi-publika pre-revenue bolag (small-cap biotech på First North, ASX micro-cap deep tech). Vi opererar i detta gap — dokumentera explicit i fas 2a vilka finansiella data vi kan förvänta oss att hitta vs. vad vi måste konstruera från tillgängliga proxy-mätvärden.

**3. Kategorival i fas 2a bör inkludera ett "geografisk täckning"-kriterium.**
Lägg till ett explicit filter i `moonshot-category-evaluator`: "Har vi MCP-täckning eller beprövad manuell workaround för de bolag vi typiskt hittar i denna kategori?". En kategori med uteslutande EU-noterade bolag (svag MCP-täckning) ska rankas ned tills ESMA-workaround är etablerad.

---

## Del 6: Nästa steg — Fas 2a

*Checklist för att starta Fas 2a:*

**MCPs (installera i denna ordning):**
- [ ] Alpha Vantage MCP installerat och testat (`claude mcp add -t http alphavantage "https://mcp.alphavantage.co/mcp?apikey=YOUR_KEY"`)
- [ ] SEC EDGAR MCP installerat och testat (`pip install sec-edgar-mcp && claude mcp add sec-edgar -- python -m sec_edgar_mcp`)
- [ ] EODHD-plan vald (rekommendation: $59.99/mån fundamentals) och MCP installerat
- [ ] Avanza MCP installerat i claude_desktop_config.json

**Skills (hämta i denna ordning):**
- [ ] `macro-regime-detector` hämtad från tradermonty/claude-trading-skills
- [ ] `sector-overview` hämtad från anthropics/financial-services
- [ ] `competitive-analysis` hämtad från anthropics/financial-services
- [ ] `moonshot-category-evaluator` byggd från scratch (BLOCKERANDE — bygg denna innan fas 2a startar)
- [ ] Skill `moonshot-category-evaluator` byggd (klar när: tar en kategori-prompt som input och returnerar strukturerad bedömning med pro/con + rekommendation)

**Research-sidor:**
- [ ] Redeye.se — registrering för grundmedlemskap
- [ ] BPIQ.com — starta free trial (inget kreditkort krävs)
- [ ] Alla 19 URL:er ovan bokmärkta i browser

**Fas 2a-frågan:**
> Vilka 3–5 kategorier (av de ~12 identifierade kandidaterna: klinisk-fas biotech, klimattech/energi, rymd/SpaceTech, quantum computing, deep tech materials, AI-infrastruktur, försvarsteknik, havstech, longevity/healthspan, precision agriculture, novel semiconductors, water technology) har högst förväntad 10x+-potential på 2–10 års horisont, är tillgängliga för privatinvesterare via börsnoterade instrument i minst två av våra geografier, och representerar ett kontrariärt tillfälle i nuvarande makroregim?

`moonshot-category-evaluator` ska besvara denna fråga och producera ett rang-ordnat shortlist med 3–5 kategorier och explicit motivering — inklusive obligatoriskt bear case per kategori.
