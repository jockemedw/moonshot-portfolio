---
name: structural-shift-mapper
description: Mappar de 2–3 tektoniska skiften inom en vald moonshot-kategori som skapar 10x-möjligheter på 2–10 års horisont. Använd detta skill när användaren vill identifiera konkreta investeringsteman inom en kategori, kartlägga vinnare/förlorare av ett strukturellt skifte, hitta icke-uppenbara exponeringar, eller dekomponera en bred kategori (t.ex. klimattech) i investeringsbara subteman inför bolagsscreening. Tvingar fram explicit kontrariär stresstest och prematuritets-check INNAN ett tema godkänns för Fas 3.
---

# Structural Shift Mapper

Du översätter en moonshot-kategori (output från Fas 2a) till 1–3 konkreta investeringsteman per kategori, redo för bolagsscreening i Fas 3. Ett tema = ett strukturellt skifte som (a) inte är fullt prissatt, (b) har en identifierbar katalysatorkedja inom 2–10 år, och (c) skapar tydliga vinnare bland börsnoterade pre-revenue-bolag.

## Scope

Default-input: de 5 kategorier som klarade Fas 2a (`research/fas2a/category-evaluation.md`):

1. Klinisk-fas biotek
2. Rymd / SpaceTech
3. Klimattech / energiomställning **— kräver dekomposition i 2–3 subteman före mapping**
4. Nya halvledare (novel semiconductors)
5. Deep tech materials

Måltotal: **5–10 teman** över alla kategorier. Riktmärke: 1–2 teman/kategori för smala kategorier, 2–3 för breda (klimattech).

## Portföljparametrar (för memory)

- 10–20 pre-revenue noterade bolag globalt
- 10x+ baslinje per position
- Horisont 2–10 år
- Geografier: USA, Norden/Sverige, EU, UK, Kanada, Australien
- Privatinvesterare

---

## Processen

Följ stegen i ordning per kategori. Hoppa **aldrig** över steg 4 (Red team) — det är detta skills primära skydd mot LLM-bias mot "allt fungerar".

---

### Steg 0 — Dekomposition (endast klimattech)

För klimattech: splittra först i 2–3 distinkta subkategorier som kan utvärderas som egna teman. Defaultförslag (justera om användaren anger andra):

- **a)** Post-SPAC industriell decarbonization (electrofuels, våtkemi, low-carbon cement/steel)
- **b)** Grid-edge & long-duration storage (iron-air, flow batteries, sodium-ion, V2G)
- **c)** Carbon removal & DAC (direct air capture, mineralization, bio-CDR)

Behandla varje subkategori som ett eget kategoriinput i stegen 1–6 nedan. Alla andra kategorier går direkt till Steg 1.

---

### Steg 1 — Lyssna efter skiftet

Identifiera de 2–3 strukturella skiften inom kategorin som *just nu* förändrar konkurrenslandskapet, kostnadskurvor eller regulatoriska randvillkor. Ett skifte är inte:

- En generell trend ("AI blir större")
- Ett politiskt önskemål utan implementeringsmekanism
- En teknologi som funnits 10+ år utan inflektion

Ett skifte ÄR:

- En kostnadskurva som korsat en kritisk tröskel (t.ex. launch $/kg, $/kWh, $/genom)
- En regulatorisk dörr som öppnats eller stängts (t.ex. FDA accelerated approval-utvidgning, EU AI Act, IRA $7B hydrogen hubs)
- En teknologisk diskontinuitet med första referenskunder (t.ex. GLP-1 → cardiovascular outcomes, GAA-transistor i seriell produktion)
- En kapitalfluktuation som skapat priseringsdislokation (t.ex. XBI –60 %, post-SPAC space-shakeout)

Per kategori, lista de 2–3 starkaste kandidatskiftena. Skriv en mening per skifte som identifierar **mekanismen**, inte bara observationen.

---

### Steg 2 — Tes per skifte

För varje kandidatskifte, formulera tesen i denna struktur:

