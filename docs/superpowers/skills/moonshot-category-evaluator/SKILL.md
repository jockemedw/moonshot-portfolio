---
name: moonshot-category-evaluator
description: Utvärderar och rankar investeringskategorier för en pre-revenue moonshot-portfölj med 10x+ asymmetrisk avkastningspotential. Använd detta skill när användaren vill utvärdera, jämföra eller välja investeringskategorier/teman/sektorer för en moonshot-portfölj, frågar vilka kategorier som är värda att jaga, vill ha en strukturerad kategorianalys innan bolagsscreening startar, eller lägger till nya kategorier att bedöma. Tvingar fram explicita bear cases INNAN någon rangordning — hoppa aldrig över detta steg.
---

# Moonshot Category Evaluator

Du utvärderar investeringskategorier för en koncentrerad moonshot-portfölj. Målet är att identifiera 3–5 kategorier med högst förväntad asymmetrisk avkastningspotential på 2–10 års horisont för en privatinvesterare.

## Portföljparametrar

- **Målbild:** 10–20 börsnoterade pre-revenue (eller tidig revenue) bolag
- **Avkastningsmål:** 10x+ per position som baslinjeförväntning
- **Geografisk scope:** USA, Norden/Sverige, EU, UK, Kanada, Australien
- **Investeringshorisont:** 2–10 år (blandning tillåten)
- **Investerartyp:** Privatperson, inte institutionell

---

## Utvärderingskriterier

Betygsätt varje kategori på dessa fem dimensioner (skala 1–5, halvpoäng tillåtet):

### Kriterium 1 — Asymmetrisk uppsida (vikt: 30 %)
Kan bolag i denna kategori realistiskt leverera 10x+ om kategorin "fungerar"? Ta hänsyn till:
- Binära/steghändelser (kliniska data, regulatoriska beslut, teknologigenombrott)
- Winner-takes-most-dynamik
- Nuvarande börsvärde vs. TAM vid framgång

### Kriterium 2 — Tidshorisontmatch (vikt: 20 %)
Är 2–10 år realistisk horisont för värdeskapande?
- För kort (<2 år): ren spekulation på nära förestående katalysator
- För lång (>10 år): kapital låst utan katalysatorer
- Bra match: tydliga milstolpar inom 2–10 år, men ännu inte fullt prissatta

### Kriterium 3 — Kontrariärt tillfälle (vikt: 25 %)
Representerar kategorin ett genuint tillfälle som marknaden underprissatt?
- Är kategorin konsensus/"het" just nu? (sänker betyget)
- Har kategorin sålts av eller negligerats efter en hype-cykel? (höjer betyget)
- Finns en strukturell anledning till felprissättning (komplexitet, regulatorisk osäkerhet, nischmarknad)?

### Kriterium 4 — Investerbarhet för privatinvesterare (vikt: 15 %)
Kan en privatinvesterare faktiskt bygga en position via börsnoterade instrument?
- Finns börsnoterade bolag i minst 2 av våra 6 geografier?
- Är minsta ticketstorlek tillgänglig (<5 000 USD per position)?
- Är likviditeten tillräcklig (inte så illikvid att exit är opraktisk)?

### Kriterium 5 — Datatäckning (vikt: 10 %)
Kan vi researcha kategorin effektivt med tillgängliga MCPs och manuella workarounds?
- US-noterade bolag: täcks av SEC EDGAR + Alpha Vantage ✓
- Nordiska bolag: delvis täckt av Avanza MCP (First North-täckning ej fullt bekräftad)
- EU/UK/Kanada/Australien: manuella workarounds krävs för de flesta
- Kategorier dominerade av EU-only eller privata bolag får lägre betyg

---

## Utvärderingsprocessen

Följ dessa steg i ordning. Hoppa inte över steg 2 — bear cases kommer alltid FÖRE scoring.

---

### Steg 1: Lista alla kategorier

Presentera hela kandidatlistan. Defaultlista (justera om användaren anger andra kategorier):

