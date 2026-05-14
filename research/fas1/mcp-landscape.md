# MCP & API Landscape — Finansiell Data

> Skapad: 2026-05-14  
> Status: Research slutförd  
> Syfte: Kartlägga tillgängliga data-connectors för moonshot-portföljanalys (10–20 pre-revenue bolag, USA/Norden/EU/UK/Kanada/Australien)

---

## Tier 1 — Starkt rekommenderade

### 1. EODHD MCP Server
- **Täckning:** 120 000+ aktier, ETF:er och fonder globalt. 77 read-only verktyg inkl. real-time/historiska kurser, fundamentals, teknisk analys, makroindikatorer, insidertransaktioner.
- **Kostnad:** Gratis (20 anrop/dag) | $19.99/mån (EOD historisk data) | $59.99/mån (fundamentals) | $99.99/mån (all-in-one)
- **Nordisk täckning:** DELVIS — täcker Nasdaq Stockholm (verifierat via CBOE Europe-avtal, 60+ börser); First North-täckning är EJ EXPLICIT BEKRÄFTAD
- **Pre-revenue täckning:** DELVIS — fundamentals kräver betald plan; makro och branschdata finns
- **Installation i Claude.ai:** Via Settings > Extensions > Add, klistra in remote URL: `https://mcpv2.eodhd.dev/v1/mcp?apikey=YOUR_API_KEY` (API-nyckel v1) eller OAuth v2-endpoint — EODHD har en hosted remote MCP-server [VERIFIERAD]
- **Installation i Claude Code:** `claude mcp add -t http eodhd "https://mcpv2.eodhd.dev/v1/mcp?apikey=YOUR_API_KEY"` [VERIFIERAD]
- **GitHub/URL:** https://github.com/EodHistoricalData/EODHD-MCP-Server [VERIFIERAD] | https://eodhd.com/financial-apis/mcp-server-for-financial-data-by-eodhd [VERIFIERAD]
- **Rekommendation:** INSTALLERA NU — bäst nordisk täckning av alla MCP-alternativ (Nasdaq Stockholm bekräftat; First North ej bekräftat)

