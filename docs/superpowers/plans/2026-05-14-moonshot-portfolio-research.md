# Moonshot Portfolio Research — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Exekvera ett systematiskt moonshot-portföljarbete i fem faser — från meta-research på verktyg och best practices till en färdig portfölj av 10–20 pre-revenue bolag med 10x+-potential.

**Architecture:** Multi-fas research-tratt. Fas 1 (meta-research) levererar konkreta verktygsrekommendationer som låser upp Fas 2–5. Fas 2a–2b etablerar tematisk inriktning. Fas 3–4 bygger och filtrerar kandidatlistan. Fas 5 konstruerar portföljen. Varje fas producerar ett eget markdown-dokument som är input till nästa fas.

**Tech Stack:** Claude Code, WebSearch, WebFetch, MCPs (bestäms i Fas 1), markdown-dokument som persistent state.

**Spec:** `docs/superpowers/specs/2026-05-14-moonshot-portfolio-design.md`

---

### Task 0: Repo-setup

**Files:**
- Init: `C:\Users\joaki\Documents\GitHub\moonshot\`

- [ ] **Steg 1: Initiera git-repo**
```bash
git init
git add docs/
git commit -m "init: moonshot portfolio research project"
```

---

## FAS 1 — Meta-research

**Mål:** Kartlägg best practices, tillgängliga MCPs, research-sidor och AI-workflows för pre-revenue moonshot-analys. Output är ett konkret setup-dokument.

---

### Task 1: Akademisk research — AI + equity research

**Files:**
- Create: `research/fas1/academic-findings.md`

- [ ] **Steg 1: Sök efter akademiska papers om AI-driven stock-picking och equity research (2023–2025)**

Sökfrågor att köra via WebSearch:
```
"AI agent stock picking" site:arxiv.org 2024 2025
"multi-agent equity research" LLM 2024
"LLM financial analysis" pre-revenue startup investing
"Claude GPT stock analysis best practices" 2024 2025
```

- [ ] **Steg 2: Sök efter vad konkret institutionell och retail AI-research producerar**

```
"AI stock research workflow" Claude GPT practical guide
"financial research MCP" Claude anthropic
"equity research LLM prompt engineering" 2024
site:github.com "stock analysis" "claude" OR "anthropic"
```

- [ ] **Steg 3: Läs de 3–5 mest relevanta källorna i detalj via WebFetch**

Prioritera: papers om multi-agent-arkitektur för aktieanalys, praktiska guides med konkreta prompt-strukturer, GitHub-repos med beprövade workflows.

- [ ] **Steg 4: Dokumentera findings i `research/fas1/academic-findings.md`**

Struktur:
```markdown
# Akademiska findings — AI + Equity Research

## Nyckelinsikter
[Vad säger forskningen om hur AI bäst används för aktieanalys?]

## Multi-agent vs single-agent
[Vad visar forskning om arkitekturval?]

## Pre-revenue specifikt
[Finns det forskning specifikt om pre-revenue / deep tech / moonshots?]

## Praktiska implikationer för vår process
[Vad bör vi ta med oss konkret?]

## Källor
[Länklista med en mening per källa]
```

- [ ] **Steg 5: Commit**
```bash
git add research/fas1/academic-findings.md
git commit -m "research: fas1 academic findings on AI equity research"
```

---

### Task 2: MCP-kartläggning — finansiella data-connectors

**Files:**
- Create: `research/fas1/mcp-landscape.md`

- [ ] **Steg 1: Sök efter tillgängliga MCPs för finansiell data**

```
site:github.com "MCP" "financial" "stock" server
"model context protocol" financial data connector 2024 2025
anthropic MCP marketplace financial equity
"MCP server" SEC EDGAR Bloomberg FactSet
```

- [ ] **Steg 2: Sök efter gratis-tier och retail-vänliga alternativ**

```
"financial datasets API" free tier stock data
"financial modeling prep" MCP Claude
SEC EDGAR API free MCP connector
"alpha vantage" OR "polygon.io" OR "yahoo finance" MCP 2024
Nordic stocks API "First North" OR "Nasdaq Stockholm" data
```

- [ ] **Steg 3: Sök efter vad som täcker pre-revenue och startups specifikt**

```
"Crunchbase API" MCP Claude connector
"PitchBook" alternative free API startup data
"AngelList" OR "Dealroom" API data connector
pre-revenue company database API free
```

- [ ] **Steg 4: För varje relevant MCP/API — dokumentera täckning, kostnad, installation**

Dokumentera i `research/fas1/mcp-landscape.md`:
```markdown
# MCP & API Landscape — Finansiell Data

## Tier 1 — Starkt rekommenderade
### [MCP-namn]
- Täckning: [vad täcker den?]
- Kostnad: [gratis / freemium / betald]
- Nordisk täckning: [ja/nej/delvis]
- Pre-revenue täckning: [ja/nej/delvis]
- Installation: [hur kopplas den till Claude.ai / Claude Code?]
- Rekommendation: [installera nu / testa / skippa]

## Tier 2 — Komplement
[samma struktur]