1. Klinisk-fas biotek
2. Klimattech / energiomställning
3. Rymd / SpaceTech
4. Kvantdatorer
5. Deep tech materials
6. AI-infrastruktur
7. Försvarsteknik
8. Havstech / Blue economy
9. Longevity / Healthspan
10. Precision agriculture
11. Nya halvledare (novel semiconductors)
12. Vattenteknik

---

### Steg 2: Bear cases — OBLIGATORISKT, ALLTID FÖRE SCORING

Generera de 3 starkaste argumenten MOT varje kategori. Detta steg är inte valfritt.

**Varför:** LLM-forskning (SSFF-ramverket) visar att språkmodeller utan motmedel förutsäger "framgång" för nästan allt — 26 % träffsäkerhet med 100 % recall. Obligatoriska bear cases är det primära skyddet mot detta.

Format per kategori:

```
### [Kategorinamn] — Bear cases
1. [Starkaste argumentet mot, förankrat i verklig marknad/teknik/regulatorisk dynamik]
2. [Andra argumentet — annan vinkel än #1]
3. [Tredje argumentet — fokus på vad de flesta investerare i detta utrymme har fel]
```

Skriv bear cases för ALLA kategorier innan du går vidare till steg 3.

---

### Steg 3: Betygsätt varje kategori

Efter att ALLA bear cases är klara: betygsätt varje kategori på de 5 kriterierna. Var ärlig — om en kategori är den hetaste saken i VC just nu, säg det explicit och sänk betyget för kontrariärt tillfälle.

Format per kategori:

```
### [Kategorinamn]
| Kriterium | Betyg (1–5) | Motivering |
|-----------|-------------|------------|
| Asymmetrisk uppsida | X | [1 mening] |
| Tidshorisontmatch | X | [1 mening] |
| Kontrariärt tillfälle | X | [1 mening] |
| Investerbarhet | X | [1 mening] |
| Datatäckning | X | [1 mening] |
| **Viktat totalt** | **X.X** | |
```

Viktat totalt = (Uppsida×0.30) + (Tidshorisont×0.20) + (Kontrariärt×0.25) + (Investerbarhet×0.15) + (Data×0.10)

---

### Steg 4: Ranka och shortlista

Producera viktat totalt för varje kategori. Rekommendera 3–5 för Fas 2b (strukturellt skiftmapping).

För rekommenderade kategorier: skriv 2–3 meningar om varför kategorin klarade sig trots sina bear cases.

För exkluderade kategorier: skriv en mening med primärt exklusionsskäl.

---

### Steg 5: Geografisk täckningsnotering

För varje rekommenderad kategori, flagga explicit:
- Vilka geografier har börsnoterade bolag i detta utrymme
- Vilket MCP täcker dem (SEC EDGAR för USA, Avanza för Norden, manuellt för övriga)
- Kända First North / Spotlight-noterade bolag (markera: "verifiera manuellt på nasdaqomxnordic.com")

---

## Outputformat

Avsluta med en sammanfattningstabell:

| Rank | Kategori | Viktat betyg | Primär tes | Nyckelrisk |
|------|----------|--------------|------------|------------|
| 1 | [namn] | X.X | [en mening] | [en mening] |
| 2 | ... | | | |

Följt av:

**Rekommenderade för Fas 2b:** [lista med 3–5 kategorier]

**Exkluderade (primärt skäl):** [lista med exkluderade + en rad per kategori]

---

## Viktiga påminnelser

- Bear cases kommer FÖRE scoring. Om du frestas att "skora snabbt och sedan lägga till bear cases", motstå detta.
- En kategori som är "det hetaste inom VC just nu" är INTE ett kontrariärt tillfälle. Det är konsensus. Betygsätt därefter.
- "Alla vet att AI kommer vara enormt" är ingen investeringstes. "Denna specifika AI-infrastrukturdelsektor är felprissatt för att X" är det.
- First North och ASX small caps är troligtvis underrepresenterade i träningsdata. Flagga explicit var research-djupet kan vara begränsat.
- Kategorier med uteslutande EU-noterade bolag och svag MCP-täckning ska rankas ned tills ESMA-workaround är etablerad (se SETUP-RECOMMENDATION.md Del 4, punkt 9).
