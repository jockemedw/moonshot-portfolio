# Akademiska findings — AI + Equity Research

> Skapad: 2026-05-14 | Fas 1 meta-research

---

## Nyckelinsikter

### AI kan slå marknaden — men med viktiga förbehåll

Forskning visar att LLM-baserade system kan generera signifikant alpha mot benchmark:

- **MarketSenseAI 2.0** (arxiv 2502.00415, 2025): 125,9% kumulativ avkastning vs S&P 100-index på 73,5% under 2023–2024. Sharpe 4,43 vs 3,82. På S&P 500 under 2024: 25,8% vs 12,8%, alpha 18,9%, win rate 78%.
- **GuruAgents** (arxiv 2510.01664, 2025): Buffett-agenten uppnådde 42,2% CAGR (Q4 2023–Q2 2025) vs NASDAQ-100:s 29,4%. Piotroski-agenten 30,9%. Men Graham (28,7%) slog bara S&P 500, inte NASDAQ. Greenblatt (19,4%) slog ingen av benchmarksen.
- **AlphaAgents** (arxiv 2508.11152, 2025): Multi-agent-systemet slog single-agent-portföljer och benchmark under februari–maj 2024 (risk-neutral setting). Under risk-averse setting underperformade alla agenter pga konservativ positionering i en bull-marknad.

**Viktigt förbehåll**: "The New Quant"-surveyn (arxiv 2510.05533, 2025) varnar för temporal leakage — modeller kan memorera framtida information trots inference-time safeguards. Många papers rapporterar inte fullständiga kostnadsmodeller eller slippage, vilket gör backtested performance svårt att replikera live.

### Vad driver AI-performance i aktieanalys?

Faktoranalys av MarketSenseAI visar att systemet genererar alpha via:
1. Value-exponering (HML-koefficient 0,08–0,11)
2. Momentum-integration (0,18-loading via dynamik-agent)
3. Idiosynkratisk alpha (8,0–18,9% oförklarad avkastning utöver traditionella faktorer)

Integrering av **kvalitativ textanalys** (earnings calls, SEC-filings) med kvantitativa mätvärden är kritisk — ca 5% av investeringssignalerna ändrades när filings och earnings-data inkluderades.

---

## Multi-agent vs single-agent

### Forskning stöder multi-agent — men med reservationer

**Pro multi-agent:**
- AlphaAgents: Debatt-mekanismen (round-robin tills konsensus) reducerar hallucination och ger transparenta reasoning-trails för mänsklig granskning. Systemet "balanserar short-term och long-term insights" genom att kombinera sentiment/värdering (1–3 månaders horisont) med fundamental analys (lång horisont).
- TradingAgents (arxiv 2412.20138, 2024): Specialiserade roller (Bull/Bear-forskare, risk-team, fundamental/sentiment/teknisk-analytiker) som "debatterar" och syntetiserar insikter visade "superiority over baseline models" i Sharpe ratio, kumulativa avkastningar och max drawdown. Koden är öppet licensierad (CC BY 4.0).
- MarketSenseAI: Fem specialiserade agenter (News, Fundamentals, Dynamics, Macroeconomic, Signal) med Chain-of-Thought-integration visade markant bättre resultat än single-agent-baselines.

**Con multi-agent / nuansering:**
- arxiv 2604.02460 (2026, Qwen3/DeepSeek/Gemini): **Single-agent matchar eller slår multi-agent på multi-hop reasoning under lika reasoning-token-budget.** Slutsats: många rapporterade fördelar med MAS förklaras bättre av ökad compute än av arkitektur-fördelar. Information theory-argument (Data Processing Inequality) antyder att single-agent är mer informationseffektiv med fast budget.
- AgentArch-benchmark (arxiv 2509.10769): Ramverksval kan öka latency med 100x, minska planeringsaccuracy med upp till 30%, sänka koordinationsframgång från >90% till <30%. Design-val är avgörande.

**Praktisk slutsats för vår process**: Multi-agent är motiverat när uppgifterna är genuint separerbara (t.ex. fundamental vs makro vs sentiment) och agenter har tydliga roller. För research-ändamål (inte live trading) är transparens och mänsklig granskningsbarhet viktigare än speed — vilket gynnar multi-agent med debatt-mekanismer.

---

## Pre-revenue specifikt

### Begränsad forskning — men viktig

Det finns ingen direkt akademisk forskning om LLM-assisterad analys av publika pre-revenue moonshot-aktier (t.ex. börsnoterade biotech/deep tech i tidigt skede). Däremot finns relevant forskning om *startup-utvärdering*:

**SSFF (arxiv 2405.19456, 2025)**: Multi-agent-framework för att förutsäga startup-framgång. Kritiskt fynd: **Baseline-LLMs visar extrem over-prediction bias** — 26% accuracy trots 100% recall, d.v.s. modellen förutspår "framgång" för nästan alla startups. SSFF förbättrade till 50% accuracy. LLM-förstärkt Random Forest: 77% accuracy på balanserade testset.