## Luckor
[Vad täcks inte av något MCP? Hur hanterar vi det manuellt?]
```

- [ ] **Steg 5: Commit**
```bash
git add research/fas1/mcp-landscape.md
git commit -m "research: fas1 MCP landscape for financial data"
```

---

### Task 3: Research-sidor och praktiker-communities

**Files:**
- Create: `research/fas1/research-resources.md`

- [ ] **Steg 1: Sök efter research-sidor specifikt för pre-revenue och moonshot-bolag**

```
best websites deep tech startup research investor
pre-revenue biotech research site investor
"moonshot investing" research methodology site
site:substack.com deep tech investing AI analysis
"speculative tech" OR "frontier tech" investing newsletter resource
```

- [ ] **Steg 2: Sök efter communities och praktiker som använder AI för stock research**

```
"AI stock analysis" workflow practical guide 2024 2025
Reddit "AI investing" Claude GPT workflow
"using Claude for investing" OR "using GPT for stocks" methodology
FinTwit AI research tools investors use
```

- [ ] **Steg 3: Sök efter nordiska/europeiska specifika resurser**

```
"First North" research tool investor Sweden
Avanza fundamental analys verktyg
Nordic small cap research site investor
"Stockholmsbörsen" pre-revenue biotech tech research
```

- [ ] **Steg 4: Dokumentera i `research/fas1/research-resources.md`**

```markdown
# Research-resurser

## Databaser och screening-sidor
[URL, vad den gör, kostnad, relevans för pre-revenue/moonshots]

## Newsletters och analytiker
[Namn, fokus, varför relevant]

## Communities
[Plattform, fokus, signal/noise-bedömning]

## Nordiska resurser
[Specifikt för First North, Avanza, nordiska pre-revenue]

## Prioriterade bokmärken för fas 2–4
[De 5–10 sidor vi faktiskt kommer använda]
```

- [ ] **Steg 5: Commit**
```bash
git add research/fas1/research-resources.md
git commit -m "research: fas1 research resources and practitioner communities"
```

---

### Task 4: Skills-inventering — vad finns, vad behöver byggas

**Files:**
- Create: `research/fas1/skills-inventory.md`

- [ ] **Steg 1: Sök efter färdiga skills för finansiell analys**

```
site:github.com anthropic skills "equity research" OR "stock analysis"
"Claude skills" financial analysis investment
anthropic "financial-services" github skills
superpowers skill finance investment
```

- [ ] **Steg 2: Inspektera Anthropic's financial-services repo om det existerar**

Verifiera om `github.com/anthropics/financial-services` existerar och vad det innehåller. Om det finns: lista skills och bedöm vilka som är direkt användbara för moonshot-analys.

- [ ] **Steg 3: Identifiera gaps — vad behöver byggas från scratch**

Baserat på process-faserna (2a, 2b, 3, 4, 5) — vilka skills saknas helt och behöver byggas? Prioritera efter vilka som ger mest värde per ansträngning.

- [ ] **Steg 4: Dokumentera i `research/fas1/skills-inventory.md`**

```markdown
# Skills Inventory

## Befintliga skills att hämta direkt
[Namn, källa, vad den gör, relevans]

## Skills att anpassa
[Befintlig skill → anpassad version, vad som behöver ändras]

## Skills att bygga från scratch
[Namn, syfte, prioritet: hög/medium/låg]

## Rekommenderad implementation-ordning
[I vilken ordning bygger vi skills?]
```

- [ ] **Steg 5: Commit**
```bash
git add research/fas1/skills-inventory.md
git commit -m "research: fas1 skills inventory and gaps"
```

---

### Task 5: Syntes — Fas 1 setup-rekommendation

**Files:**
- Create: `research/fas1/SETUP-RECOMMENDATION.md`

- [ ] **Steg 1: Läs igenom alla fyra Fas 1-dokument**

- `research/fas1/academic-findings.md`
- `research/fas1/mcp-landscape.md`
- `research/fas1/research-resources.md`
- `research/fas1/skills-inventory.md`

- [ ] **Steg 2: Skriv konkret setup-rekommendation**

```markdown
# Setup-rekommendation — Moonshot Research Stack

## MCPs att installera nu (prioritetsordning)
1. [MCP-namn] — [varför, hur installera]
2. ...

## Skills att hämta/bygga innan Fas 2
1. [Skill-namn] — [hämta från X / bygga från scratch]
2. ...

## Research-sidor att ha öppna under arbetet
[De 5 viktigaste]

## Vad vi gör manuellt (ingen MCP täcker det)
[Lista med manuella workarounds]

## Förändring av processdesign?
[Om Fas 1 avslöjat att något i spec:en bör justeras — flagga det här]
```

- [ ] **Steg 3: Presentera rekommendationen för användaren och invänta beslut**

Användaren godkänner setup innan vi går vidare till Fas 2a.

- [ ] **Steg 4: Commit**
```bash
git add research/fas1/SETUP-RECOMMENDATION.md
git commit -m "research: fas1 complete — setup recommendation ready for review"
```

---

## FAS 2–5 — Outline (detaljplaneras efter Fas 1)

Dessa faser planeras i detalj när Fas 1-resultaten är klara och setup-rekommendationen är godkänd.

**Fas 2a:** Kategorivärdering → `research/fas2a/category-evaluation.md`
**Fas 2b:** Tematisk discovery → `research/fas2b/themes.md`
**Fas 3:** Bolagsscreening per tema → `research/fas3/<tema>/longlist.md` + `shortlist.md`
**Fas 4:** Due diligence per kandidat → `research/fas4/<bolag>/thesis.md`
**Fas 5:** Portföljkonstruktion → `research/fas5/portfolio.md`