### 2. Financial Modeling Prep (FMP) MCP Server
- **Täckning:** 70 000+ datapunkter per aktie, 250+ verktyg, finansiella rapporter, SEC-filings, resultatsamtal, 24 kategorier
- **Kostnad:** Gratis (250 anrop/dag, USA only) | Starter ~$15/mån | Premium (UK/Kanada, intraday) | Ultimate (global täckning)
- **Nordisk täckning:** DELVIS — ingår sannolikt i Ultimate-plan (global); ej specificerat för First North. Verifiera på site.
- **Pre-revenue täckning:** NEJ — fokus på börsnoterade bolag med rapporthistorik
- **Installation i Claude.ai:** Lokal MCP-server (npm), ej hosted remote URL — anslut via Claude Desktop config (se nedan) [EJ VERIFIERAD som remote connector]
- **Installation i Claude Code:** `claude mcp add -e FMP_API_KEY=YOUR_KEY -s user financial-modeling-prep -- npx -y @houtini/fmp-mcp` (npm-paket, lokal server) [VERIFIERAD] — OBS: detta är FMP, inte Financial Datasets (annan produkt, se entry #13)
- **GitHub/URL:** https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server [VERIFIERAD] | https://github.com/houtini-ai/fmp-mcp [VERIFIERAD] | https://site.financialmodelingprep.com/developer/docs/mcp-server [EJ VERIFIERAD — HTTP 403]
- **Rekommendation:** INSTALLERA NU för USA/UK/Kanada-analys; utvärdera nordisk täckning separat

### 3. Alpha Vantage MCP Server (officiell)
- **Täckning:** Real-time och historiska aktiekurser, options, forex, crypto, råvaror, ekonomiska indikatorer, 50+ tekniska indikatorer, fundamentals, nyheter
- **Kostnad:** Gratis API-nyckel (25 premium-anrop/dag, 500 standard-anrop/dag) | Premium från $50/mån för höga volym
- **Nordisk täckning:** DELVIS — bred global täckning via SYMBOL_SEARCH men nordisk djupdykning ej specificerad
- **Pre-revenue täckning:** NEJ — börsnoterade bolag
- **Installation i Claude.ai:** Via Remote MCP URL `https://mcp.alphavantage.co/mcp?apikey=YOUR_KEY`
- **Installation i Claude Code:** `claude mcp add -t http alphavantage https://mcp.alphavantage.co/mcp?apikey=YOUR_API_KEY`
- **GitHub/URL:** https://github.com/alphavantage/alpha_vantage_mcp [VERIFIERAD] | https://mcp.alphavantage.co/ [VERIFIERAD]
- **Rekommendation:** INSTALLERA NU — gratis ingångspunkt, brett stöd, enkel installation

### 4. SEC EDGAR MCP (EdgarTools/sec-edgar-mcp)
- **Täckning:** 13M+ SEC-filings, XBRL finansiella rapporter, 10-K/10-Q/8-K, insiderhandel, 10 000+ US-bolag
- **Kostnad:** GRATIS — ingen API-nyckel krävs (EdgarTools), öppen källkod MIT
- **Nordisk täckning:** NEJ — US-noterade bolag via SEC
- **Pre-revenue täckning:** JA — många pre-revenue bolag lämnar in SEC-filings (S-1, 10-K, 8-K)
- **Installation i Claude.ai:** Ej direkt via officiell marketplace; custom connector möjlig med edgar.tools
- **Installation i Claude Code:** `claude mcp add sec-edgar -- python -m sec_edgar_mcp` (kräver `pip install sec-edgar-mcp` först) [VERIFIERAD format] — alternativt `pip install sec-edgar-mcp` registrerar INTE servern automatiskt i Claude Code; använd alltid `claude mcp add`-kommandot
- **GitHub/URL:** https://github.com/stefanoamorelli/sec-edgar-mcp [VERIFIERAD] | https://www.edgartools.io/edgartools-mcp-for-sec-filings [VERIFIERAD]
- **Rekommendation:** INSTALLERA NU — gratis, kritisk för US-noterade moonshots (pre-IPO filings)

---

## Tier 2 — Komplement

### 5. Yahoo Finance MCP Server (yfinance, inofficiell)
- **Täckning:** Aktiekurser, historik, finansiella rapporter, analytikerbetyg, nyheter, options
- **Kostnad:** GRATIS — ingen API-nyckel krävs
- **Nordisk täckning:** DELVIS — Yahoo Finance täcker stora nordiska aktier men ej alla First North-bolag
- **Pre-revenue täckning:** NEJ — börsnoterade bolag
- **Installation i Claude.ai:** Ej via officiell marketplace; local MCP via Claude Desktop
- **Installation i Claude Code:** Lägg till i `claude_desktop_config.json`: `{"mcpServers": {"yahoo-finance": {"command": "uvx", "args": ["mcp-yahoo-finance"]}}}`
- **GitHub/URL:** https://github.com/Alex2Yang97/yahoo-finance-mcp [VERIFIERAD] | https://github.com/danishashko/yahoo-finance-mcp [VERIFIERAD]
- **Rekommendation:** INSTALLERA SOM KOMPLEMENT — gratis backup, bred täckning, ingen nyckel

### 6. Polygon.io MCP Server (officiell)
- **Täckning:** Aktier, options, forex, crypto — alla Polygon.io endpoints inkl. historik, realtid, fundamentals, dividender, splits
- **Kostnad:** Gratis (begränsad historik) | $29/mån (Starter) | $79/mån (Developer) | $199/mån (Advanced)
- **Nordisk täckning:** NEJ — fokus på US-marknaden (NYSE, NASDAQ)
- **Pre-revenue täckning:** NEJ — börsnoterade bolag
- **Installation i Claude.ai:** Custom connector via Settings > Connectors
- **Installation i Claude Code:** `claude mcp add polygon -e POLYGON_API_KEY=your_key -- uvx --from git+https://github.com/polygon-io/mcp_polygon mcp_polygon`
- **GitHub/URL:** https://github.com/polygon-io/mcp_polygon [VERIFIERAD]
- **Rekommendation:** UTVÄRDERA — stark för US small-cap analys, ej nordisk täckning

### 7. Avanza MCP Server (inofficiell, Sverige)
- **Täckning:** Svenska aktier, fonder, ETF:er, certifikat, warranter — real-time kurser, orderdjup, historik, finansiella nyckeltal, ESG
- **Kostnad:** GRATIS — öppen källkod MIT (Avanzas API är inofficiellt och odokumenterat)
- **Nordisk täckning:** DELVIS/EJ VERIFIERAD — fokus på Sverige, täcker troligtvis Nasdaq Stockholm och troligtvis First North (ej explicit bekräftat i API-dokumentation)
- **Pre-revenue täckning:** DELVIS — täcker small-cap noterade på Avanza inkl. tillväxtbolag
- **Installation i Claude.ai:** Ej via officiell marketplace; local MCP via Claude Desktop
- **Installation i Claude Code:** Lägg till i config: `{"command": "uvx", "args": ["--prerelease=allow", "avanza-mcp"]}`
- **GitHub/URL:** https://github.com/AnteWall/avanza-mcp [VERIFIERAD]
- **VARNING:** Inofficiellt API — kan tas ned eller ändras utan förvarning. Ej för produktionskritisk användning.
- **Rekommendation:** INSTALLERA FÖR NORDISK ANALYS — unik nordisk täckning, men säkerhetskopiera med EODHD

### 8. Crunchbase MCP Server
- **Täckning:** Startup-profiler, finansieringsrundor, förvärv, investerardata, trendlistor
- **Kostnad:** API kräver betald plan — Basic $49/mån | Pro $99/mån. Gratis-tier borttagen 2025.
- **Nordisk täckning:** DELVIS — global databas inkl. nordiska startups (variabel täckning)
- **Pre-revenue täckning:** JA — kärndatabas för pre-revenue startups och VC-finansierade bolag
- **Installation i Claude.ai:** Custom connector via Settings > Connectors med API-nyckel
- **Installation i Claude Code:** `npm install` + API-nyckel (se GitHub)
- **GitHub/URL:** https://github.com/Cyreslab-AI/crunchbase-mcp-server [VERIFIERAD]
- **Rekommendation:** UTVÄRDERA — viktig för pre-revenue men kostnad och bristfällig nordisk täckning begränsar värdet

---

## Tier 3 — Specialfall

### 9. PitchBook Premium Connector (enterprise)
- **Täckning:** Privata marknader, VC-data, fonddata, deal-data, portföljbolag, jämförelsedata
- **Kostnad:** Kräver PitchBook-licens (enterprise, ~$20 000+/år) — ej tillgänglig för privatpersoner
- **Nordisk täckning:** JA — global täckning inkl. Norden
- **Pre-revenue täckning:** JA — kärnfokus på pre-IPO och VC-portföljbolag
- **Installation i Claude.ai:** Via PitchBook Premium Connector (SSO, cloud-managed) — kräver aktiv licens
- **Installation i Claude Code:** Ej specificerat; troligen via enterprise API
- **URL:** https://pitchbook.com/products/premium-connectors [VERIFIERAD]
- **Rekommendation:** SKIPPA för nu — onåbar kostnad för individuell portföljanalys

### 10. LSEG (Refinitiv) MCP Server
- **Täckning:** Live yield curves, priser, volatilitetssytor, FX-kurser, real-time nyheter — institutionell kvalitet
- **Kostnad:** Institutionell prissättning (minst $20 000+/år)
- **Nordisk täckning:** JA — global täckning
- **Pre-revenue täckning:** NEJ — fokus på noterade marknader
- **Installation i Claude.ai:** Via Claude for Financial Services (joint customer-program)
- **URL:** https://www.lseg.com/en/insights/mcp-the-next-frontier-for-financial-markets [VERIFIERAD]
- **Rekommendation:** SKIPPA — institutionell kostnad

### 11. Anthropic Financial Services Connectors (S&P, FactSet, Moody's, Morningstar etc.)
- **Täckning:** Institutionell data — kreditbetyg, fundamentals, private market intelligence
- **Kostnad:** Joint customer-program, enterprise prissättning
- **Nordisk täckning:** DELVIS (varierar per leverantör)
- **Pre-revenue täckning:** DELVIS (Moody's täcker 600M privata + publika bolag)
- **Installation i Claude.ai:** Via Claude for Financial Services (betald enterprise-plan)
- **URL:** https://www.anthropic.com/news/finance-agents [VERIFIERAD]
- **Rekommendation:** SKIPPA för nu — enterprise-fokus

### 12. Dealroom API
- **Täckning:** 2.4M+ bolag globalt, finansieringsrundor, investerare, ekosystemdata
- **Kostnad:** Gratis för founders/jobsökare (begränsad webbaccess) | API är betald enterprise
- **Nordisk täckning:** JA — stark täckning av nordiska startups och ekosystem
- **Pre-revenue täckning:** JA — fokus på startups och scale-ups
- **Installation i Claude.ai/Code:** Inget MCP-paket identifierat — manuell API-integration krävs
- **URL:** https://dealroom.co/products/dealroom-api [VERIFIERAD]
- **Rekommendation:** UTVÄRDERA för manuell integration — unik nordisk startup-täckning

### 13. Financial Datasets MCP (financialdatasets.ai)
- **Täckning:** Aktiekurser, finansiella rapporter, SEC-filings, insidertransaktioner, nyheter, centralbanksräntor
- **Kostnad:** Ej specificerat på GitHub — kräver konto på financialdatasets.ai
- **Nordisk täckning:** EJ VERIFIERAD
- **Pre-revenue täckning:** DELVIS (SEC-filings inkluderade)
- **Installation i Claude Code:** `claude mcp add --transport http financial-datasets https://mcp.financialdatasets.ai/` (OAuth)
- **GitHub/URL:** https://github.com/financial-datasets/mcp-server [VERIFIERAD] | https://docs.financialdatasets.ai/mcp-server [VERIFIERAD]
- **Rekommendation:** UTVÄRDERA — enkel OAuth-installation, oklar nordisk täckning

---

## Luckor som ingen MCP täcker

Följande datasegment saknar användbara MCP-connectors för moonshot-portföljanalys:

| Lucka | Beskrivning | Manuell workaround |
|-------|-------------|-------------------|
| **First North djupdata** | Historik, handelsvolym, kursutveckling för alla First North-bolag | Avanza-MCP (inofficiellt) + manuell nedladdning från nasdaqomxnordic.com |
| **Pre-revenue fundamentals (ej SEC)** | Resultaträkning, burn rate, runway för ej SEC-registrerade europeiska startups | Dealroom webbtjänst manuellt; Beauhurst (UK, betald) |
| **Nordisk VC-dealflow** | Finansieringsrundor för onoterade nordiska bolag | Dealroom.co (web) + Nordic9.com |
| **Europeisk equivalent till SEC-filings** | Årsredovisningar för EU-noterade bolag (ej SEC) | Euronext Company Filing-portal manuellt; Retriever Business (Sverige) |
| **Patentdata** | Patent-portföljer för deep tech/biotech moonshots | USPTO free API + Espacenet (EPO) — inget MCP |
| **Kliniska prövningar** | ClinicalTrials.gov för biotech pre-revenue | clinicaltrials.gov API (gratis REST, inget MCP) |
| **Regulatorisk status** | EMA, FDA approval pipeline | FDA Drugs@FDA API (gratis REST, inget MCP) |
| **Venture debt / convertibles** | Pre-IPO finansieringsstruktur | Crunchbase + manuell research |
| **EU regulatory filings (XBRL/ESEF)** | Europeiska börsbolag rapporterar i XBRL-format via ESMA:s ESEF-krav. ESMA:s portal (data.esma.europa.eu) ger tillgång utan MCP — manuell workaround för EU-noterade moonshots. | data.esma.europa.eu (gratis webbportal, inget MCP) |

---

## Nordisk täckning — separat analys

### Tillgängliga lösningar

| Datakälla | Täckning | Kostnad | MCP-stöd | Status |
|-----------|----------|---------|-----------|--------|
| **EODHD** | Nasdaq Stockholm (verifierat via CBOE Europe); First North: EJ BEKRÄFTAD | $20–100/mån | JA (officiell) | [VERIFIERAD — Nasdaq Stockholm; First North EJ VERIFIERAD] |
| **Avanza MCP** | Troligtvis Nasdaq Stockholm + troligtvis First North (ej explicit bekräftat) | GRATIS | JA (inofficiell) | [EJ VERIFIERAD täckning] |
| **Millistream** | Nasdaq Nordic (SE/DK/FI/NO), LSE, Deutsche Börse | 549–1299 SEK/mån | NEJ (inget MCP) | [VERIFIERAD] |
| **nasdaqnordic_query (Python)** | Nasdaq Nordic börser — SE/FI/NO/DK | GRATIS | NEJ (Python-lib) | [VERIFIERAD — GitHub] |
| **Yahoo Finance MCP** | Stora nordiska aktier (OMX30 etc.) | GRATIS | JA (inofficiell) | [VERIFIERAD] |

### Specifikt om First North Growth Market

- **Nasdaq First North** har 363 bolag på Nasdaq Stockholm (per Q2 2025)
- **Avanza-MCP** är troligaste sättet att nå First North-data via MCP idag, men täckning är ej explicit bekräftad i API-dokumentation
- **EODHD** täcker Nasdaq Stockholm via CBOE Europe-avtal, men First North-täckning är ej explicit bekräftad
- **Notera: First North-täckning är inte bekräftad för något MCP** — alla påståenden om First North är baserade på indirekt slutledning
- **nasdaqnordic_query** (Python, gratis) kan komplettera: https://github.com/samlinz/nasdaqnordic_query
- **Millistream** är ledande nordisk dataleverantör men saknar MCP-integration

### Rekommenderat nordiskt datastack

1. **EODHD** ($20–100/mån) — primär källa för nordiska fundamentals och EOD-data
2. **Avanza-MCP** (gratis, inofficiell) — real-time och First North-täckning
3. **Dealroom.co** (manuell webbaccess, gratis för founders) — pre-revenue nordiska startups

---

## Installationsöversikt för Claude Code (sammanfattning)

```bash
# Gratis — installera direkt
claude mcp add -t http alphavantage "https://mcp.alphavantage.co/mcp?apikey=YOUR_KEY"
claude mcp add --transport http financial-datasets https://mcp.financialdatasets.ai/

# SEC EDGAR (gratis, ingen nyckel)
pip install sec-edgar-mcp
claude mcp add sec-edgar -- python -m sec_edgar_mcp
# OBS: pip install ensamt registrerar INTE servern — claude mcp add krävs
# Alternativt: edgar.tools (automatisk inloggning via webb)

# Yahoo Finance (gratis, ingen nyckel)
# Lägg till i ~/.claude/claude_desktop_config.json:
# {"mcpServers": {"yahoo-finance": {"command": "uvx", "args": ["mcp-yahoo-finance"]}}}

# Avanza Sverige (gratis, inofficiell)
# Lägg till i config: {"command": "uvx", "args": ["--prerelease=allow", "avanza-mcp"]}

# Betald — kräver API-nyckel
# EODHD (remote hosted, verifierad):
claude mcp add -t http eodhd "https://mcpv2.eodhd.dev/v1/mcp?apikey=YOUR_API_KEY"
# FMP (lokal npm-server, verifierad):
claude mcp add -e FMP_API_KEY=YOUR_KEY -s user financial-modeling-prep -- npx -y @houtini/fmp-mcp
# Polygon.io: claude mcp add polygon -e POLYGON_API_KEY=xxx -- uvx --from git+https://github.com/polygon-io/mcp_polygon mcp_polygon
```

---

## Källor

- https://github.com/financial-datasets/mcp-server [VERIFIERAD]
- https://mcp.alphavantage.co/ [VERIFIERAD]
- https://eodhd.com/financial-apis/mcp-server-for-financial-data-by-eodhd [VERIFIERAD]
- https://eodhd.com/pricing [VERIFIERAD]
- https://github.com/wshobson/mcp-trader [VERIFIERAD]
- https://github.com/Alex2Yang97/yahoo-finance-mcp [VERIFIERAD]
- https://github.com/stefanoamorelli/sec-edgar-mcp [VERIFIERAD]
- https://github.com/leopoldodonnell/edgar-mcp [VERIFIERAD]
- https://github.com/OctagonAI/octagon-sec-filings-mcp [VERIFIERAD]
- https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server [VERIFIERAD]
- https://github.com/polygon-io/mcp_polygon [VERIFIERAD]
- https://github.com/AnteWall/avanza-mcp [VERIFIERAD]
- https://github.com/Cyreslab-AI/crunchbase-mcp-server [VERIFIERAD]
- https://pitchbook.com/products/premium-connectors [VERIFIERAD]
- https://dealroom.co/products/dealroom-api [VERIFIERAD]
- https://www.anthropic.com/news/finance-agents [VERIFIERAD]
- https://docs.financialdatasets.ai/mcp-server [VERIFIERAD]
- https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp [VERIFIERAD via sökning]
- https://github.com/samlinz/nasdaqnordic_query [VERIFIERAD]
- https://millistream.com/ [VERIFIERAD]
- https://www.lseg.com/en/insights/mcp-the-next-frontier-for-financial-markets [VERIFIERAD]
- https://www.edgartools.io/edgartools-mcp-for-sec-filings [VERIFIERAD via sökning]
- https://modelcontextprotocol.io/ [VERIFIERAD]
- https://github.com/EodHistoricalData/EODHD-MCP-Server [VERIFIERAD]
- https://github.com/houtini-ai/fmp-mcp [VERIFIERAD]
- https://www.npmjs.com/package/@houtini/fmp-mcp [VERIFIERAD]