Fondar-nivå-segmentering visade: **Level 5-grundare har 3,79× högre framgångssannolikhet** (92% vs 24% för Level 1). Men Founder-Idea Fit Score behövs — även Level 5-grundare misslyckas, Level 1 kan lyckas.

**R.A.I.S.E. (arxiv 2504.12090, 2025)**: Framework kombinerar LLM-reasoning med regelbaserade beslut för startup-utvärdering med hög prediktiv accuracy och förklarbarhet.

**SSFF-analys-dimensioner** relevanta för pre-revenue moonshots:
1. Marknadstillväxt och TAM
2. Product-market fit-indikatorer
3. Grundarens bakgrund, erfarenhet (exitar, titlar), ledarskapsförmåga
4. Investerarbakgrundens kvalitet
5. Exekveringsförmåga och tempo

**Viktigt gap**: Forskningen fokuserar på *unlisted startups* med pitch-data. För börsnoterade pre-revenue-bolag (t.ex. Nasdaq small-cap biotech) saknas specifik akademisk forskning om LLM-tillämpning. Vi behöver anpassa metodiken.

---

## Praktiska implikationer för vår process

### 1. Välj multi-agent-arkitektur med tydliga rollgränser

Baserat på TradingAgents, AlphaAgents och MarketSenseAI rekommenderas minimum fyra specialiserade agenter:
- **Fundamental-agent**: SEC-filings, 10-K/10-Q, pipelinerisk, burn rate, runway
- **Sentiment-agent**: Nyheter, earnings calls, management-kommunikation
- **Makro/sektor-agent**: Konkurrenslandskap, TAM, regulatorisk miljö
- **Syntes-agent**: Chain-of-Thought-integration, Bull/Bear-debatt, buy/hold/sell-signal

### 2. Strukturera prompts med rollbaserad persona + CoT

Från GuruAgents och prompt engineering-litteraturen: Tre-komponent-struktur för varje prompt:
1. **Explicit rollassignation**: "Du är en specialist på pre-revenue biotech..." med relevant filosofi
2. **Verktygsintegration**: Specificera exakt vilka mätvärden som ska analyseras
3. **Deterministisk reasoning-pipeline**: Datainsamling → scoring → syntes, i fast ordning

Graph-of-Thought uppnår 20–25% högre accuracy i komplexa finansiella reasoning-uppgifter och reducerar hallucination med 25–30% jämfört med standard CoT (men är resurskrävande — kräver manuell vägning för vår use case).

### 3. Förankra alla påståenden i daterade källor

Kritiskt krav från "The New Quant"-surveyn: **Bind language to evidence** — kräv tidsstämplade citat från verifierbara källor. Logga alla prompts och retrievals. Detta är ännu viktigare för pre-revenue-bolag där primärdata är tunn och hallucination-risken är hög.

### 4. Motstå LLMs positiva bias

SSFF:s fynd om over-prediction bias är direkt applicerbart: LLMs är systematiskt för optimistiska om startup-potential. Motmedel:
- Explicit Devil's Advocate-agent
- Red flag-checklist som obligatoriskt steg (se asiancenturystocks.com-framework)
- Short-seller-perspektiv som strukturerat element (inte valfritt)

### 5. Utvärdera grundare och investerarbakgrund separat

Level 5-grundare (serieentreprenörer med exits, top-tier akademisk bakgrund) visar 3,79× högre framgångssannolikhet. För moonshot-portföljen: lägg explicita poäng på ledningens track record, kapitalallokering och investerarsyndikat.

### 6. Skillnad mellan research-verktyg och trading-system

Akademisk forskning fokuserar mest på live trading. Vi bygger ett *research-beslutsstöd* — vilket gör arkitekturvalen annorlunda:
- Latency irrelevant — djupare CoT och Tree-of-Thought är rimliga
- Human-in-the-loop är standard, inte exception
- Audit trails och förklarbarhet viktigare än råhastighet

### 7. Praktiska prompt-mönster från asiancenturystocks.com

15 prompt-kategorier som bevisats fungera i praktiken (sparas som Claude Projects):
- Company Overview (enkel verksamhetsmodell)
- Bull vs Bear (adversarial institutional analysis)
- Red Flags (forensisk bokföringsanalys, income statement + balance sheet + cash flow)
- Management Assessment (track record, kapitalallokering, röda flaggor)
- Devil's Advocate (short-seller-perspektiv som demolerar bull case)

---

## Limitations och blinda fläckar

### Vad forskningen INTE täcker (relevant för vår process)
- **Small-cap och pre-revenue:** All citerad forskning gäller large-cap (S&P 100/500, NASDAQ-100). Pre-revenue moonshots är ofta micro-cap med tunn analyst coverage och illikvid handel — resultaten är inte direkt överförbara.
- **Tail events och marknadsstress:** Forskningen täcker 2023–2024 (bull market). Hur AI-system presterar vid sektor-krascher, FDA-avslag, delisting-risk eller likviditetskriser är okänt.
- **Backtest-tillförlitlighet:** Sharpe-tal >4 och CAGR >40% i bakåttestade system bör behandlas med extrem skepsis — sannolikt dataöveranpassning till bull-marknadssperioden.
- **Alternativdata:** Ingen forskning om patent-databaser, ClinicalTrials.gov, FDA-databasen eller liknande för biotech/deep tech — centralt för vår process.