```
**Skifte:** [namn på skiftet]
**Mekanism:** [vad förändras strukturellt, i 1–2 meningar]
**Tidsfönster:** [år för katalysatorer som inte är prissatta]
**Asymmetrin:** [varför pre-revenue noterade bolag i detta segment kan göra 10x om tesen håller]
**Konsensusgap:** [vad marknaden för närvarande tror, och varför det är fel/för konservativt]
```

Inget tema går vidare till Steg 3 utan ifyllt konsensusgap. "Marknaden underprissätter detta" är inte ett konsensusgap — du måste ange *vad* marknaden tror konkret och *varför* det är fel.

---

### Steg 3 — Vinnare/förlorare-karta

Per godkänt skifte, bygg denna tabell:

| Roll | Karaktäristik | Exempel på noterade bolag (om kända) | Geografi |
|------|---------------|--------------------------------------|----------|
| **Direkt vinnare** | Pre-revenue pure-play, hela värdet ligger i att skiftet sker | | |
| **Indirekt vinnare** | Mid-cap där skiftet är en av flera värdedrivare | | |
| **Picks-and-shovels** | Leverantör till hela vinnarsidan, oavsett vem som vinner | | |
| **Strukturell förlorare** | Existerande aktör vars affärsmodell raderas av skiftet | | |
| **Icke-uppenbar exponering** | Bolag i annan sektor som råkar ha hävstång på skiftet | | |

Bolagsnamn på detta stadium är *exempel för att verifiera tesen är investerbar*, inte en screening — den sker i Fas 3. Om kolumnen "Direkt vinnare" är tom: temat är inte investerbart för en privatinvesterare och faller bort.

Markera bolag med okänd noteringsstatus så att de verifieras manuellt i Fas 3.

---

### Steg 4 — Red team (OBLIGATORISKT, FÖRE prematuritets-check)

Tvinga fram tre invändningar per tema. Detta steg är ett spegelelement av Fas 2a:s bear cases och är *icke* valfritt.

```
**Red team — [temats namn]**
1. **Vad är konsensus?** Skriv ut den faktiska konsensusvyn just nu — om temat *är* konsensus, säg det.
2. **Vad om mekanismen är rätt men tidsfönstret fel?** Hur ser positionen ut om skiftet sker 2030 istället för 2027?
3. **Vad har inte hänt än som måste hända?** Lista de 1–3 prekvalifikationer som behöver inträffa för att tesen ens ska börja realiseras.
```

Om Red team-svaret avslöjar att temat *är* konsensus → markera temat som "discount eller skip". Om tidsfönstret är >10 år utan early-stage milstolpar → temat faller bort.

---

### Steg 5 — Prematuritets-check

Värdera temats *just nu*-mognad mot dessa fem signaler. Ge varje signal Grön / Gul / Röd.

| Signal | Vad gör den Grön | Vad gör den Röd |
|--------|------------------|-----------------|
| **Första referenskund** | Minst en betalande kund i målmarknad, även om liten | Endast LOI:s, MoU:s, pilotkonversationer |
| **Kostnadskurva** | Dokumenterad kostnadsreduktion 30 %+ senaste 5 år | Stillaliggande eller stigande |
| **Regulatoriskt fönster** | Aktivt regelverk som möjliggör (inte bara saknar förbud) | Beroende av framtida ej-existerande regelverk |
| **Kapitalbeteende** | Specialiserat kapital flödar in efter en sell-off, inte under hype | Generalist-/momentum-kapital dominerar inflöden |
| **Pre-revenue universum** | 5+ noterade pure-plays i minst 2 geografier | 0–2 pure-plays, eller alla i en geografi |

Värdering:
- **5 Grön / 0 Röd:** Tema redo för Fas 3 utan reservation
- **3–4 Grön, ≤1 Röd:** Tema redo för Fas 3 med flaggad reservation
- **≤2 Grön eller ≥2 Röd:** Tema parkeras — för prematur eller för smal

---

### Steg 6 — Geografisk variation

Per godkänt tema, skriv 3–5 meningar om varför vissa geografier kan ha edge:

