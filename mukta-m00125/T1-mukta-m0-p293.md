# mukta-m00125 mukta-m0-p293
*Source: Muktabodha (IAST, CC BY-NC 4.0). Machine-proposed (auto_burn).*

|


```
prompts/mukta/m00125-t1-p297.md
```
---
id: mukta-m00125-t1-p297
type: draft
project: mukta
parent: mukta-m00125
label: p297
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p297. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p297-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 0 blocks.

```
prompts/mukta/m00125-t1-p292.md
```
---
id: mukta-m00125-t1-p292
type: draft
project: mukta
parent: mukta-m00125
label: p292
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p292. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p292-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 2 blocks.

```
prompts/mukta/m00125-t1-p295.md
```
---
id: mukta-m00125-t1-p295
type: draft
project: mukta
parent: mukta-m00125
label: p295
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p295. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p295-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 2 blocks.

```
prompts/mukta/m00125-t1-p291.md
```
---
id: mukta-m00125-t1-p291
type: draft
project: mukta
parent: mukta-m00125
label: p291
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p291. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p291-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 2 blocks.

```
prompts/mukta/m00125-t1-p298.md
```
---
id: mukta-m00125-t1-p298
type: draft
project: mukta
parent: mukta-m00125
label: p298
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p298. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p298-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 1 blocks.

```
prompts/mukta/m00125-t1-p299.md
```
---
id: mukta-m00125-t1-p299
type: draft
project: mukta
parent: mukta-m00125
label: p299
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p299. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p299-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 2 blocks.

```
prompts/mukta/m00125-t1-p290.md
```
---
id: mukta-m00125-t1-p290
type: draft
project: mukta
parent: mukta-m00125
label: p290
language: sa
---

Draft T1 pada-glosses for mukta-m00125 mukta-m0-p290. Gloss EACH labeled verse separately — never merge, never renumber.


FORMAT (exact), per verse:
## mukta-m0-p290-v<N>   (N = the VERSE number given)
[gloss](surface) [gloss](surface) ...   (4+ padas per verse, split compounds with +, byte-exact surfaces; mantras kept as-is)
Lowercase-hyphenated glosses. No commentary. Reply ONLY the 2 blocks.

```
prompts/apertium/apertium-gle-eng-coverage.md
```
---
id: apertium-gle-eng-coverage
type: research
project: apertium
label: "apertium-gle-eng: 0% coverage — Irish→English pair needs dictionary + transfer rules"
language: ga
---

## Problem

apertium-gle-eng (Irish → English) has **0% naive coverage** on the Europarl v7 Irish corpus (1.9M words). The pair was created in GSoC 2017 but never reached functional state.

## What exists

- Monolingual dictionaries: `apertium-gle` (Irish), `apertium-eng` (English) — both exist as separate packages
- Bilingual dictionary: `apertium-gle-eng.gle-eng.dix` — exists but likely sparse
- Transfer rules: `apertium-gle-eng.gle-eng.t1x` — exists but likely minimal
- The pair compiles but produces `*untranslated*` for virtually all input

## What needs to happen

1. **Audit the bilingual dictionary** — how many entries? What's the coverage gap?
2. **Expand bidix** from apertium-gle and apertium-eng monodix entries
3. **Basic transfer rules** for Irish VSO → English SVO word order
4. **Handle Irish mutations** (initial consonant mutations are a core feature)
5. **Test on Europarl** — target 30%+ naive coverage as first milestone

## Context

- Irish is a Goidelic Celtic language, VSO, with initial consonant mutations
- apertium-gle (monolingual) has decent morphological coverage
- apertium-eng has good coverage
- The main work is bidix expansion and transfer rules
- Related: apertium-gle (monolingual Irish) is maintained

## Acceptance criteria

- [ ] Naive coverage > 30% on Europarl gle corpus
- [ ] Basic VSO→SVO transfer working
- [ ] At least 5000 bidix entries

```
prompts/apertium/apertium-ido-coverage.md
```
---
id: apertium-ido-coverage
type: research
project: apertium
label: "apertium-ido: 0% coverage — Ido monodix needs stems"
language: io
---

## Problem

apertium-ido (Ido monolingual) has **0% naive coverage** on the Ido Wikipedia corpus (1.3M words). The analyzer produces no analyses.

## What exists

- `apertium-ido.ido.dix` — monolingual dictionary (check size)
- `apertium-ido.ido.rlx` — constraint grammar
- The package compiles but the dictionary is likely nearly empty

## What needs to happen

1. **Audit the monodix** — how many stems?
2. **Bulk import stems** from Ido Wikipedia frequency list or Ido Wiktionary
3. **Ido morphology is extremely regular** — agglutinative with no irregular verbs:
   - Nouns: -o (sg), -i (pl), -on/-in (acc)
   - Adjectives: -a
   - Verbs: -ar (inf), -as (pres), -is (past), -os (fut), -us (cond), -ez (imp)
   - Adverbs: -e
4. **Target 80%+ coverage** — should be straightforward given regularity

## Context

- Ido is a constructed language (reformed Esperanto), extremely regular
- 1.3M word Wikipedia corpus available
- This is one of the easiest languages to get high coverage for
- Related pairs: apertium-ido-epo (if it exists)

## Acceptance criteria

- [ ] Naive coverage > 70% on Ido Wikipedia
- [ ] All regular morphological paradigms implemented
- [ ] At least 5000 stems in monodix

```
prompts/apertium/apertium-bel-rus-bidix.md
```
---
id: apertium-bel-rus-bidix
type: research
project: apertium
label: "apertium-bel-rus: expand bilingual dictionary (currently 10.8k entries, 83.5% coverage)"
language: be
---

## Problem

apertium-bel-rus (Belarusian ↔ Russian) has 83.5% naive coverage but the bidix has only 10,800 entries. For two closely related East Slavic languages, this should be much higher. Many common words are missing from the bilingual dictionary.

## What needs to happen

1. **Mine translations** from the Belarusian Wikipedia / Russian Wikipedia interwiki links
2. **Use cognate detection** — Belarusian and Russian share enormous vocabulary with predictable correspondences (бел. → рус. patterns)
3. **Import from existing resources**: Glosbe, Wiktionary, PanLex
4. **Focus on high-frequency gaps** — run coverage analysis and target top-1000 uncovered words

## Context

- Both monolingual dictionaries are large (bel: 50k+ stems, rus: 60k+ stems)
- The languages are mutually intelligible to a large degree
- Transfer rules exist and work
- This is primarily a bidix expansion task, not a structural one

## Acceptance criteria

- [ ] Bidix expanded to 20k+ entries
- [ ] Naive coverage > 90%
- [ ] No regression in existing transfer rules

```
prompts/apertium/apertium-hbs-slv-bidix.md
```
---
id: apertium-hbs-slv-bidix
type: research
project: apertium
label: "apertium-hbs-slv: expand bidix (9.9k entries, 83.4% coverage) — South Slavic pair"
language: sh
---

## Problem

apertium-hbs-slv (Serbo-Croatian ↔ Slovenian) has 83.4% naive coverage with only 9,900 bidix entries. Both are South Slavic languages with significant shared vocabulary.

## What needs to happen

1. **Cognate mining** — Serbo-Croatian and Slovenian share many cognates with regular phonological correspondences
2. **Wikipedia interwiki mining** — both have large Wikipedias
3. **Wiktionary/Glosbe extraction** for common vocabulary
4. **Target top uncovered frequency words** from the Europarl/SETimes corpora

## Context

- apertium-hbs (Serbo-Croatian) is a well-maintained monolingual package
- apertium-slv (Slovenian) is also well-maintained
- Transfer rules handle the major structural differences (case system differences, etc.)
- 83.4% is decent but 90%+ is achievable with bidix work alone

## Acceptance criteria

- [ ] Bidix expanded to 18k+ entries
- [ ] Naive coverage > 90%

```
prompts/apertium/apertium-swe-dan-danish-diacritics.md
```
---
id: apertium-swe-dan-danish-diacritics
type: research
project: apertium
label: "apertium-swe-dan: Danish-side missing diacritics (afgørende→afgorende, én→en) — 20+ wrong-form entries"
language: da
---

## Problem

The Danish side of the swe-dan bidix contains systematic diacritic omissions — words that should have Danish diacritics (ø, é, á) are stored in ASCII-only form. This means the generator produces wrong Danish output.

## Examples found

| Bidix entry (Danish side) | Should be | Swedish side |
|---|---|---|
| `afgorende` | `afgørende` | `avgörande` |
| `en` (numeral) | `én` | `en` |
| `foregaende` | `foregående` | `föregående` |
| `ligesa` | `ligeså` | `likaså` |
| `nar` | `når` | `när` |
| `ogsa` | `også` | `också` |
| `sarskilt` | `særskilt` | `särskilt` |
| `forsta` | `forstå` | `förstå` |
| `forstar` | `forstår` | `förstår` |
| `mal` (goal) | `mål` | `mål` |
| `pagaende` | `pågående` | `pågående` |
| `sporgsmal` | `spørgsmål` | `fråga` |
| `sprgsmal` | `spørgsmål` | `frågor` |
| `igangvaerende` | `igangværende` | `pågående` |
| `vaere` | `være` | `vara` |
| `vaerd` | `værd` | `värd` |
| `laengere` | `længere` | `längre` |
| `naeste` | `næste` | `nästa` |
| `naermere` | `nærmere` | `närmare` |
| `faerre` | `færre` | `färre` |

## What needs to happen

1. **Systematic scan**: grep the bidix for Danish-side entries missing ø/æ/å/é where the Swedish side has ö/ä/å/é — these are almost certainly missing diacritics
2. **Cross-reference** with `apertium-dan` monodix to confirm the correct Danish form
3. **Fix entries** — update the Danish side (lm) to use correct diacritics
4. **Check the Swedish→Danish direction** also generates correctly after fix

## Context

- This is in `apertium-swe-dan/apertium-swe-dan.swe-dan.dix`
- The Danish monodix (`apertium-dan`) has the correct forms — the bidix just wasn't updated
- Some entries may have been added before Danish diacritics were properly handled in the pipeline
- Related: Norwegian side may have similar issues (bokmål uses ø/æ/å too)

## Acceptance criteria

- [ ] All Danish-side entries with missing diacritics identified and fixed
- [ ] `echo "avgörande" | apertium swe-dan` produces `afgørende` (not `afgorende`)
- [ ] No regressions in existing tests

```
prompts/apertium/apertium-deu-swe-compound-nn.md
```
---
id: apertium-deu-swe-compound-nn
type: research
project: apertium
label: "apertium-deu-swe: German compound NN analysis fails for common compounds (Menschenrechte, Welthandelsorganisation)"
language: de
---

## Problem

German compound nouns that aren't in the monodix fail analysis entirely, producing `*compound`. This is the #1 source of untranslated words in deu-swe translation.

## Examples

| German | Expected analysis | Current output |
|---|---|---|
| `Menschenrechte` | `Mensch<n>+Recht<n><pl>` | `*Menschenrechte` |
| `Welthandelsorganisation` | `Welt<n>+Handel<n>+Organisation<n>` | `*Welthandelsorganisation` |
| `Grundrechte` | `Grund<n>+Recht<n><pl>` | `*Grundrechte` |
| `Entwicklungsländer` | `Entwicklung<n>+Land<n><pl>` | `*Entwicklungsländer` |
| `Todesstrafe` | `Tod<n>+Strafe<n>` | `*Todesstrafe` |
| `Jahresbericht` | `Jahr<n>+Bericht<n>` | `*Jahresbericht` |

## What needs to happen

1. **Check apertium-deu compound analysis** — does the German monodix have compound rules (LRLMS)? 
2. **If compound rules exist but are limited** — expand the compound boundary patterns
3. **If no compound rules** — add basic NN compound analysis (noun + noun, with optional linking elements -s-, -en-, -n-, -e-, -er-)
4. **Test on Europarl** — compounds are ~15% of unknown words in German political text

## Context

- apertium-deu has `apertium-deu.deu.dix` with ~50k stems
- German compounds are productive and infinite — you can't list them all
- The CG (`apertium-deu.deu.rlx`) may need compound-aware rules
- This affects all pairs using apertium-deu: deu-swe, deu-dan, deu-nld, etc.

## Acceptance criteria

- [ ] `Menschenrechte` analyzes as compound (not `*`)
- [ ] `Welthandelsorganisation` analyzes as compound
- [ ] No regressions in deu-swe testvoc
- [ ] Coverage improvement measurable on Europarl deu corpus

```
prompts/apertium/apertium-hin-urd-coverage.md
```
---
id: apertium-hin-urd-coverage
type: research
project: apertium
label: "apertium-hin-urd: 0% coverage — Hindi↔Urdu pair non-functional despite shared grammar"
language: hi
---

## Problem