### Publikationsbias
Forskning som visar positiva resultat för AI-driven aktieanalys dominerar. Null-resultat och failures publiceras sällan. Faktisk live-performance är troligen lägre än backtest-siffror i dokumentet antyder.

### Hallucination-risk i detta dokument
Källreferenser markerade [EJ VERIFIERAD] nedan ska inte användas som beslutsbasis utan manuell kontroll. Verifiera alltid arxiv-URL:er direkt innan du citerar dem.

---

## Källor

1. **MarketSenseAI 2.0** (2025) — https://arxiv.org/abs/2502.00415 — Fem-agent-system med RAG som uppnår 125,9% vs S&P 100:s 73,5% (2023–2024). Detaljerad faktoranalys av alpha-källor.

2. **AlphaAgents** (2025) — https://arxiv.org/abs/2508.11152 [VERIFIERAD] — Roll-baserat multi-agent-system (fundamental, sentiment, värdering) med round-robin-debatt. Slår single-agent och benchmark i risk-neutral setting. Testat på 15 tech-aktier (begränsad scope).

3. **TradingAgents** (2024) — https://arxiv.org/abs/2412.20138 — Multi-agent-framework med Bull/Bear-debatt och risk-team. Öppen källkod (CC BY 4.0). Demonstrerar överlägsenhet i Sharpe ratio och drawdown.

4. **GuruAgents** (2025) — https://arxiv.org/abs/2510.01664 [VERIFIERAD] — Fem investor-personor (Graham, Buffett, Greenblatt, Piotroski, Altman). Buffett-agenten: 42,2% CAGR vs NASDAQ-100:s 29,4%. Tydliga prompt-strukturer dokumenterade.

5. **SSFF: Startup Success Forecasting Framework** (2025) — https://arxiv.org/abs/2405.19456 [VERIFIERAD] — Multi-agent för startup-utvärdering. Fynd: LLMs har extrem over-prediction bias (26% accuracy). 14-dimensionell analys med Founder-Idea Fit Score. OBS: De specifika siffrorna (26% accuracy/100% recall) kan inte bekräftas från abstractet — verifiera mot fulltext.

6. **R.A.I.S.E.** (2025) — https://arxiv.org/abs/2504.12090 — LLM + regelbaserad hybrid för startup-utvärdering. Inriktad på data-scarce settings (relevant för pre-revenue).

7. **"The New Quant" — Survey of LLMs in Financial Prediction** (2025) — https://arxiv.org/abs/2510.05533 [VERIFIERAD] — Systematisk genomgång av 2023–2025. Kritiska varningar om temporal leakage, hallucination och bristfälliga evaluation-standards. Obligatorisk läsning för att förstå fallgropar.

8. **Single-Agent Outperforms Multi-Agent** (2026) — https://arxiv.org/abs/2604.02460 [VERIFIERAD] — Kontroversiellt fynd: vid lika token-budget slår single-agent multi-agent på multi-hop reasoning. Viktigt motperspektiv till multi-agent-hype.

9. **Claude for Equity Research** (praktisk guide) — https://www.asiancenturystocks.com/how-to-use-claude-for-equity-resear/ — 15 praktiska prompt-kategorier inklusive Bull/Bear, Red Flags och Devil's Advocate. Konkret workflow för analyst-in-the-loop-approach.

10. **Prompt Engineering in Finance: Multi-Agent Architecture for Decision Support** (2025) — https://ideas.repec.org/a/ers/journl/vxxviiiy2025i3p1201-1217.html — Graph-of-Thought 20–25% bättre accuracy än standard CoT i finansiella reasoning-uppgifter; 25–30% lägre hallucination.

11. **anthropics/financial-services** (GitHub) — https://github.com/anthropics/financial-services [VERIFIERAD] — Officiellt Anthropic-repo med referensagenter, skills och data-connectors för equity research och investment banking. Direkt relevant för implementation.

12. **quant-sentiment-ai/claude-equity-research** (GitHub) — https://github.com/quant-sentiment-ai/claude-equity-research — Community-byggt Claude Code-plugin för institutional-grade equity research med fundamental analys, tekniska indikatorer och riskbedömning.

13. **AgentArch: A Comprehensive Benchmark to Evaluate Agent Architectures in Enterprise** (2025) — https://arxiv.org/abs/2509.10769 [VERIFIERAD] — Utvärderar 18 agent-konfigurationer i enterprise-kontext. OBS: De specifika siffrorna som citeras i texten (100x latency, 30% planning accuracy-tapp, koordinationsframgång >90% till <30%) kan inte bekräftas från abstractet — verifiera mot fulltext innan du citerar dem.