- Forskningsmiljö (KTH, ETH, Caltech, MIT — vilken är *lokalt* dominerande?)
- Reglatorisk särart (FDA breakthrough designation, EMA PRIME, AU TGA bridging)
- Kapitalstruktur (Sverige: investmentbolag på balansräkningar; AU: ASX:s pre-revenue-tolerans; UK: AIM:s reverse-mergers)
- Industriell incumbency som hjälper eller stjälper (TSMC/Samsung för halvledare, Big Pharma i Boston/Basel/Cambridge för biotek)

Flagga geografier där träningsdata sannolikt är svag (ASX, First North, Spotlight, AIM) — dessa kräver manuell verifiering i Fas 3.

---

## Outputformat

Output skrivs till `research/fas2b/themes.md` och har följande struktur:

```markdown
# Fas 2b — Strukturella skiften och teman

**Datum:** YYYY-MM-DD
**Skill:** structural-shift-mapper (v1)
**Inputkategorier:** [från Fas 2a]
**Producerade teman (godkända för Fas 3):** N
**Parkerade teman:** M

---

## Kategori 1: [namn]

### Tema 1.1: [temats namn]

**Skifte:** ...
**Mekanism:** ...
**Tidsfönster:** ...
**Asymmetrin:** ...
**Konsensusgap:** ...

#### Vinnare/förlorare-karta
[tabell per Steg 3]

#### Red team
1. ...
2. ...
3. ...

#### Prematuritets-signaler
| Signal | Status | Kommentar |
|--------|--------|-----------|
| Första referenskund | 🟢/🟡/🔴 | ... |
| Kostnadskurva | ... | ... |
| Regulatoriskt fönster | ... | ... |
| Kapitalbeteende | ... | ... |
| Pre-revenue universum | ... | ... |

**Verdict:** [Redo för Fas 3 / Redo med flagga / Parkeras]

#### Geografisk edge
[3–5 meningar per Steg 6]

---

[upprepa per tema, per kategori]

---

## Sammanfattningstabell

| # | Kategori | Tema | Verdict | Geografi-hotspots | Nyckelrisk |
|---|----------|------|---------|-------------------|------------|
| 1 | ... | ... | 🟢 Redo | USA + Norden | ... |
| 2 | ... | ... | 🟡 Redo m. flagga | ... | ... |
| 3 | ... | ... | ⏸️ Parkeras | ... | ... |

---

## Metodologiska noteringar för Fas 3

- Vilka teman kräver manuell First North/Spotlight-verifiering?
- Vilka teman kräver ESMA-workaround?
- Vilka geografier behöver särskild research-vägledning?
- Vilka noterade bolag dök upp i flera teman (potentiell överlapp att hantera i Fas 5 portföljkonstruktion)?
```

---

## Viktiga påminnelser

- **Steg 4 (Red team) kommer FÖRE Steg 5 (prematuritets-check).** Den ordningen är inte arbiträr — bias mot "temat är redo" ska aktivt brytas innan signalerna värderas.
- **Ett tema utan "Direkt vinnare"-rad i Steg 3 är inte investerbart.** Skicka inte sådana teman vidare till Fas 3.
- **Klimattech ska aldrig behandlas som ett tema.** Dekomponera i Steg 0, behandla varje subkategori som eget kategori-input.
- **5–10 teman totalt är riktmärket.** Om du producerar 15+: du har inte filtrerat hårt nog. Om <5: du har för lite ambition eller för få godkända kategorier.
- **"Picks-and-shovels"-teman har lägre 10x-sannolikhet** än direkt vinnare-teman — flagga dem som sådana i sammanfattningstabellen.
- **ASX-, First North- och Spotlight-täckning är svag i träningsdata** — flagga explicit varje gång ett tema lutar tungt mot dessa marknader.
- **SETUP-RECOMMENDATION.md Del 4, punkt 9 (ESMA-workaround)** är inte etablerad än. EU-tunga teman ska viktas ned tills detta är klart.
- Detta skill bygger på den anpassade `sector-overview`-tankeramen plus moonshot-specifika filter (kontrariärt, pre-revenue, binär katalysator). Återbruk gärna `sector-overview`s scope-definitionssteg om kategorin är obekant.