apertium-hin-urd has **0% naive coverage** in both directions. Hindi and Urdu are the same language (Hindustani) written in different scripts (Devanagari vs Arabic/Nastaliq) with some vocabulary differences. This should be one of the easiest pairs to get working.

## What exists

- `apertium-hin` — Hindi monolingual (has dictionary, morphology)
- `apertium-urd` — Urdu monolingual (has dictionary, morphology)
- `apertium-hin-urd` — bilingual pair with bidix and transfer

## What needs to happen

1. **Diagnose why 0%** — is it a compilation issue? Missing modes? Empty bidix?
2. **Script transliteration** is the core task — Devanagari ↔ Arabic script mapping
3. **Bidix** should mostly be 1:1 mappings (same words, different scripts) plus vocabulary divergences (Hindi tatsam vs Urdu Persian/Arabic loans)
4. **Transfer** is minimal — same grammar, just script + some lexical substitution

## Context

- Hindi and Urdu share grammar almost completely
- The main differences are: script, formal vocabulary (Sanskrit vs Persian/Arabic origin), some politeness markers
- apertium-hin and apertium-urd monodix both exist
- This pair was started but never completed

## Acceptance criteria

- [ ] Basic transliteration working (Devanagari → Arabic script)
- [ ] Naive coverage > 50% on Hindi Wikipedia sample
- [ ] Round-trip preserves meaning for common sentences

```
prompts/lt-2026/lt-2026-06-03-translate-gemma-27b.md
```
---
id: lt-2026-06-03-translate-gemma-27b
type: research
project: lt-2026
label: "Translate all 5 LT-2026 papers to English via gemma-3-27b-it (local, free)"
---

## Problem

The 5 LT-2026 papers are in Lithuanian. The conference may want English versions, and the English versions are needed for the Apertium wiki / international audience.

## What needs to happen

1. **Extract text** from each .docx (pandoc or python-docx)
2. **Translate** each paper via `gemma-3-27b-it` on local GPU (port 8085, already running)
3. **Review pass** — check technical terminology (Apertium terms should stay in English/Latin, not be translated)
4. **Output** as markdown in `lt-2026/en/` directory

## Papers

1. `Straipsnis_Apertium_2026.docx` — "Apertium in 2026: Rule-Based MT in the Age of LLMs"
2. `Straipsnis_LLM_MTE.docx` — "LLM for MT Evaluation: Opportunity or Threat?"
3. `Straipsnis_Anthropic.docx` — "Anthropic: When AI Company Becomes a National Security Threat"
4. `Straipsnis_Wikipedia.docx` — "Wikipedia in the Age of LLMs"
5. `Straipsnis_Claude_Code.docx` — "Claude Code: When AI Becomes a Programmer"

## Context

- gemma-3-27b-it is free (local GPU), good at Lithuanian↔English
- Technical terms to preserve: Apertium, RBMT, NMT, LLM, CG, FST, HFST, BLEU, chrF, WMT, FLORES
- Keep the academic tone
- ~6-8 pages per paper = ~3000-4000 words each

## Acceptance criteria

- [ ] All 5 papers translated to English
- [ ] Technical terminology preserved correctly
- [ ] Markdown output in lt-2026/en/
- [ ] No hallucinated content (translation only, no additions)

```
prompts/lt-2026/lt-2026-06-03-translate-gpt54.md
```
---
id: lt-2026-06-03-translate-gpt54
type: research
project: lt-2026
label: "Translate all 5 LT-2026 papers to English via GPT-5.4 (API, paid)"
---

## Problem

Same as lt-2026-06-03-translate-gemma-27b but using GPT-5.4 via API for higher quality. Compare the two translations.

## What needs to happen

1. **Extract text** from each .docx
2. **Translate** via GPT-5.4 API (OpenAI)
3. **Compare** with gemma-3-27b-it translation — note differences in terminology, fluency, accuracy
4. **Output** as markdown in `lt-2026/en-gpt54/` directory

## Papers

Same 5 papers as the gemma task.

## Context

- GPT-5.4 is the best available model for Lithuanian↔English
- This translation serves as the "reference quality" to compare gemma-27b against
- The comparison itself is useful data for the "LLM for MTE" paper
- Cost: ~$2-5 for all 5 papers

## Acceptance criteria

- [ ] All 5 papers translated to English
- [ ] Output in lt-2026/en-gpt54/
- [ ] Brief comparison notes vs gemma-27b translation (which terms differ, which reads better)

```
prompts/lt-2026/lt-2026-06-03-wikipedia-lt-update.md
```
---
id: lt-2026-06-03-wikipedia-lt-update
type: research
project: lt-2026
label: "Update Lithuanian Wikipedia articles: Dirbtinis intelektas, Didysis kalbos modelis, Anthropic"
language: lt
---

## Problem

Lithuanian Wikipedia articles on AI topics are outdated. The "Dirbtinis intelektas" article was last meaningfully updated years ago and doesn't cover LLMs, ChatGPT, Claude, Gemini, or the 2023-2026 AI boom. "Didysis kalbos modelis" may not exist or be a stub.

## What needs to happen

### 1. Dirbtinis intelektas (Artificial Intelligence)
- Add section on didieji kalbos modeliai (LLMs)
- Add section on generatyvinis DI (generative AI) — ChatGPT, Claude, Gemini, DALL-E
- Update history section with 2022-2026 developments
- Add section on DI saugumas ir reguliavimas (AI safety, EU AI Act)
- Add references to recent sources

### 2. Didysis kalbos modelis (Large Language Model)
- Create or substantially expand
- Cover: architecture (transformer), training, fine-tuning, RLHF
- Key models: GPT-4, Claude, Gemini, Llama, DeepSeek
- Applications: translation, code generation, summarization
- Limitations: hallucinations, bias, energy consumption
- Lithuanian context: LLM support for Lithuanian language

### 3. Anthropic
- Create article if missing
- Cover: founding (Dario/Daniela Amodei), Claude, Constitutional AI
- Pentagon dispute (2026) — relevant and current
- $200M DoD contract, supply chain risk designation, lawsuit

## Context

- Write in Lithuanian
- Follow Wikipedia style (NPOV, citations needed)
- Use the LT-2026 paper "Straipsnis_Wikipedia.docx" as source material
- Use the LT-2026 paper "Straipsnis_Anthropic.docx" for Anthropic article
- Target: publishable drafts that can be submitted to lt.wikipedia.org

## Acceptance criteria

- [ ] Draft text for all 3 articles in `lt-2026/wikipedia/`
- [ ] Each article has proper sections, references, wikilinks
- [ ] Lithuanian language, NPOV tone
- [ ] Anthropic article covers Pentagon dispute through May 2026

```
prompts/aldar/aldar-kalmyk-grammar.md
```
---
id: aldar-kalmyk-grammar
type: research
project: aldar
label: "Kalmyk (xal) grammar sketch for MT — Oirat Mongolic, Cyrillic, Russia"
language: xal
---

## Problem

No grammar sketch exists for Kalmyk (хальмг келн, xal) in the context of machine translation. Kalmyk is the only Mongolic language spoken in Europe (Kalmykia, Russian Federation). It's Oirat Mongolic, closely related to Mongolian (khk) but with distinct phonology and some grammatical differences.

## What needs to happen

Write a grammar sketch covering:

1. **Phonology** — vowel harmony (Oirat-specific), consonant inventory, Cyrillic orthography
2. **Morphology** — agglutinative, suffix chains. Case system (nominative, genitive, dative, accusative, ablative, instrumental, comitative, directive). Verbal morphology (converbs, participles, finite forms)
3. **Syntax** — SOV, postpositions, relative clauses (participial)
4. **Differences from Khalkha Mongolian** — what makes Kalmyk distinct (vowel system, some case forms, Russian loanwords)
5. **Existing resources** — dictionaries, corpora, any NLP tools
6. **Apertium feasibility** — what would an apertium-xal monodix need? How close is it to apertium-khk?

## Context

- ~80,000 speakers in Kalmykia
- ISO 639-3: xal
- Script: Cyrillic (Kalmyk alphabet has additional letters: ә, һ, җ, ң, ө, ү)
- Related to: Mongolian (khk), Buryat (bua), Tuvan (tyv) — all Mongolic
- apertium-khk exists (Mongolian) — could serve as starting point
- Kalmyk Wikipedia exists (xal.wikipedia.org, ~2000 articles)
- University of Helsinki has some Kalmyk NLP resources

## Acceptance criteria

- [ ] Grammar sketch in markdown, 2-4 pages
- [ ] Covers morphology sufficiently to start a monodix
- [ ] Lists concrete differences from Khalkha Mongolian
- [ ] Identifies existing digital resources (corpora, dictionaries)

```
prompts/aldar/aldar-tuvan-grammar.md
```
---
id: aldar-tuvan-grammar
type: research
project: aldar
label: "Tuvan (tyv) grammar sketch for MT — Turkic, Cyrillic, Russia/Mongolia"
language: tyv
---

## Problem

No grammar sketch exists for Tuvan (тыва дыл, tyv) in the context of machine translation. Tuvan is a Turkic language spoken in Tuva Republic (Russia) and northern Mongolia.

## What needs to happen

Write a grammar sketch covering:

1. **Phonology** — vowel harmony (backness + rounding), pharyngealization, Cyrillic orthography
2. **Morphology** — agglutinative Turkic. Case system (7 cases). Verbal morphology (tense/aspect/mood, converbs, participles, evidentiality)
3. **Syntax** — SOV, postpositions, participial relative clauses
4. **Differences from other Turkic** — what makes Tuvan distinct from Turkish/Kazakh (pharyngealization, Mongolic loanwords, some unique suffixes)
5. **Existing resources** — dictionaries, corpora, NLP tools
6. **Apertium feasibility** — relationship to apertium-kaz, apertium-tat, apertium-tyv (if exists)

## Context

- ~280,000 speakers in Tuva Republic
- ISO 639-3: tyv
- Script: Cyrillic (Tuvan alphabet: ө, ү, ң)
- Turkic family, Siberian branch — closest to Tofa, Soyot
- apertium-tyv exists but may be minimal
- Tuvan Wikipedia exists (tyv.wikipedia.org, ~3000 articles)
- Strong Russian influence in modern vocabulary

## Acceptance criteria

- [ ] Grammar sketch in markdown, 2-4 pages
- [ ] Covers morphology sufficiently to start/improve a monodix
- [ ] Lists concrete differences from Kazakh/Turkish
- [ ] Identifies existing digital resources

```
prompts/aldar/aldar-buryat-grammar.md
```
---
id: aldar-buryat-grammar
type: research
project: aldar
label: "Buryat (bua/bxr) grammar sketch for MT — Mongolic, Cyrillic, Russia/Mongolia/China"
language: bua
---

## Problem

No grammar sketch exists for Buryat (буряад хэлэн, bua) in the context of machine translation. Buryat is a Mongolic language spoken around Lake Baikal (Russia), northern Mongolia, and Inner Mongolia (China).

## What needs to happen

Write a grammar sketch covering:

1. **Phonology** — vowel harmony, consonant inventory, Cyrillic orthography (Russia) vs Mongolian script (China/Inner Mongolia)
2. **Morphology** — agglutinative Mongolic. Case system, verbal morphology (converbs, participles, finite forms)
3. **Syntax** — SOV, postpositions, participial relative clauses
4. **Dialects** — Russia Buryat (bxr) vs China Buryat (bxu) vs Mongolia Buryat (bxm) — which to target?
5. **Differences from Khalkha Mongolian** — phonological and morphological differences
6. **Existing resources** — dictionaries, corpora, NLP tools
7. **Apertium feasibility** — relationship to apertium-khk, apertium-bua (if exists)

## Context

- ~400,000 speakers total (Russia: ~300k, Mongolia: ~45k, China: ~65k)
- ISO 639-3: bua (macrolanguage), bxr (Russia), bxu (China), bxm (Mongolia)
- Script: Cyrillic in Russia, traditional Mongolian script in China
- Mongolic family — close to Khalkha Mongolian
- apertium-bua may exist in incubator
- Buryat Wikipedia exists (bxr.wikipedia.org, ~3000 articles)

## Acceptance criteria

- [ ] Grammar sketch in markdown, 2-4 pages
- [ ] Covers morphology sufficiently to start a monodix
- [ ] Identifies which dialect/script to target first
- [ ] Lists existing digital resources

```
prompts/ud/ud-sma-smajd-lemma-fixes.md
```
---
id: ud-sma-smajd-lemma-fixes
type: research
project: ud
label: "UD_South_Sami-SMAJD: fix lemma inconsistencies (proper noun lemmatization, compound splits)"
language: sma
---

## Problem

UD_South_Sami-SMAJD has lemma inconsistencies that hurt evaluation scores and downstream NLP. The main issues are inconsistent proper noun lemmatization and compound word handling.

## What needs to happen

1. **Audit lemmas** in `sma_smajd-ud-test.conllu` for:
   - Proper nouns that should be lemmatized to nominative singular but aren't
   - Compound nouns split inconsistently across sentences
   - Verbs with inconsistent lemma forms (e.g., negation verb forms)
2. **Fix systematically** — same lemma for same lexeme everywhere
3. **Validate** with `validate.py --lang sma`

## Context

- Treebank: `UD_South_Sami-SMAJD` (small, ~100 sentences)
- South Sami (sma) is a Uralic language, closely related to North Sami (sme)
- The treebank was converted from other formats — conversion artifacts likely remain
- Giellatekno has South Sami FST (`lang-sma`) that can help verify lemmas

## Acceptance criteria

- [ ] Zero lemma inconsistencies for proper nouns
- [ ] `validate.py --lang sma` passes at level 2
- [ ] Changes documented in commit message

```
prompts/ud/ud-kpv-lattice-feats.md
```
---
id: ud-kpv-lattice-feats
type: research
project: ud
label: "UD_Komi_Zyrian-Lattice: add missing FEATS (Case, Number, VerbForm) — 60% of tokens lack features"
language: kpv
---

## Problem

UD_Komi_Zyrian-Lattice has very sparse morphological features. ~60% of tokens have `_` for FEATS, making the treebank nearly useless for morphological evaluation.

## What needs to happen

1. **Run Giellatekno's Komi FST** (`lang-kpv`) on the treebank text to get morphological analyses
2. **Map FST tags to UD FEATS** (Case, Number, Person, Tense, VerbForm, etc.)
3. **Apply to conllu** — fill in FEATS where currently empty
4. **Manual spot-check** — verify 50 random tokens

## Context

- Treebank: `UD_Komi_Zyrian-Lattice`
- Komi-Zyrian (kpv) is a Uralic/Permic language
- Giellatekno has a mature `lang-kpv` FST with good coverage
- The Lattice treebank was auto-converted — features were likely lost in conversion
- UD Komi-Permyak (koi) treebanks can serve as reference for tag mapping

## Acceptance criteria

- [ ] FEATS coverage > 80% for content words (NOUN, VERB, ADJ, PRON)
- [ ] `validate.py --lang kpv` passes
- [ ] Spot-check of 50 tokens shows > 90% accuracy

```
Repo Info:
- Name: apertium
- Owner: komapc
---
prompts/ud/ud-krl-kkpp-pos-review.md
```
---
id: ud-krl-kkpp-pos-review
type: research
project: ud
label: "UD_Karelian-KKPP: review POS tags for function words (PART vs ADV vs CCONJ confusion)"
language: krl
---

## Problem

UD_Karelian-KKPP has inconsistent POS tagging for function words. Particles, adverbs, and conjunctions are frequently confused, especially for words that can serve multiple functions.

## What needs to happen

1. **Extract all PART, ADV, CCONJ, SCONJ tokens** with their contexts
2. **Identify inconsistencies** — same lemma tagged differently in similar contexts
3. **Fix** based on UD guidelines for Uralic languages
4. **Cross-reference** with UD_Finnish-TDT decisions for cognate words

## Context

- Treebank: `UD_Karelian-KKPP` (Karelian, Uralic)
- Karelian is close to Finnish — Finnish UD guidelines apply
- Common confusion: `jo` (already/still — ADV), `ei` (negation — AUX in Finnish UD), `että` (that — SCONJ)
- The KKPP treebank is small (~2000 tokens)

## Acceptance criteria

- [ ] No same-lemma-different-POS inconsistencies without documented justification
- [ ] `validate.py --lang krl` passes
- [ ] Decision log for ambiguous cases

```
prompts/ud/ud-liv-cairo-lemma-audit.md
```
---
id: ud-liv-cairo-lemma-audit
type: research
project: ud
label: "UD_Livvi-Cairo: audit lemmas against Giellatekno lang-olo FST"
language: olo
---

## Problem

UD_Livvi-Cairo (Livvi-Karelian / Olonets Karelian) lemmas need verification against the Giellatekno `lang-olo` morphological analyzer. Livvi has complex consonant gradation and vowel harmony that make manual lemmatization error-prone.

## What needs to happen

1. **Run `lang-olo` FST** on all tokens in the treebank
2. **Compare FST lemma output** with treebank lemmas
3. **Flag mismatches** — categorize as FST error vs treebank error vs ambiguous
4. **Fix treebank lemmas** where FST is clearly correct
5. **Report FST issues** upstream to Giellatekno if found

## Context

- Treebank: `UD_Livvi-Cairo` (small, Cairo Cicling corpus)
- Livvi-Karelian (olo) is a Uralic/Finnic language
- Giellatekno `lang-olo` has decent coverage
- Consonant gradation (astevaihtelu) means surface forms differ significantly from lemmas
- Related: UD_Karelian-KKPP has similar issues

## Acceptance criteria

- [ ] All lemmas verified against FST
- [ ] Mismatches resolved or documented
- [ ] `validate.py --lang olo` passes

```
prompts/ud/ud-mdf-jr-feats-harmonize.md
```
---
id: ud-mdf-jr-feats-harmonize
type: research
project: ud
label: "UD_Moksha-JR: harmonize FEATS with UD_Erzya-JR (same annotation scheme, divergent conventions)"
language: mdf
---

## Problem

UD_Moksha-JR and UD_Erzya-JR are sister treebanks (both Mordvinic, same annotator team) but have diverged in FEATS conventions. The same grammatical categories are encoded differently.

## What needs to happen

1. **Diff FEATS inventories** between mdf_jr and myv_jr
2. **Identify divergences** — same feature different name, same name different usage
3. **Align to UD v2 guidelines** — pick the correct convention
4. **Apply fixes to both** treebanks for consistency
5. **Document decisions** in both README files

## Context

- Treebanks: `UD_Moksha-JR`, `UD_Erzya-JR`
- Both Mordvinic languages (Uralic), mutually partially intelligible
- Same annotation team (Jack Rueter et al.)
- Common divergences: Definite=Def vs Definite=Ind naming, case names, verb form features
- UD_Moksha-JR is the smaller one — fix it to match Erzya conventions where Erzya is correct

## Acceptance criteria

- [ ] FEATS inventory aligned between mdf and myv treebanks
- [ ] Both pass `validate.py` at level 2
- [ ] Divergences documented in README

```
prompts/wiktionary/wikt-sv-en-remaining.md
```
---
id: wikt-sv-en-remaining
type: research
project: wiktionary
label: "Swedish→English: extract remaining 2.8k entries (adjectives, adverbs, verbs, phrases)"
language: sv
---

## Problem

Swedish→English extraction has 2,200 entries imported but ~2,800 remaining. The gap is mostly adjectives, adverbs, verbs, and multi-word phrases that the current extractor doesn't handle.

## What needs to happen

1. **Check what's missing** — run the extractor and diff against already-imported entries
2. **Fix extractor** for Swedish adjective forms (en/ett/plural/definite), verb conjugation tables, adverb entries
3. **Handle Swedish-specific patterns**: compound words, particle verbs (ta av, gå ut), reflexive verbs
4. **Import** the new entries

## Context

- Extractor: `wikt/translations_sv_en.py` (or similar)
- 2,200 already in DB
- Swedish wiktionary has good coverage
- Focus on frequency — top 1000 missing words by corpus frequency first

## Acceptance criteria

- [ ] 4,000+ total sv→en entries in DB
- [ ] Adjectives and common verbs covered
- [ ] No duplicate entries

```
prompts/wiktionary/wikt-ru-en-verbs.md
```
---
id: wikt-ru-en-verbs
type: research
project: wiktionary
label: "Russian→English: extract verb translations (0 verbs currently, 1.5k nouns only)"
language: ru
---

## Problem

Russian→English has 1,500 noun entries but **zero verbs**. Russian verbs are complex (aspect pairs, conjugation classes) but the wiktionary data is there.

## What needs to happen

1. **Fix the Russian extractor** to handle verb sections in enwiktionary's Russian entries
2. **Extract aspect pairs** — Russian verbs come in imperfective/perfective pairs (делать/сделать)
3. **Map to English** — one Russian aspect pair often maps to one English verb
4. **Handle reflexive verbs** (-ся/-сь)

## Context

- Extractor: `wikt/translations_ru_en.py`
- 1,500 nouns already imported
- Russian verb entries in enwiktionary follow a standard format
- Priority: top 500 most frequent Russian verbs

## Acceptance criteria

- [ ] 500+ Russian verb entries extracted
- [ ] Aspect pairs linked where available
- [ ] Imported to DB

```
prompts/wiktionary/wikt-de-en-nouns.md
```
---
id: wikt-de-en-nouns
type: research
project: wiktionary
label: "German→English: extract noun translations (currently 0, only verbs/adjectives extracted)"
language: de
---

## Problem

The German→English wiktionary extraction has 0 noun entries. Verbs and adjectives were extracted but nouns were skipped due to a parser issue with German noun table format.

## What needs to happen

1. **Debug the extractor** — `wikt/translations_de_en.py` or equivalent, find why nouns are skipped
2. **Fix the parser** for German noun entries (they have gender/plural info that may confuse the extractor)
3. **Run extraction** and import to DB
4. **Verify** — spot-check 50 entries for correctness

## Context

- The wiktionary extraction pipeline is in `wikt/`
- German nouns in enwiktionary have `{{de-noun|...}}` templates
- Other POS (verbs, adj) already work — 1,800 entries total
- Target: 5,000+ noun entries

## Acceptance criteria

- [ ] 3,000+ German noun translations extracted
- [ ] Gender information preserved where available
- [ ] No garbage entries (spot-check 50)

```
prompts/wiktionary/wikt-nl-en-expansion.md
```
---
id: wikt-nl-en-expansion
type: research
project: wiktionary
label: "Dutch→English: expand from 1.1k to 5k+ entries"
language: nl
---

## Problem

Dutch→English has only 1,100 entries. Dutch is well-covered in enwiktionary — the extractor is likely too conservative.

## What needs to happen

1. **Review extractor** — is it skipping valid entries due to format issues?
2. **Lower the confidence threshold** if applicable
3. **Add missing POS types** — check which POS categories are underrepresented
4. **Run and import**

## Context

- 1,100 entries currently
- Dutch is closely related to German — similar wiktionary template structure
- The German extractor fixes (wikt-de-en-nouns task) may be applicable here too

## Acceptance criteria

- [ ] 4,000+ Dutch→English entries
- [ ] All major POS covered (nouns, verbs, adjectives, adverbs)

```
prompts/wiktionary/wikt-fr-en-expansion.md
```
---
id: wikt-fr-en-expansion
type: research
project: wiktionary
label: "French→English: expand from 1.8k to 5k+ entries"
language: fr
---

## Problem

French→English has only 1,800 entries. French is one of the best-covered languages in enwiktionary — the extractor is leaving most entries on the table.

## What needs to happen

1. **Audit the extractor** — what's being skipped? Likely: entries with complex templates, multi-sense entries, entries with only example sentences
2. **Improve parsing** of `{{trans-top}}` / `{{trans-bottom}}` templates
3. **Handle French-specific patterns**: elision (l'homme), reflexive verbs (se laver), compound tenses
4. **Bulk import**

## Context

- 1,800 entries currently in DB
- French enwiktionary entries are well-structured
- Target: 5,000+ covering common vocabulary

## Acceptance criteria

- [ ] 5,000+ French→English entries
- [ ] Common verbs, nouns, adjectives all covered
- [ ] No HTML/template garbage in glosses

```
docs/README.md
```
# Apertium Documentation

This directory contains documentation for the Apertium project.

## Structure

- **[guides/](guides/)** - User guides and tutorials
  - [Getting Started](guides/getting-started.md) - Quick start guide for new users
  - [Development Guide](guides/development.md) - Guide for contributors and developers

- **[api/](api/)** - API documentation
  - [API Reference](api/reference.md) - Complete API reference

- **[architecture/](architecture/)** - Architecture and design documents
  - [System Architecture](architecture/overview.md) - High-level system architecture

## Quick Links

- [Main README](../README.md) - Project overview
- [Contributing Guidelines](../CONTRIBUTING.md) - How to contribute
- [Issue Tracker](https://github.com/apertium/apertium/issues) - Report bugs or request features

## Contributing to Documentation

Documentation improvements are always welcome! Please see the [Contributing Guidelines](../CONTRIBUTING.md) for details on how to submit documentation changes.

```
docs/architecture/overview.md
```
# Apertium Architecture Overview

This document provides a high-level overview of the Apertium machine translation platform architecture.

## System Architecture

Apertium follows a modular, pipeline-based architecture for machine translation.

```
Input Text
    ↓
[Deformatter]
    ↓
[Morphological Analyser]
    ↓
[Part-of-Speech Tagger]
    ↓
[Lexical Transfer]
    ↓
[Structural Transfer]
    ↓
[Morphological Generator]
    ↓
[Post-generator]
    ↓
[Reformatter]
    ↓
Output Text
```

## Core Components

### 1. lttoolbox (Lexical Toolbox)

The foundation of Apertium, providing:

- **Finite-state transducers** for morphological analysis and generation
- **Dictionary compilation** from XML to binary format
- **Pattern matching** for lexical processing

**Key classes:**
- `FSTProcessor` - Processes finite-state transducers
- `Alphabet` - Manages symbol alphabets
- `Transducer` - Represents finite-state transducers

### 2. apertium (Core Engine)

The main translation engine that orchestrates the pipeline:

- **Pipeline management** - Coordinates the translation process
- **Module loading** - Dynamically loads language pairs
- **Format handling** - Supports multiple input/output formats

**Key classes:**
- `Transfer` - Handles structural transfer
- `Tagger` - Part-of-speech tagging
- `Interchunk` - Inter-chunk transfer operations
- `Postchunk` - Post-chunk transfer operations

### 3. Language Data

Each language pair consists of:

- **Monolingual dictionaries** (`.dix` files)
  - Morphological analysis rules
  - Morphological generation rules
  
- **Bilingual dictionaries** (`.dix` files)
  - Translation correspondences
  - Lexical mappings

- **Transfer rules** (`.t*x` files)
  - Structural transformations
  - Grammar rules
  - Word reordering

## Data Flow

### 1. Analysis Phase

```
Surface Form → Morphemes + Tags
"houses" → "house<n><pl>"
```

The morphological analyser:
- Segments words into morphemes
- Identifies lemma and grammatical tags
- Handles ambiguous analyses

### 2. Disambiguation Phase

```
Ambiguous Analysis → Single Analysis
"house<n><sg>/house<vblex><pres>" → "house<n><sg>"
```

The POS tagger:
- Uses statistical models or constraint grammar
- Selects most likely analysis based on context
- Resolves morphological ambiguity

### 3. Transfer Phase

```
Source Structure → Target Structure
"the<det> house<n><sg>" → "la<det> casa<n><f><sg>"
```

Transfer modules:
- **Lexical transfer**: Word-to-word translation
- **Structural transfer**: Grammar transformations
- **Chunking**: Groups words into translation units

### 4. Generation Phase

```
Lemma + Tags → Surface Form
"casa<n><f><pl>" → "casas"
```

The morphological generator:
- Produces target language surface forms
- Applies morphological rules
- Handles irregular forms

## Module Communication

Modules communicate through:

1. **Text streams** - Standard input/output
2. **Stateful processing** - Maintains context between words
3. **Format markers** - Preserves formatting information

## File Formats

### Dictionary Format (.dix)

XML-based format for linguistic data:

```xml
<dictionary>
  <alphabet>...</alphabet>
  <sdefs>...</sdefs>
  <pardefs>...</pardefs>
  <section>...</section>
</dictionary>
```

### Transfer Format (.t1x, .t2x, .t3x)

XML-based format for transfer rules:

```xml
<transfer>
  <section-def-cats>...</section-def-cats>
  <section-def-attrs>...</section-def-attrs>
  <section-rules>...</section-rules>
</transfer>
```

### Compiled Formats

- `.bin` - Compiled dictionaries
- `.prob` - Statistical tagger models
- `.rlx.bin` - Compiled constraint grammar

## Extensibility

### Adding New Language Pairs

1. Create monolingual dictionaries
2. Create bilingual dictionary
3. Write transfer rules
4. Compile and test

### Adding New Modules

Modules can be added to the pipeline:
- Implement standard input/output interface
- Follow stream format conventions
- Register in modes.xml

## Performance Considerations

### Optimization Strategies

1. **Finite-state compilation** - Pre-compile dictionaries
2. **Lazy evaluation** - Process on-demand
3. **Streaming** - No need to load entire text
4. **Caching** - Reuse compiled data

### Scalability

- **Parallelization** - Process multiple sentences concurrently
- **Distributed processing** - Run modules on different machines
- **Memory efficiency** - Stream-based processing

## Quality Assurance

### Testing Levels

1. **Unit tests** - Individual module testing
2. **Integration tests** - Pipeline testing
3. **Regression tests** - Quality monitoring
4. **Coverage tests** - Dictionary completeness

## Future Directions

- Neural hybrid approaches
- Improved disambiguation
- Better handling of idioms
- Enhanced multiword expressions

## References

- [Lttoolbox Documentation](https://wiki.apertium.org/wiki/Lttoolbox)
- [Transfer System](https://wiki.apertium.org/wiki/Transfer)
- [Tagger Documentation](https://wiki.apertium.org/wiki/Tagger)

```
docs/guides/getting-started.md
```
# Getting Started with Apertium

This guide will help you get started with Apertium, a free/open-source machine translation platform.

## What is Apertium?

Apertium is a rule-based machine translation platform that provides:

- A language-independent machine translation engine
- Tools to manage linguistic data needed for translation
- Linguistic data for a growing number of language pairs

## Installation

### Prerequisites

Before installing Apertium, ensure you have the following dependencies:

- `lttoolbox` (>= 3.8.0)
- `libxml2`
- `libpcre`
- `icu`

### Building from Source

1. Clone the repository:
   ```bash
   git clone https://github.com/apertium/apertium.git
   cd apertium
   ```

2. Generate the build configuration:
   ```bash
   ./autogen.sh
   ```

3. Configure the build:
   ```bash
   ./configure
   ```

4. Compile:
   ```bash
   make
   ```

5. Install (may require sudo):
   ```bash
   sudo make install
   ```

## Basic Usage

### Translating Text

Once you have Apertium and a language pair installed, you can translate text:

```bash
echo "Hello world" | apertium eng-spa
```

### Available Language Pairs

To see installed language pairs:

```bash
apertium -l
```

### Translation Modes

Apertium supports different translation modes:

- **Text mode** (default): Plain text translation
- **HTML mode**: Preserves HTML tags
- **RTF mode**: Preserves RTF formatting

Example with HTML:
```bash
echo "<p>Hello world</p>" | apertium -f html eng-spa
```

## Next Steps

- Learn about [Development](development.md)
- Explore the [API Reference](../api/reference.md)
- Read about the [Architecture](../architecture/overview.md)
- Visit the [Apertium Wiki](https://wiki.apertium.org) for more detailed documentation

## Getting Help

- **Wiki**: https://wiki.apertium.org
- **Mailing List**: apertium-stuff@lists.sourceforge.net
- **IRC**: #apertium on irc.oftc.net
- **GitHub Issues**: https://github.com/apertium/apertium/issues

```
docs/guides/development.md
```
# Development Guide

This guide is for developers who want to contribute to Apertium or develop language pairs.

## Development Environment Setup

### Required Tools

- C++ compiler with C++14 support (GCC 4.8+ or Clang 3.4+)
- Autotools (autoconf, automake, libtool)
- pkg-config
- Python 3 (for tests)
- Git

### Optional Tools

- `apertium-lex-tools` - For advanced lexical selection
- `cg3` - For constraint grammar
- `hfst` - For HFST-based morphological analyzers

## Building for Development

### Debug Build

For development, you may want to build with debug symbols:

```bash
./autogen.sh
./configure CXXFLAGS="-g -O0"
make
```

### Running Tests

Apertium includes several test suites:

```bash
# Run all tests
make test

# Run specific test suites
./tests/run_tests.py
./tests/tagger/test.py
./tests/deshtml-alt/run
```

## Project Structure

```
apertium/
├── apertium/          # Core library source code
├── tests/             # Test suites
├── scripts/           # Utility scripts
└── docs/              # Documentation
```

### Key Components

- **apertium/**: Core translation engine
  - `apertium.cc/h`: Main library interface
  - `transfer.cc/h`: Structural transfer
  - `tagger.cc/h`: Part-of-speech tagger
  - `deformat.cc/h`: Format handling

## Coding Standards

### C++ Style

- Follow existing code style in the project
- Use meaningful variable and function names
- Comment complex algorithms
- Keep functions focused and concise

### Commit Messages

- Use clear, descriptive commit messages
- Reference issue numbers when applicable
- Follow the format: `component: brief description`

Example:
```
transfer: fix null pointer in rule application

Fixes #123
```

## Creating Language Pairs

### Basic Structure

A language pair consists of:

1. **Monolingual dictionaries** (`.dix` files)
2. **Bilingual dictionary** (`.dix` file)
3. **Transfer rules** (`.t1x`, `.t2x`, `.t3x` files)
4. **Modes** (`modes.xml`)

### Dictionary Development

Dictionaries are written in XML format:

```xml
<dictionary>
  <alphabet>ABC...XYZabc...xyz</alphabet>
  <sdefs>
    <sdef n="n"/>     <!-- noun -->
    <sdef n="sg"/>    <!-- singular -->
  </sdefs>
  <section id="main" type="standard">
    <e><p><l>house</l><r>house<s n="n"/></r></p></e>
  </section>
</dictionary>
```

### Testing Your Language Pair

```bash
# Compile dictionaries
lt-comp lr apertium-xxx-yyy.xxx.dix xxx-yyy.automorf.bin

# Test translation
echo "test sentence" | apertium -d . xxx-yyy
```

## Debugging

### Debugging Tools

- `apertium-deshtml`: Remove HTML formatting
- `lt-proc`: Morphological analyzer/generator
- `apertium-transfer`: Test transfer rules
- `apertium-tagger`: Test POS tagger

### Common Issues

1. **Segmentation faults**: Usually caused by malformed dictionaries
2. **Wrong translations**: Check transfer rules and dictionary entries
3. **Encoding issues**: Ensure UTF-8 encoding throughout

## Contributing

### Workflow

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Pull Request Guidelines

- Describe what your PR does
- Reference related issues
- Ensure tests pass
- Keep changes focused

## Resources

- [Apertium Wiki](https://wiki.apertium.org)
- [New Language Pair HOWTO](https://wiki.apertium.org/wiki/How_to_bootstrap_a_new_pair)
- [Transfer Rules](https://wiki.apertium.org/wiki/Transfer)
- [Dictionaries](https://wiki.apertium.org/wiki/Monolingual_dictionary)

## Getting Help

- Join #apertium on irc.oftc.net
- Post to apertium-stuff@lists.sourceforge.net
- Ask on [Apertium Wiki](https://wiki.apertium.org)

```
apertium/apertium-interchunk.1
```
.Dd March 11, 2007
.Dt APERTIUM-INTERCHUNK 1
.Os Apertium
.Sh NAME
.Nm apertium-interchunk
.Nd intermediate interchunk structural transfer processor for Apertium
.Sh SYNOPSIS
.Nm apertium-interchunk
.Op Fl tz
.Ar t2x preproc [input [output]]
.Sh DESCRIPTION
This is an intermediate tool from Apertium level 2 engine.
You should never have to use it independently.
.Pp
It is the second transfer module of the Apertium level 2 transfer model after
.Xr apertium-transfer 1
and before
.Xr apertium-postchunk 1 .
.Pp
It takes care of interchunk processing operations such as chunk reordering,
changes in the morphosyntactical features of chunks according to the information
in neighboring chunks, or generating new chunks.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl t
trace mode
.It Fl z
null-flushing output on
.Dv \e0
.El
.Sh FILES
These are the kinds of files and data that can be used with this command:
.Bl -tag -width Ds
.It Ar t2x
A rules file with extension
.Pa .t2x .
.It Ar preproc
A file with extension
.Pa .t2x.bin
that holds the result of preprocessing the
.Ar t2x
file with
.Xr apertium-preprocess-transfer 1 .
.It Ar input
Input file (stdin by default).
.It Ar output
Output file (stdout by default).
.El
.Sh SEE ALSO
.Xr apertium-gen-modes 1 ,
.Xr apertium-postchunk 1 ,
.Xr apertium-transfer 1 ,
.Xr apertium-validate-interchunk 1 ,
.Xr apertium-validate-modes 1 ,
.Xr apertium-validate-postchunk 1
.Sh COPYRIGHT
Copyright Â© 2005\(en2007 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/Makefile.am
```
AM_CPPFLAGS = -I$(top_srcdir) $(APERTIUM_CFLAGS)

h_sources = a.h \
	    analysis.h \
	    apertium_re.h \
	    align.h \
	    caps_restorer.h \
	    collection.h \
	    constant_manager.h \
	    deserialiser.h \
	    endian_double_util.h \
	    exception.h \
	    exception_type.h \
	    feature_vec.h \
	    feature_vec_averager.h \
	    file_morpho_stream.h \
	    file_tagger.h \
	    filesystem.h \
	    getopt_long.h \
	    hmm.h \
	    i.h \
	    interchunk.h \
	    interchunk_word.h \
	    latex_accentsmap.h \
	    lextor_data.h \
	    lextor_eval.h \
	    lextor.h \
	    lextor_word.h \
	    lex.cc \
	    lswpost.h \
	    morpheme.h \
	    morpho_stream.h \
	    mtx_reader.h \
	    optional.h \
	    perceptron_spec.h \
	    perceptron_tagger.h \
	    postchunk.h \
	    preprocess_transfer.h \
	    sentence_stream.h \
	    serialiser.h \
	    shell_utils.h \
	    stream.h \
	    stream_tagger.h \
	    stream_tagger_trainer.h \
	    stream_5_3_1_tagger.h \
	    stream_5_3_1_tagger_trainer.h \
	    stream_5_3_2_tagger.h \
	    stream_5_3_2_tagger_trainer.h \
	    stream_5_3_3_tagger.h \
	    stream_5_3_3_tagger_trainer.h \
	    string_to_wostream.h \
	    string_utils.h \
	    tagger_data.h \
	    tagger_data_hmm.h \
	    tagger_data_lsw.h \
	    tagger_data_percep_coarse_tags.h \
	    tagger_flags.h \
	    tagger_utils.h \
	    tagger_word.h \
	    tmx_align_parameters.h \
	    tmx_aligner_tool.h \
	    tmx_alignment.h \
	    tmx_arguments_parser.h \
	    tmx_book_to_matrix.h \
	    tmx_builder.h \
	    tmx_dic_tree.h \
	    tmx_dictionary.h \
	    tmx_quasi_diagonal.h \
	    tmx_serialize_impl.h \
	    tmx_strings_and_streams.h \
	    tmx_trail_postprocessors.h \
	    tmx_translate.h \
	    tmx_words.h \
	    transfer_base.h \
	    transfer_instr.h \
	    transfer_mult.h \
	    transfer_regex.h \
	    transfer_token.h \
	    transfer_word.h \
	    transfer_word_list.h \
	    transfer.h \
	    trx_reader.h \
	    tsx_reader.h \
	    ttag.h \
	    unigram_tagger.h \
	    utils.h \
	    wchar_t_exception.h \
	    wchar_t_exception_type.h \
	    xml_reader.h

cc_sources = a.cc \
	     align.cc \
	     analysis.cc \
	     apertium_re.cc \
	     caps_restorer.cc \
	     collection.cc \
	     constant_manager.cc \
	     deformat.xsl \
	     endian_double_util.cc \
	     exception_type.cc \
	     feature_vec.cc \
	     feature_vec_averager.cc \
	     file_morpho_stream.cc \
	     file_tagger.cc \
	     filesystem.cc \
	     hmm.cc \
	     interchunk.cc \
	     interchunk_word.cc \
	     latex_accentsmap.cc \
	     lextor.cc \
	     lextor_data.cc \
	     lextor_eval.cc \
	     lextor_word.cc \
	     lswpost.cc \
	     morpheme.cc \
	     morpho_stream.cc \
	     mtx_reader.cc \
	     perceptron_spec.cc \
	     perceptron_tagger.cc \
	     postchunk.cc \
	     preprocess_transfer.cc \
	     sentence_stream.cc \
	     shell_utils.cc \
	     stream.cc \
	     stream_5_3_1_tagger.cc \
	     stream_5_3_1_tagger_trainer.cc \
	     stream_5_3_2_tagger.cc \
	     stream_5_3_2_tagger_trainer.cc \
	     stream_5_3_3_tagger.cc \
	     stream_5_3_3_tagger_trainer.cc \
	     string_utils.cc \
	     tagger_data.cc \
	     tagger_data_hmm.cc \
	     tagger_data_lsw.cc \
	     tagger_data_percep_coarse_tags.cc \
	     tagger_flags.cc \
	     tagger_utils.cc \
	     tagger_word.cc \
	     tmx_aligner_tool.cc \
	     tmx_alignment.cc \
	     tmx_arguments_parser.cc \
	     tmx_book_to_matrix.cc \
	     tmx_builder.cc \
	     tmx_dictionary.cc \
	     tmx_strings_and_streams.cc \
	     tmx_trail_postprocessors.cc \
	     tmx_translate.cc \
	     transfer.cc \
	     transfer_base.cc \
	     transfer_instr.cc \
	     transfer_mult.cc \
	     transfer_regex.cc \
	     transfer_token.cc \
	     transfer_word.cc \
	     transfer_word_list.cc \
	     trx_reader.cc \
	     tsx_reader.cc \
	     unigram_tagger.cc \
	     utils.cc \
	     wchar_t_exception_type.cc \
	     xml_reader.cc

library_includedir = $(includedir)/$(PACKAGE_NAME)
library_include_HEADERS = $(h_sources)

GENERATEDSCRIPTS = apertium-gen-deformat apertium-gen-reformat \
				   apertium-validate-tagger \
				   apertium-validate-transfer apertium-validate-dictionary \
				   apertium-validate-modes apertium-validate-interchunk \
				   apertium-validate-postchunk apertium-validate-acx \
				   apertium apertium-unformat \
				   apertium-genvdix apertium-genvldx apertium-genvrdix \
				   apertium-utils-fixlatex

lib_LTLIBRARIES = libapertium.la
libapertium_la_SOURCES = $(h_sources) $(cc_sources)
libapertium_la_LDFLAGS = -version-info $(VERSION_ABI) -no-undefined

bin_PROGRAMS = apertium-cleanstream \
	       apertium-deshtml \
	       apertium-deshtml-alt \
	       apertium-deslatex \
	       apertium-desmediawiki \
	       apertium-desodt \
	       apertium-desrtf \
	       apertium-destxt \
	       apertium-deswxml \
	       apertium-desxlsx \
	       apertium-despptx \
	       apertium-desxpresstag \
	       apertium-filter-ambiguity \
	       apertium-gen-modes \
	       apertium-get \
	       apertium-interchunk \
	       apertium-multiple-translations \
	       apertium-perceptron-trace \
	       apertium-postchunk \
	       apertium-postlatex \
	       apertium-postlatex-raw \
	       apertium-prelatex \
	       apertium-preprocess-transfer \
	       apertium-pretransfer \
	       apertium-rehtml \
	       apertium-rehtml-noent \
	       apertium-relatex \
	       apertium-remediawiki \
	       apertium-reodt \
	       apertium-rertf \
	       apertium-retxt \
	       apertium-rewxml \
	       apertium-rexlsx \
	       apertium-repptx \
	       apertium-rexpresstag \
	       apertium-tagger \
	       apertium-tagger-apply-new-rules \
	       apertium-tagger-readwords \
	       apertium-tmxbuild \
	       apertium-transfer \
	       apertium-adapt-docx \
	       apertium-genvdix \
	       apertium-genvldx \
	       apertium-genvrdix \
	       apertium-utils-fixlatex

bin_SCRIPTS =  $(GENERATEDSCRIPTS) apertium-editdist

instdir = apertium

apertiumdir = $(prefix)/share/apertium
apertiuminclude = $(prefix)/include/apertium
apertiumlib = $(prefix)/lib
apertiumsysconf = $(prefix)/etc/apertium

apertium_DATA = deformat.xsl reformat.xsl new2old.xsl lexchoice.xsl lexchoicebil.xsl \
				tagger.dtd interchunk.dtd format.dtd  transfer.dtd postchunk.dtd modes.dtd \
				acx.rng modes2bash.xsl modes2debugmodes.xsl \
				tagger.rng transfer.rng interchunk.rng postchunk.rng \
				lang-identify.xsl

apertium_pretransfer_SOURCES = apertium_pretransfer.cc
apertium_multiple_translations_SOURCES = apertium-multiple-translations.cc
apertium_multiple_translations_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_destxt_SOURCES = apertium_destxt.cc
apertium_retxt_SOURCES = apertium_retxt.cc

apertium_deshtml_SOURCES = apertium_deshtml.cc
apertium_rehtml_SOURCES = apertium_rehtml.cc

apertium_deshtml_alt_SOURCES = apertium_deshtml_alt.cc
apertium_rehtml_noent_SOURCES = apertium_rehtml_noent.cc

apertium_desrtf_SOURCES = apertium_desrtf.cc
apertium_rertf_SOURCES = apertium_rertf.cc

apertium_deswxml_SOURCES = apertium_deswxml.cc
apertium_rewxml_SOURCES = apertium_rewxml.cc

apertium_deslatex_SOURCES = apertium_deslatex.cc
apertium_relatex_SOURCES = apertium_relatex.cc

apertium_desxlsx_SOURCES = apertium_desxlsx.cc
apertium_rexlsx_SOURCES = apertium_rexlsx.cc

apertium_despptx_SOURCES = apertium_despptx.cc
apertium_repptx_SOURCES = apertium_repptx.cc

apertium_desxpresstag_SOURCES = apertium_desxpresstag.cc
apertium_rexpresstag_SOURCES = apertium_rexpresstag.cc

apertium_desmediawiki_SOURCES = apertium_desmediawiki.cc
apertium_remediawiki_SOURCES = apertium_remediawiki.cc

apertium_desodt_SOURCES = apertium_desodt.cc
apertium_reodt_SOURCES = apertium_reodt.cc

apertium_prelatex_SOURCES = apertium_prelatex.cc
apertium_postlatex_SOURCES = apertium_postlatex.cc

apertium_postlatex_raw_SOURCES = apertium_postlatex_raw.cc

apertium_tagger_SOURCES = apertium_tagger.cc
apertium_tagger_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_tagger_apply_new_rules_SOURCES = apertium_tagger_apply_new_rules.cc
apertium_tagger_apply_new_rules_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_perceptron_trace_SOURCES = apertium_perceptron_trace.cc
apertium_perceptron_trace_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_tmxbuild_SOURCES = apertium_tmxbuild.cc
apertium_tmxbuild_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_preprocess_transfer_SOURCES = transferpp.cc
apertium_preprocess_transfer_LDADD = $(APERTIUM_LIBS) \
                                     -lapertium$(VERSION_MAJOR)

apertium_filter_ambiguity_SOURCES = apertium_filter_ambiguity.cc
apertium_filter_ambiguity_LDADD = $(APERTIUM_LIBS) \
                                  -lapertium$(VERSION_MAJOR)

apertium_transfer_SOURCES = apertium_transfer.cc
apertium_transfer_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_interchunk_SOURCES = apertium_interchunk.cc
apertium_interchunk_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_postchunk_SOURCES = apertium_postchunk.cc
apertium_postchunk_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_cleanstream_SOURCES = apertium_cleanstream.cc

apertium_adapt_docx_SOURCES = adapt_docx.cc

apertium_gen_modes_SOURCES = apertium_gen_modes.cc
apertium_gen_modes_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_tagger_readwords_SOURCES = apertium_tagger_readwords.cc
apertium_tagger_readwords_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

apertium_get_SOURCES = apertium-get.cc
apertium_get_LDADD = $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR)

if WINDOWS
AM_CPPFLAGS += -I$(top_srcdir)/apertium/win32 -I$(top_srcdir)/apertium/win32/getopt -I$(top_srcdir)/apertium/win32/libgen -I$(top_srcdir)/apertium/win32/regex -I$(top_srcdir)/apertium/win32/pcre
include win32/Makefile.am
endif

apertium_DATA += $(GENERATEDSCRIPTS)

CLEANFILES = *~ apertium_destxt.cc apertium_retxt.cc apertium_deshtml.cc \
             apertium_rehtml.cc apertium_desrtf.cc apertium_rertf.cc \
             apertium_deshtml_alt.cc apertium_rehtml_noent.cc \
             apertium_deswxml.cc apertium_rewxml.cc \
             apertium_deslatex.cc apertium_relatex.cc \
             apertium_desxlsx.cc apertium_rexlsx.cc \
             apertium_despptx.cc apertium_repptx.cc \
             apertium_desxpresstag.cc apertium_rexpresstag.cc \
             apertium_desmediawiki.cc apertium_remediawiki.cc \
             apertium_desodt.cc apertium_reodt.cc \
             $(GENERATEDSCRIPTS)

dist_man_MANS=apertium.1 apertium-deshtml.1 apertium-desrtf.1 apertium-destxt.1 \
              apertium-desodt.1 apertium-reodt.1 \
              apertium-deswxml.1 apertium-deslatex.1 apertium-desxlsx.1 \
              apertium-despptx.1 apertium-desmediawiki.1 \
              apertium-filter-ambiguity.1 \
              apertium-gen-deformat.1 apertium-gen-modes.1 \
              apertium-gen-reformat.1 apertium-interchunk.1 \
              apertium-multiple-translations.1 \
              apertium-postchunk.1 apertium-postlatex.1 apertium-postlatex-raw.1 \
              apertium-prelatex.1 apertium-preprocess-transfer.1 \
              apertium-pretransfer.1 apertium-rehtml.1 \
              apertium-relatex.1 apertium-remediawiki.1 \
              apertium-rertf.1 apertium-retxt.1 \
              apertium-rewxml.1 apertium-rexlsx.1 apertium-repptx.1 \
              apertium-tagger.1 \
              apertium-tagger-apply-new-rules.1 \
              apertium-transfer.1 apertium-unformat.1 \
              apertium-validate-acx.1 apertium-validate-dictionary.1 \
              apertium-validate-interchunk.1 apertium-validate-modes.1 \
              apertium-validate-postchunk.1 \
              apertium-validate-tagger.1 apertium-validate-transfer.1 \
              apertium-genvldx.1 apertium-genvrdix.1 \
              apertium-utils-fixlatex.1

EXTRA_DIST = gen-header.sh deformat.xsl reformat.xsl new2old.xsl lexchoice.xsl lexchoicebil.xsl \
             tagger.dtd interchunk.dtd format.dtd transfer.dtd postchunk.dtd modes.dtd \
             acx.rng modes2bash.xsl modes2debugmodes.xsl \
             tagger.rng transfer.rng interchunk.rng postchunk.rng \
             utils-fixlatex-header.sh \
             $(man_MANS) \
             langs.cfg \
             lang-identify.xsl

apertium_cleanstream.cc: xpresstag-format.xml Makefile.am
	$(XSLTPROC) reformat.xsl xpresstag-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_destxt.cc: txt-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl txt-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_desxpresstag.cc: xpresstag-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl xpresstag-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_rexpresstag.cc: xpresstag-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl xpresstag-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_retxt.cc: txt-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl txt-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_deshtml.cc: html-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl html-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_rehtml.cc: html-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl html-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_deshtml_alt.cc: html-alt-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl $< >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_rehtml_noent.cc: html-noent-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl html-noent-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_desrtf.cc: rtf-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl rtf-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_rertf.cc: rtf-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl rtf-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_deswxml.cc: wxml-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl wxml-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_rewxml.cc: wxml-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl wxml-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_deslatex.cc: latex-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl latex-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_relatex.cc: latex-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl latex-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp



apertium_desxlsx.cc: xlsx-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl xlsx-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_rexlsx.cc: xlsx-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl xlsx-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_despptx.cc: pptx-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl pptx-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_repptx.cc: pptx-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl pptx-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_desmediawiki.cc: mediawiki-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl mediawiki-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_remediawiki.cc: mediawiki-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl mediawiki-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_prelatex.cc: apertium-prelatex.l
	$(FLEX) -Cfer -o$@ apertium-prelatex.l

apertium_postlatex.cc: apertium-postlatex.l
	$(FLEX) -Cfer -o$@ apertium-postlatex.l

apertium_postlatex_raw.cc: apertium-postlatex-raw.l
	$(FLEX) -Cfer -o$@ apertium-postlatex-raw.l

apertium_desodt.cc: odt-format.xml Makefile.am deformat.xsl
	$(XSLTPROC) deformat.xsl odt-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium_reodt.cc: odt-format.xml Makefile.am reformat.xsl
	$(XSLTPROC) reformat.xsl odt-format.xml >$@tmp
	$(FLEX) -Cfer -o$@ $@tmp
	rm $@tmp

apertium-validate-tagger: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-tagger script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/tagger.dtd --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@

apertium-validate-transfer: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-transfer script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/transfer.dtd --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@

apertium-validate-interchunk: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-interchunk script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/interchunk.dtd --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@

apertium-validate-postchunk: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-postchunk script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/postchunk.dtd --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@

apertium-validate-acx: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-acx script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "$(XMLLINT) --relaxng $(apertiumdir)/acx.rng --schema $(apertiumdir)/acx.rng --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@

apertium-validate-modes: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-modes script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/modes.dtd --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@


apertium-validate-dictionary: Makefile.am validate-header.sh
	@echo "Creating apertium-validate-dictionary script"
	@echo "#!$(BASH)" > $@
	@cat validate-header.sh >> $@
	@echo "# xsd is a non-final command, so just treated as a warning when compiling:" >> $@
	@echo "if [ \"\$$(command -v xsd)\" != \"\" ]; then" >> $@
	@echo "  xsd --noout --dtdvalid $(prefix)/share/lttoolbox/dix.dtd \"\$$FILE1\" 2>&1 | grep -ve ' validates$$' -e ' fails to validate$$' || true" >> $@
	@echo "fi" >> $@
	@echo "$(XMLLINT) --dtdvalid $(prefix)/share/lttoolbox/dix.dtd --noout \"\$$FILE1\" && exit 0;" >> $@
	@echo "exit 1;" >> $@
	@chmod a+x $@

apertium-gen-deformat: Makefile.am deformat-header.sh
	@echo "Creating apertium-gen-deformat script"
	@echo "#!$(BASH)" > $@
	@cat deformat-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/format.dtd --noout \"\$$FILE1\" && \\" >> $@
	@if [ `basename $(XSLTPROC)` == xsltproc ]; \
	  then echo "$(XSLTPROC) --stringparam mode \$$MODE $(apertiumdir)/deformat.xsl \"\$$FILE1\" >/tmp/\$$\$$.deformat.l && \\"; \
	  else echo "$(XSLTPROC) $(apertiumdir)/deformat.xsl \"\$$FILE1\" \"\\\$$mode=\$$MODE\" >/tmp/\$$\$$.deformat.l && \\"; \
	  fi >> $@
	@echo "$(FLEX) \$$FLEXOPTS -o/tmp/\$$\$$.lex.cc /tmp/\$$\$$.deformat.l && \\" >> $@
	@echo "$(CXX) -DGENFORMAT $(CXXFLAGS) -w $(APERTIUM_CFLAGS) -I $(apertiuminclude) -o \"\$$OUTPUT\" /tmp/\$$\$$.lex.cc $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR) 2>/dev/null && \\" >> $@
	@echo "rm -f /tmp/\$$\$$.deformat.l /tmp/\$$\$$.lex.cc" >> $@
	@echo "" >> $@
	@echo "exit 0" >> $@
	@chmod a+x $@

apertium-gen-reformat: Makefile.am gen-header.sh
	@echo "Creating apertium-gen-reformat script"
	@echo "#!$(BASH)" > $@
	@cat gen-header.sh >> $@
	@echo "$(XMLLINT) --dtdvalid $(apertiumdir)/format.dtd --noout \"\$$FILE1\" && \\" >> $@
	@echo "$(XSLTPROC) $(apertiumdir)/reformat.xsl \"\$$FILE1\" >/tmp/\$$\$$.reformat.l && \\" >> $@
	@echo "$(FLEX) \$$FLEXOPTS -o/tmp/\$$\$$.lex.cc /tmp/\$$\$$.reformat.l && \\" >> $@
	@echo "$(CXX) -DGENFORMAT $(CXXFLAGS) -w $(APERTIUM_CFLAGS) -I $(apertiuminclude) -o \"\$$OUTPUT\" /tmp/\$$\$$.lex.cc $(APERTIUM_LIBS) -lapertium$(VERSION_MAJOR) 2>/dev/null &&\\" >> $@
	@echo "rm -f /tmp/\$$\$$.reformat.l /tmp/\$$\$$.lex.cc" >> $@
	@echo "" >> $@
	@echo "exit 0" >> $@
	@chmod a+x $@

apertium-utils-fixlatex: Makefile.am utils-fixlatex-header.sh
	@echo "Creating apertium-utils-fixlatex script"
	@echo "#!$(BASH)" > $@
	@cat utils-fixlatex-header.sh >> $@
	@echo "LD_LIBRARY_PATH=\"$(prefix)/lib\" $(prefix)/bin/apertium-prelatex \"\$FILE1\" | \\" >> $@
	@echo "$(prefix)/bin/apertium-utils-fixlatex-bin \\" >> $@
	@echo "$(prefix)/bin/apertium-postlatex-raw" >> $@
	@chmod a+x $@

apertium: Makefile.am apertium-header.sh
	@echo "Creating apertium script"
	@echo "#!$(BASH)" > $@
	@echo "APERTIUM_PATH=\"$(prefix)/bin\"" >>$@
	@echo "APERTIUM_DATADIR=\"$(prefix)/share/apertium\"" >>$@
	@echo "APERTIUM_SHARE=\"$(prefix)/share\"" >>$@
	@echo "LTTOOLBOX_PATH=\"$(prefix)/bin\"" >>$@
	@echo "DEFAULT_DIRECTORY=\"$(prefix)/share/apertium\"" >>$@
	@cat apertium-header.sh >>$@
	@chmod a+x $@

apertium-unformat: Makefile.am apertium-unformat-header.sh
	@echo "Creating apertium-unformat script"
	@echo "#!$(BASH)" > $@
	@echo "APERTIUM_PATH=\"$(prefix)/bin\"" >>$@
	@cat apertium-unformat-header.sh >>$@
	@chmod a+x $@

apertium-genvdix: Makefile.am apertium-genvdix-header.sh
	@echo "Creating apertium-genvdix script"
	@echo "#!$(BASH)" > $@
	@echo "APERTIUM_PATH=\"$(prefix)/bin\"" >>$@
	@echo "LTTOOLBOX_PATH=\"$(prefix)/bin\"" >>$@
	@cat apertium-genvdix-header.sh >>$@
	@chmod a+x $@

apertium-genvldx: Makefile.am apertium-genvldx-header.sh
	@echo "Creating apertium-genvldx script"
	@echo "#!$(BASH)" > $@
	@echo "APERTIUM_PATH=\"$(prefix)/bin\"" >>$@
	@echo "LTTOOLBOX_PATH=\"$(prefix)/bin\"" >>$@
	@cat apertium-genvldx-header.sh >>$@
	@chmod a+x $@

apertium-genvrdix: Makefile.am apertium-genvrdix-header.sh
	@echo "Creating apertium-genvrdix script"
	@echo "#!$(BASH)" > $@
	@echo "APERTIUM_PATH=\"$(prefix)/bin\"" >>$@
	@echo "LTTOOLBOX_PATH=\"$(prefix)/bin\"" >>$@
	@cat apertium-genvrdix-header.sh >>$@
	@chmod a+x $@

man_MANS += apertium-get.1

apertium-get.1: apertium-get.cc
	@echo 'Updating man page apertium-get.1'
	@echo '.TH apertium-get 1 "2018-08-29" "Apertium" "Apertium"' > $@
	@echo '.SH NAME' >> $@
	@echo 'apertium-get \- download and build Apertium pairs and language data' >> $@
	@echo '.SH SYNOPSIS' >> $@
	@echo '.B apertium-get' >> $@
	@echo '.RI [ -l | -m | -x ]' >> $@
	@echo '.I pair-language' >> $@
	@echo '.SH DESCRIPTION' >> $@
	@echo 'Download and build Apertium pairs and language data.' >> $@
	@echo '.SH OPTIONS' >> $@
	@echo '.TP' >> $@
	@echo '.B \-h, \-\-help' >> $@
	@echo 'Display this help and exit.' >> $@
	@echo '.TP' >> $@
	@echo '.B \-l, \-\-list' >> $@
	@echo 'List available pairs and language data.' >> $@
	@echo '.TP' >> $@
	@echo '.B \-m, \-\-modules' >> $@
	@echo 'Only install missing dependent modules, instead of building the pair.' >> $@
	@echo '.TP' >> $@
	@echo '.B \-k, \-\-keep' >> $@
	@echo 'Keep going even if a dependency fails.' >> $@
	@echo '.TP' >> $@
	@echo '.B \-s, \-\-skip-update' >> $@
	@echo "Don't rebuild up-to-date dependencies/pairs." >> $@
	@echo '.TP' >> $@
	@echo '.B \-x, \-\-list-pairs' >> $@
	@echo 'List available pairs.' >> $@
	@echo '.SH EXAMPLES' >> $@
	@echo '.TP' >> $@
	@echo 'apertium-get nno-nob' >> $@
	@echo 'Download and build nno-nob, along with its nno and nob dependencies.' >> $@
	@echo '.TP' >> $@
	@echo 'apertium-get -x' >> $@
	@echo 'List available language pairs.' >> $@
	@echo '.TP' >> $@
	@echo 'apertium-get -l | grep kaz' >> $@
	@echo 'List available pairs and language data involving Kazakh.' >> $@
	@echo '.SH SEE ALSO' >> $@
	@echo '.BR apertium (1)' >> $@
	@echo '.SH AUTHORS' >> $@
	@echo 'Copyright \(co 2018 Sushain Cherivirala' >> $@
	@echo 'This is free software. You may redistribute copies of it under the terms' >> $@
	@echo 'of the GNU General Public License <https://www.gnu.org/licenses/gpl.html>.' >> $@

```
Repo Info:
- Name: apertium
- Owner: komapc
---
apertium/apertium-get.1
```
.TH apertium-get 1 "2018-08-29" "Apertium" "Apertium"
.SH NAME
apertium-get \- download and build Apertium pairs and language data
.SH SYNOPSIS
.B apertium-get
.RI [ -l | -m | -x ]
.I pair-language
.SH DESCRIPTION
Download and build Apertium pairs and language data.
.SH OPTIONS
.TP
.B \-h, \-\-help
Display this help and exit.
.TP
.B \-l, \-\-list
List available pairs and language data.
.TP
.B \-m, \-\-modules
Only install missing dependent modules, instead of building the pair.
.TP
.B \-k, \-\-keep
Keep going even if a dependency fails.
.TP
.B \-s, \-\-skip-update
Don't rebuild up-to-date dependencies/pairs.
.TP
.B \-x, \-\-list-pairs
List available pairs.
.SH EXAMPLES
.TP
apertium-get nno-nob
Download and build nno-nob, along with its nno and nob dependencies.
.TP
apertium-get -x
List available language pairs.
.TP
apertium-get -l | grep kaz
List available pairs and language data involving Kazakh.
.SH SEE ALSO
.BR apertium (1)
.SH AUTHORS
Copyright \(co 2018 Sushain Cherivirala
This is free software. You may redistribute copies of it under the terms
of the GNU General Public License <https://www.gnu.org/licenses/gpl.html>.

```
apertium/apertium-gen-modes.1
```
.Dd March 21, 2006
.Dt APERTIUM-GEN-MODES 1
.Os Apertium
.Sh NAME
.Nm apertium-gen-modes
.Nd intermediate mode file generator for Apertium
.Sh SYNOPSIS
.Nm apertium-gen-modes
.Ar modes.xml Op Ar basenames
.Sh DESCRIPTION
This is an intermediate tool from Apertium level 2 engine.
The generator allows you to produce the
.Pa modes.xml
file from a list of mode installation basenames.
.Pp
This tool is aimed at Apertium developers and should not be called directly.
.Sh FILES
This tool reads one or more installation
.Ar basenames
and outputs a
.Pa modes.xml
file.
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-interchunk 1 ,
.Xr apertium-postchunk 1 ,
.Xr apertium-transfer 1 ,
.Xr apertium-validate-modes 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-postlatex.1
```
.Dd March 21, 2006
.Dt APERTIUM-POSTLATEX 1
.Os Apertium
.Sh NAME
.Nm apertium-postlatex
.Nd LaTeX format postprocessor for Apertium
.Sh SYNOPSIS
.Nm apertium-postlatex
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
This tool is part of
.Lk https://www.apertium.org/ the Apertium
open-source machine translation toolbox:
.Lk https://www.apertium.org/ .
.Pp
The
.Nm apertium-postlatex
postprocessor hides the square brackets
in the LaTeX constructions from the translator.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.El
.Sh EXAMPLES
You could write the following to show how the expression
.Dq red
is translated to Spanish
.Dl echo "text \e\etextbf{red} text" | apertium-prelatex | apertium -f none es-ca | apertium-postlatex
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-deslatex 1 ,
.Xr apertium-postlatex-raw 1 ,
.Xr apertium-prelatex 1 ,
.Xr apertium-relatex 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-desrtf.1
```
.Dd March 8, 2006
.Dt APERTIUM-DESRTF 1
.Os Apertium
.Sh NAME
.Nm apertium-desrtf
.Nd Rich Text Format processor for Apertium
.Sh SYNOPSIS
.Nm apertium-desrtf
.Op Fl hin
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-desrtf
is an RTF format processor.
Data should be passed through this processor before being piped to
.Xr lt-proc 1 .
The program takes input in the form of an RTF file
and produces output suitable for processing with
.Xr lt-proc 1 .
RTF commands and other format information are  enclosed in brackets so that
.Xr lt-proc 1
treats them as whitespace between words.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.It Fl i
Makes the addition of trailing sentence terminator
.Pq Ql \&.
unconditional, often leading to duplicates.
.It Fl n
Suppresses the addition of a trailing sentence terminator.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "\e\eb generoso\e\eb0" | apertium-desrtf | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-destxt 1 ,
.Xr apertium-retxt 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-postchunk.1
```
.Dd March 11, 2007
.Dt APERTIUM-POSTCHUNK 1
.Os Apertium
.Sh NAME
.Nm apertium-postchunk
.Nd chunk extractor for Apertium
.Sh SYNOPSIS
.Nm apertium-postchunk
.Op Fl tz
.Ar t3x preproc [input [output]]
.Sh DESCRIPTION
This is an intermediate tool from Apertium level 2 engine.
You should never have to use it independently.
.Pp
It is the third transfer module of the Apertium level 2 transfer model after
.Xr apertium-transfer 1
and
.Xr apertium-interchunk 1 .
.Pp
It generates lexical forms from the chunks generated
by apertium-interchunk by effecting some finishing changes.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl t
trace mode
.It Fl z
null-flushing output on
.Dv \e0
.El
.Sh FILES
These are the kinds of files and data that can be used with this command:
.Bl -tag -width Ds
.It Ar t3x
A rules file with extension
.Pa .t3x .
.It Ar preproc
A file with extension
.Pa .t3x.bin
that holds the result of preprocessing the
.Ar t3x
file with
.Xr apertium-preprocess-transfer 1 .
.It Ar input
Input file (stdin by default).
.It Ar output
Output file (stdout by default).
.El
.Sh SEE ALSO
.Xr apertium-gen-modes 1 ,
.Xr apertium-interchunk 1 ,
.Xr apertium-transfer 1 ,
.Xr apertium-validate-interchunk 1 ,
.Xr apertium-validate-modes 1 ,
.Xr apertium-validate-postchunk 1
.Sh COPYRIGHT
Copyright Â© 2005\(en2007 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-prelatex.1
```
.Dd March 21, 2006
.Dt APERTIUM-PRELATEX 1
.Os Apertium
.Sh NAME
.Nm apertium-prelatex
.Nd LaTeX preprocessor for Apertium
.Sh SYNOPSIS
.Nm apertium-prelatex
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
This tool is part of
.Lk https://www.apertium.org/ the Apertium
open-source machine translation toolbox:
.Lk https://www.apertium.org/ .
.Pp
.Nm apertium-prelatex
adds
.Li <br/>
tags to paragraphs
(with two or more consecutive newline characters)
to feed apertium-destxt with
.Fl n
option.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "generoso" | apertium-destxt -n | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-destxt 1 ,
.Xr apertium-postlatex 1 ,
.Xr apertium-postlatex-raw 1 ,
.Xr apertium-relatex 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-deshtml.1
```
.Dd March 8, 2006
.Dt APERTIUM-DESHTML 1
.Os Apertium
.Sh NAME
.Nm apertium-deshtml
.Nd HTML format processor for Apertium
.Sh SYNOPSIS
.Nm apertium-deshtml
.Op Fl hino
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-deshtml
is an HTML format processor.
The program takes input in the form of an HTML document
and produces output suitable for processing with
.Xr lt-proc 1 .
HTML tags and other format information are enclosed in brackets so that
.Xr lt-proc 1
treats them as whitespace between words.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.It Fl i
Makes the addition of trailing sentence terminator
.Pq Ql \&.
unconditional, often leading to duplicates.
.It Fl n
Suppresses the addition of a trailing sentence terminator.
.It Fl o
Inserts a "❡" (U+2761 CURVED STEM PARAGRAPH SIGN ORNAMENT) before
"&#10;" (U+000A LINE FEED) characters to preserve them in the output.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "<b>generoso</b>" | apertium-deshtml | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-desrtf 1 ,
.Xr apertium-destxt 1 ,
.Xr apertium-rehtml 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright © 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-destxt.1
```
.Dd March 8, 2006
.Dt APERTIUM-DESTXT 1
.Os Apertium
.Sh NAME
.Nm apertium-destxt
.Nd text format processor for Apertium
.Sh SYNOPSIS
.Nm apertium-destxt
.Op Fl hin
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-destxt
is an text format processor.
Data should be passed through this processor before being piped to
.Xr lt-proc 1 .
The program takes input in the form of a text file
and produces output suitable for processing with
.Xr lt-proc 1 .
Format information (newlines, tabs, etc.) is enclosed in brackets so that
.Xr lt-proc 1
treats it as whitespace between words.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.It Fl i
Makes the addition of trailing sentence terminator
.Pq Ql \&.
unconditional, often leading to duplicates.
.It Fl n
Suppresses the addition of a trailing sentence terminator.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "generoso" | apertium-destxt | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-deshtml 1 ,
.Xr apertium-desrtf 1 ,
.Xr apertium-retxt 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-validate-postchunk.1
```
.Dd March 11, 2007
.Dt APERTIUM-VALIDATE-POSTCHUNK 1
.Os Apertium
.Sh NAME
.Nm apertium-validate-postchunk
.Nd structural transfer rule validator for Apertium
.Sh SYNOPSIS
.Nm apertium-validate-postchunk
.Ar input_file
.Sh DESCRIPTION
.Nm apertium-validate-postchunk
is a script that checks the validity of a set of structural
interchunk rules against the apertium structural transfer rules RNG
using the
.Xr xmllint 1
utility.
.Sh COPYRIGHT
Copyright Â© 2005\(en2007 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-compile-caps.cc
```
/*
 * Copyright (C) 2022 Apertium
 *
 * This program is free software; you can redistribute it and/or
 * modify it under the terms of the GNU General Public License as
 * published by the Free Software Foundation; either version 2 of the
 * License, or (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful, but
 * WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
 * General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; if not, see <https://www.gnu.org/licenses/>.
 */

#include <apertium/caps_compiler.h>
#include <lttoolbox/lt_locale.h>
#include <lttoolbox/cli.h>
#include <lttoolbox/file_utils.h>

int main(int argc, char* argv[])
{
  LtLocale::tryToSetLocale();
  CLI cli("compile capitalization restoration rules");
  cli.add_file_arg("rule_file", false);
  cli.add_file_arg("output_file", false);
  cli.add_bool_arg('h', "help", "print this message and exit");
  cli.add_bool_arg('v', "verbose", "print more information while compiling");
  cli.parse_args(argc, argv);

  CapsCompiler c;
  c.setVerbose(cli.get_bools()["verbose"]);

  c.parse(cli.get_files()[0]);

  FILE* out = openOutBinFile(cli.get_files()[1]);
  c.write(out);
  fclose(out);

  return 0;
}

```
apertium/apertium-multiple-translations.1
```
.Dd March 11, 2007
.Dt APERTIUM-MULTIPLE-TRANSLATIONS 1
.Os Apertium
.Sh NAME
.Nm apertium-multiple-translations
.Nd multi-translation output program for Apertium
.Sh SYNOPSIS
.Nm apertium-multiple-translations
.Op Fl tz
.Ar preproc biltrans [input [output]]
.Sh DESCRIPTION
.Nm apertium-multiple-translations
is the program that outputs multiple translations for certain
words in the Apertium shallow-transfer machine translation architecture.
.Pp
This is an intermediate tool from Apertium level 2 engine.
You should never have to use it independently.
.Pp
It is a program that outputs multiple translations for certain words
in the Apertium shallow-transfer machine translation architecture.
.Pp
It reads from the standard input a lexical transfer file
and outputs several lexical forms for each lexical unit
with multiple translations.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl t
trim and remove the input stream mark
.It Fl z
null-flushing output on
.Dv \e0
.El
.Sh FILES
These are the kinds of parameters and files used with this tool:
.Bl -tag -width Ds
.It Ar preproc
Result of preprocess trules file
.It Ar biltrans
Bilingual letter transducer file
.It Ar infile
Input file (stdin by default).
.It Ar outfile
Output file (stdout by default).
.El
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-transfer 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-validate-modes.1
```
.Dd March 21, 2006
.Dt APERTIUM-VALIDATE-MODES 1
.Os Apertium
.Sh NAME
.Nm apertium-validate-modes
.Nd intermediate mode file validator for Apertium
.Sh SYNOPSIS
.Nm apertium-validate-modes
.Ar modes.xml
.Sh DESCRIPTION
This is an intermediate tool from Apertium level 2 engine.
You should never have to use it independently.
.Pp
It is a script that validates a
.Pa modes.xml
file against the
.Pa modes.dtd
DTD file using the
.Xr xmllint 1
utility.
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-validate-interchunk.1
```
.Dd March 11, 2007
.Dt APERTIUM-VALIDATE-INTERCHUNK 1
.Os Apertium
.Sh NAME
.Nm apertium-validate-interchunk
.Nd intermediate structural transfer rule validator for Apertium
.Sh SYNOPSIS
.Nm apertium-validate-interchunk
.Ar input_file
.Sh DESCRIPTION
.Nm apertium-validate-interchunk
is a script that checks the validity of a set of structural
interchunk rules against the apertium structural interchunk rules RNG
using the
.Xr xmllint 1
utility.
.Sh COPYRIGHT
Copyright Â© 2005\(en2007 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-postlatex-raw.1
```
.Dd March 21, 2006
.Dt APERTIUM-POSTLATEX-RAW 1
.Os Apertium
.Sh NAME
.Nm apertium-postlatex-raw
.Nd LaTeX format postprocessor for Apertium
.Sh SYNOPSIS
.Nm apertium-postlatex-raw
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
This tool is part of
.Lk https://www.apertium.org/ the Apertium
open-source machine translation toolbox:
.Lk https://www.apertium.org/ .
.Pp
The
.Nm apertium-postlatex-raw
postprocessor with
.Xr apertium-prelatex 1
hides the LaTeX constructions from the translator.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.El
.Sh EXAMPLES
You could write the following to show how the expression
.Dq red
is translated to Spanish
.Dl echo "text \e\etextbf{red} text" | apertium-prelatex | apertium -f none es-ca | apertium-postlatex-raw
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-deslatex 1 ,
.Xr apertium-postlatex 1 ,
.Xr apertium-prelatex 1 ,
.Xr apertium-relatex 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-preprocess-transfer.1
```
.Dd December 5, 2022
.Dt APERTIUM-PREPROCESS-TRANSFER 1
.Os Apertium
.Sh NAME
.Nm apertium-preprocess-transfer
.Nd structural transfer preprocessor for Apertium
.Sh SYNOPSIS
.Nm apertium-preprocess-transfer
.Ar rules_file transfer_file
.Sh DESCRIPTION
.Nm apertium-preprocess-transfer
is a structural transfer preprocessor which reads in a structural transfer
rule file
.Po
file with extension
.Pa .t1x
.Pc
and generates a file with precompiled patterns and indexes to the actions of
the rules of the structural transfer module specification.
.Sh FILES
These are the two files that can be used with this command:
.Bl -tag -width Ds
.It Ar rules_file
File with structural transfer rules
.It Ar transfer_file
File with precompiled patterns
.El
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-postchunk 1 ,
.Xr apertium-transfer 1 ,
.Xr apertium-validate-interchunk 1 ,
.Xr apertium-validate-modes 1 ,
.Xr apertium-validate-postchunk 1 ,
.Xr apertium-validate-transfer 1
.Sh COPYRIGHT
Copyright Â© 2005\(en2007 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-desodt.1
```
.Dd March 21, 2006
.Dt APERTIUM-DESODT 1
.Os Apertium
.Sh NAME
.Nm apertium-desodt
.Nd ODT format processor for Apertium
.Sh SYNOPSIS
.Nm apertium-desodt
.Op Fl hino
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-desodt
is an ODT format processor.
Data should be passed through this processor before being piped to
.Xr lt-proc 1 .
The program takes input in the form of an ODT document
and produces output suitable for processing with
.Xr lt-proc 1 .
Format information (newlines, tabs, etc.) is enclosed in brackets so that
.Xr lt-proc 1
treats it as whitespace between words.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.It Fl i
Makes the addition of trailing sentence terminator
.Pq Ql \&.
unconditional, often leading to duplicates.
.It Fl n
Suppresses the addition of a trailing sentence terminator.
.It Fl o
Inserts a "❡" (U+2761 CURVED STEM PARAGRAPH SIGN ORNAMENT) before
"&#10;" (U+000A LINE FEED) characters to preserve them in the output.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "generoso" | apertium-desodt | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-desrtf 1 ,
.Xr apertium-destxt 1 ,
.Xr apertium-reodt 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright © 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-genvldx.1
```
.Dd December 5, 2022
.Dt APERTIUM-GENVLDX 1
.Os Apertium
.Sh NAME
.Nm apertium-genvldx
.Nd dictionary vanisher/loss generator for Apertium
.Sh SYNOPSIS
.Nm apertium-genvldx
.Op Ar rule_file
.Ar bin_file
.Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-genvldx
is a script that generates a vanished (or lost) dictionary
from a bidirectional dictionary.
The resulting dictionary will be monodirectional.
.Pp
.Ar rule_file
is a text file containing a list of rules
which will be used to determine how to vanish the dictionary.
The format of this file is described in
.Sx FILES .
.Pp
.Ar bin_file
is the compiled bidirectional dictionary
.Pq a .bin file .
.Pp
.Ar output_file
is the name of the vanished dictionary file.
If the name is not specified, the file will be named
.Pa vanished.dix .
.Sh FILES
.Bl -tag -width Ds
.It Ar rule_file
A text file containing a list of rules.
.Pp
The format of the file is as follows:
.Bd -literal -offset indent
paradigm_name	action
.Ed
.Pp
Where
.Ar paradigm_name
is the name of a paradigm in the bidirectional dictionary, and
.Ar action
is one of the following:
.Bl -tag -width Ds
.It Cm LR
The entries in the paradigm will be included only in the left-to-right
dictionary.
.It Cm RL
The entries in the paradigm will be included only in the right-to-left
dictionary.
.El
.Pp
The file can also contain comments, which are lines starting with
.Ql # .
.El
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-genvdix 1 ,
.Xr apertium-genvrdix 1
.Sh COPYRIGHT
Copyright Â© 2022 Apertium
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Apertium wiki: https://wiki.apertium.org
.Pp
Apertium bugtracker: https://github.com/apertium/apertium/issues
.Pp
Apertium mailing list: https://lists.sourceforge.net/lists/listinfo/apertium-stuff

```
apertium/apertium-genvrdix.1
```
.Dd December 5, 2022
.Dt APERTIUM-GENVRDIX 1
.Os Apertium
.Sh NAME
.Nm apertium-genvrdix
.Nd dictionary reversal generator for Apertium
.Sh SYNOPSIS
.Nm apertium-genvrdix
.Op Ar rule_file
.Ar bin_file
.Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-genvrdix
is a script that generates a reversed dictionary
from a bidirectional dictionary.
The resulting dictionary will be monodirectional.
.Pp
.Ar rule_file
is a text file containing a list of rules
which will be used to determine how to reverse the dictionary.
The format of this file is described in
.Sx FILES .
.Pp
.Ar bin_file
is the compiled bidirectional dictionary
.Pq a .bin file .
.Pp
.Ar output_file
is the name of the reversed dictionary file.
If the name is not specified, the file will be named
.Pa reversed.dix .
.Sh FILES
.Bl -tag -width Ds
.It Ar rule_file
A text file containing a list of rules.
.Pp
The format of the file is as follows:
.Bd -literal -offset indent
paradigm_name	action
.Ed
.Pp
Where
.Ar paradigm_name
is the name of a paradigm in the bidirectional dictionary, and
.Ar action
is one of the following:
.Bl -tag -width Ds
.It Cm LR
The entries in the paradigm will be included only in the left-to-right
dictionary.
.It Cm RL
The entries in the paradigm will be included only in the right-to-left
dictionary.
.El
.Pp
The file can also contain comments, which are lines starting with
.Ql # .
.El
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-genvdix 1 ,
.Xr apertium-genvldx 1
.Sh COPYRIGHT
Copyright Â© 2022 Apertium
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Apertium wiki: https://wiki.apertium.org
.Pp
Apertium bugtracker: https://github.com/apertium/apertium/issues
.Pp
Apertium mailing list: https://lists.sourceforge.net/lists/listinfo/apertium-stuff

```
apertium/apertium-despptx.1
```
.Dd March 21, 2006
.Dt APERTIUM-DESPPTX 1
.Os Apertium
.Sh NAME
.Nm apertium-despptx
.Nd PPTX format processor for Apertium
.Sh SYNOPSIS
.Nm apertium-despptx
.Op Fl hin
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-despptx
is an PPTX format processor.
Data should be passed through this processor before being piped to
.Xr lt-proc 1 .
The program takes input in the form of an PPTX document
and produces output suitable for processing with
.Xr lt-proc 1 .
Format information (newlines, tabs, etc.) is enclosed in brackets so that
.Xr lt-proc 1
treats it as whitespace between words.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.It Fl i
Makes the addition of trailing sentence terminator
.Pq Ql \&.
unconditional, often leading to duplicates.
.It Fl n
Suppresses the addition of a trailing sentence terminator.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "generoso" | apertium-despptx | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-desrtf 1 ,
.Xr apertium-destxt 1 ,
.Xr apertium-repptx 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-validate-acx.1
```
.Dd March 21, 2006
.Dt APERTIUM-VALIDATE-ACX 1
.Os Apertium
.Sh NAME
.Nm apertium-validate-acx
.Nd complex character attributes file validator for Apertium
.Sh SYNOPSIS
.Nm apertium-validate-acx
.Ar input_file
.Sh DESCRIPTION
.Nm apertium-validate-acx
is a script that checks the validity of a set of rules which define
the transliteration relationship between simple and complex characters
in a dictionary against the apertium ACX RNG using the
.Xr xmllint 1
utility.
.Sh COPYRIGHT
Copyright Â© 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-deslatex.1
```
.Dd March 21, 2006
.Dt APERTIUM-DESLATEX 1
.Os Apertium
.Sh NAME
.Nm apertium-deslatex
.Nd LaTeX format processor for Apertium
.Sh SYNOPSIS
.Nm apertium-deslatex
.Op Fl hino
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-deslatex
is an LaTeX format processor.
Data should be passed through this processor before being piped to
.Xr lt-proc 1 .
The program takes input in the form of a LaTeX document
and produces output suitable for processing with
.Xr lt-proc 1 .
Format information (newlines, tabs, etc.) is enclosed in brackets so that
.Xr lt-proc 1
treats it as whitespace between words.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl h , Fl Fl help
Display this help.
.It Fl i
Makes the addition of trailing sentence terminator
.Pq Ql \&.
unconditional, often leading to duplicates.
.It Fl n
Suppresses the addition of a trailing sentence terminator.
.It Fl o
Inserts a "❡" (U+2761 CURVED STEM PARAGRAPH SIGN ORNAMENT) before
"&#10;" (U+000A LINE FEED) characters to preserve them in the output.
.El
.Sh EXAMPLES
You could write the following to show how the word
.Dq generoso
is analysed:
.Dl echo "generoso" | apertium-deslatex | lt-proc ca-es.automorf.bin
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-desrtf 1 ,
.Xr apertium-destxt 1 ,
.Xr apertium-postlatex 1 ,
.Xr apertium-postlatex-raw 1 ,
.Xr apertium-prelatex 1 ,
.Xr apertium-relatex 1 ,
.Xr lt-proc 1
.Sh COPYRIGHT
Copyright © 2005, 2006 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-tagger-apply-new-rules.1
```
.Dd February 28, 2007
.Dt APERTIUM-TAGGER-APPLY-NEW-RULES 1
.Os Apertium
.Sh NAME
.Nm apertium-tagger-apply-new-rules
.Nd rule-based POS tagger training tool for Apertium
.Sh SYNOPSIS
.Nm apertium-tagger-apply-new-rules
.Fl Fl file Ar bidix
.Op Fl Fl clear
.Ar filein
.Ar fileout
.Sh DESCRIPTION
.Nm apertium-tagger-apply-new-rules
is used to forbid and enforce rules which are applied to the given HMM parameters.
.Pp
Note that the TSX file provided with
.Fl Fl tsxfile
.Em must
be equal, in terms of label definitions, to the one used when training the HMM
parameters that are to be modified.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl x , Fl Fl tsxfile Ar file_name
File containing the rules to apply
.It Fl i , Fl Fl filein Ar file_name
File containing the HMM parameter to be modified
.It Fl o , Fl Fl fileout Ar file_name
File to which the modified HMM will be written
.El
.Sh SEE ALSO
.Xr apertium 1 ,
.Xr apertium-tagger 1
.Sh COPYRIGHT
Copyright Â© 2005\(en2007 Universitat d'Alacant / Universidad de Alicante.
This is free software.
You may redistribute copies of it under the terms of
.Lk https://www.gnu.org/licenses/gpl.html the GNU General Public License .
.Sh BUGS
Many... lurking in the dark and waiting for you!
Apertium project is currently moving to GitHub at
.Lk https://github.com/apertium .
.Pp
If you find a duplicate issue, or Apertium project has not yet moved to GitHub,
please report it to
.Lk https://github.com/apertium/apertium/issues .

```
apertium/apertium-unformat.1
```
.Dd March 21, 2006
.Dt APERTIUM-UNFORMAT 1
.Os Apertium
.Sh NAME
.Nm apertium-unformat
.Nd unformatted text extractor for Apertium
.Sh SYNOPSIS
.Nm apertium-unformat
.Op Fl f Ar format
.Op Ar input_file Op Ar output_file
.Sh DESCRIPTION
.Nm apertium-unformat
is the application responsible for extracting unformatted text
from any RTf, HTML, or other kind of formatted document.
.Sh OPTIONS
.Bl -tag -width Ds
.It Fl f Ar format
Specifies the format of the input and output files which can have
these values:
.Bl -bullet
.It
.Ar txt
.Pq Dv default value
