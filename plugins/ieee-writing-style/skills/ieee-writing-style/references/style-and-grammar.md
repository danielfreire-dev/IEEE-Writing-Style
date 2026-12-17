# IEEE Writing Style, Math, Layout & Grammar (Sections II.E–III.A)

Reference derived from the *IEEE Editorial Style Manual for Authors* (Updated 29 July 2024), Sections II.E, II.F, and III.A.

---

## 1. Acronyms, Spelling, Trademarks & Plurals

- **Acronyms:** Define on first appearance in the **Abstract** AND on first appearance in the **body** as `full phrase (ACRONYM)`. Terms marked with `*` in [acronyms-and-spelling.md](acronyms-and-spelling.md) *must* be defined on first use; unmarked terms in that table may be used without definition. Terms defined in `NOMENCLATURE` need not be redefined in text (unless a section heading consists solely of acronyms).
- **Indefinite Articles with Acronyms:** Match the spoken sound of the first letter (`an FCC regulation`, `a BRI`).
- **Spelling:** Use American English matching the **first** main entry in *The Merriam-Webster Dictionary*. Convert British spellings (`behaviour` -> `behavior`, `centre` -> `center`, `polarisation` -> `polarization`, `analogue` -> `analog`, `gauge` not `gage`).
- **Trademarks:** Omit `™` and `®` symbols in running text. Capitalize only the first letter of the trademarked name. Optionally attach a footnote on first mention (`Trademarked.` or `Registered trademark.`).
- **Plurals:**
  - Units of measure take `s` when written out (`3 mils`, `3 bits/s` not `3 bit/s`).
  - Acronyms and calendar years take **no apostrophe** (`FETs`, `1990s`, `1980s`).

---

## 2. Hyphenation & Dashes

### Hyphenation Rules
1. Follow Appendix B ([acronyms-and-spelling.md](acronyms-and-spelling.md)), Grammar Rules 10–16 below, and *Merriam-Webster* (never use the *IEEE Standards Dictionary* for hyphenation—use it only for definitions/acronyms).
2. **Consistency within an article** is paramount.
3. Hyphenate compound modifiers **before** a noun when the first word modifies the second and together they modify the third (`a high-frequency signal`, `a second-order equation`, `a 42-foot-long boat`, `40-Gb/s data signal`, `40-nm-long saturable absorber`).
4. Do **not** hyphenate predicate adjectives **after** the noun (`the plan was well prepared`, `his boat was 42 feet long`, `...is well known`, `...is second order`).
5. **Exceptions (no hyphen even before a noun):**
   - Adverbs ending in `-ly` (`a slowly varying signal`).
   - Comparatives and superlatives (`a higher order equation`, `a worst case value`, `nearest neighbor method`).
   - Independent modifiers (`a tall water tower`, `a hot metal cylinder`).
   - Chemical compounds (`sodium chloride crystals`).
6. Hyphenate compound verbs (`arc-weld`, `freeze-dry`) and their participial adjectives (`arc-welded`, `freeze-dried`), but keep phrasal verbs open (`set up`, `break down`, `read out`) while their noun/adjective forms are one word or hyphenated (`setup`, `breakdown`, `readout`).

### En Dash (`–`), Em Dash (`—`), and Two-Em Dash
- **En dash (`–`)** stands for *to*, *through*, or *and*:
  - Number/page/reference/date ranges: `pp. 10–15`, `1984–1990`, `10–20 cm`.
  - Paired opposites/relationships/eponyms: `input–output`, `voltage–current curve`, `analog–digital converter`, `Jones–Smith theorem`, `Runge–Kutta`, `Sturm–Liouville`.
  - Alloys and chemical mixtures: `Ni–Al–Si`, `He–Ne laser`.
  - **Rule with `from`:** Write `ranges from 5 to 50 times` (never `from 5–50`).
- **Em dash (`—`)** marks a suspension of sense or a parenthetic aside within a sentence (closed up with no spaces in standard US/IEEE typesetting).

---

## 3. Grammar, Contractions, Capitalization & Dates

- **Subject–Verb Agreement:**
  - `A number of samples were taken...` (plural) vs. `A number N ... is chosen...` (singular).
  - `The data were collected...` (`data` is **always plural** in IEEE style).
  - `A series of tests was run...` (`a series` is singular).
  - `Some (all, half) of it is...` vs. `Some of them are...` Use `all of` before pronouns (`all of these`) or singular nouns; use `all` before plural/collective nouns.
  - Quantities as units: `Three volts were applied...`, `Four grams were added...`.
- **Contractions:** Forbidden in technical prose (`don't` -> `do not`, `can't` -> `cannot`). Exceptions: established technical terms such as `don't care`, `best-case`, `worst-case`.
- **Capitalization:** Minimize capitalization in body text. Capitalize only proper names in laws/theorems (`Abel's theorem`, `Newton's first law`). Computer commands appear in small caps; programming languages use standard mixed case (`Java`, `LISP`, `PERL`). Capitalize `Earth` when referring to the planet.
- **Dates:** Use **international date format** with spelled-out months in body text (`4 June 2002`, `23–31 October 2019`, `3 November 2021–4 December 2021`). (Reference list dates follow IEEE Reference Style.)

---

## 4. Numbers, Percentages, Ranges & Units

- **Percentages:** Use numerals + `%`, repeating `%` on every item in lists and ranges (`2%`, `20%–30%`).
- **Decimals:** Use a leading zero before the decimal point (`0.25`, `0.8`) and omit trailing zeros after the last significant digit (write `0.8`, not `0.80` unless precision dictates).
- **Large Numbers:** Use **thin spaces** (not commas) for 5+ digits (`62 000`, `100 000`), and no separator for 4 digits (`4000`).
- **Numerals vs. Words:** Always use numerals with units (`2 A`, `3.05 mm`). Without units, spell out numbers below 11 (`one` through `ten`) and use numerals for 11+, unless starting a sentence or grouped in a mixed phrase (`gives 7 to 13 times more`).
- **Ordinals:** Write `zeroth`, `first`, `nth`, `(k + 1)th` (never `1st`, `2nd`, `(k + 1)st`).
- **Units in Text:**
  - Spell out units without quantities (`where noise is given in decibels`).
  - Use a **regular space** (not a thin space) between number and unit (`2 A`).
  - **Ranges with units:** Do not repeat the unit when identical (`40–50 mm`, `2 × 5 cm`); include both when units differ (`50 inches to 7 feet`).
  - Use `µm` / `micrometer` (never `micron`/`µ`), `submicrometer` (never `submicron`), `Hz` (never `cps`, `c/s`, `cycle`).
  - Use `/` for `per` where clear (`16 samples/s`). Use `$` instead of `dollars`.

---

## 5. Math, Equations & General Layout

### Math Typography
1. Variables are *italic*; vectors are ***bold italic***. Do not surround inline variables with commas.
2. Function names (`sin`, `cos`, `exp`, `log`, `arg`, `det`, `max`, `min`, `Re`, `Im`, `Pr`), units, full words, and multi-letter descriptive subscripts (`in`, `out`, `av`) are **roman** (upright). Single-letter abbreviations in subscripts may be italic if consistent.
3. Distinguish italic *l* / *o* from `1` / `0`.
4. Use `[0, 1)` interval notation carefully.
5. Inline fractions may be shilled with parentheses for clarity: `[(c - d)/(k + 4)]`. Long exponential superscripts can be brought inline as `exp[-(jωt)xyzk]`.
6. **Ellipses:**
   - Baseline dots with commas: `x1, x2, ..., xn` and `y = 0, 1, 2, ...` (note trailing comma before ellipses).
   - Centered dots with operators: `x1 + x2 + ··· + xn`.
   - Adjacent factors: `x1 x2 ··· an`.
7. **Conditions in Displayed Equations:** Separate main expression and condition with a comma or parentheses and a **two-em space** (no comma before `∀`).
8. **Compound Units:** Use center dot for multiplication (`4 V · s`), slash or negative exponents for division (`cm/s² = cm · s⁻²`, `g/(cm · s)` or `g · cm⁻¹ · s⁻¹`).
9. **Equation References:** Start of sentence: `Equation (1) shows...`; mid-sentence: `in (1)`.
10. **Equation Punctuation & Numbering:** End an equation with a period if it concludes a sentence; use a lead-in colon only after a complete clause (`where we had the following:`). Remove trailing commas unless grammatically required by the enclosing sentence. Number consecutively (or per-section `(1.1)` / appendix `(A1)` if journal permits), flush right on the last line of the equation.

### General Layout Rules
1. Place figures and tables at the **tops of columns** as close after their first text mention as possible.
2. Figures and tables progress **vertically**, not horizontally, on pages.
3. Footnotes appear at the **bottom of the column** where first cited.

---

## 6. Rules of Grammar (Section III.A) & Confused Words

### Key Grammar Rules
1. **Possessives:** Add `'s` to singular nouns (`Avogadro's theorem`) unless ending in `s` (`Burns' theorem`). Possessive pronouns (`its`, `hers`, `ours`, `yours`, `theirs`) take no apostrophe (`its losses`, vs. `it's` = `it is`).
2. **Serial (Oxford) Comma:** Always use a comma before `and`, `or`, `nor` in a series of 3+ terms.
3. **Parenthetic Expressions & Clauses:** Enclose parenthetic phrases in paired commas (`Improvement, as shown in Fig. 1, is...`). Punctuate `etc.`, `i.e.`, `e.g.` as parenthetic (`cables, transformers, etc., are needed`).
   - **Restrictive (`that`) vs. Nonrestrictive (`which`):** Restrictive clauses take `that` (no commas); nonrestrictive clauses take `which` surrounded by commas.
4. **Semicolons:** Join independent clauses without a conjunction, or before conjunctive adverbs (`however`, `moreover`, `therefore`, `consequently`, `otherwise`, `nevertheless`, `thus`).
5. **Colons:** Use after an independent clause to introduce a list.
6. **Quotation Marks:** Periods and commas go **inside** quotation marks; colons and semicolons go **outside**. Use single quotes for quotes inside quotes. Set direct quotes in roman type (never italic).
7. **Double Parentheses:** Avoid `(see (10))` in prose; use `[see (10)]` (keep nested parentheses inside math expressions).
8. **No Commas Between Cumulative Adjectives:** `a planar equiangular spiral antenna`.

### Words Often Confused
- **Affect / Effect:** *Affect* = verb (to modify). *Effect* = noun (result) or verb (to cause/bring about).
- **Alternate / Alternative:** *Alternate* = substitute. *Alternative* = choice.
- **Among / Between:** *Among* = >2 collectively. *Between* = >2 considered individually (or 2).
- **Compare to / Compare with:** *Compare to* = point out resemblances between different objects. *Compare with* = examine similarities and differences between like objects.
- **Compose / Comprise:** *Compose* = make up (`a set composed of members`). *Comprise* = consist of / be formed by (`a set comprising members`; `members comprising a set`).
- **Farther / Further:** *Farther* = physical distance. *Further* = degree/quantity/addition.
- **Fewer / Less:** *Fewer* = countable plural nouns (`fewer tubes`). *Less* = uncountable mass/abstract nouns (`less air`).
- **Imply / Infer:** *Imply* = suggest indirectly. *Infer* = deduce from evidence.
- **Number / Amount:** *Number* = countable items (`a large number of people`). *Amount* = uncountable mass (`a large amount of water`).
- **Principal / Principle:** *Principal* = main/chief (adj). *Principle* = rule/law (noun).
- **Precede / Proceed:** *Precede* = come before. *Proceed* = continue/advance.
- **That / Which:** *That* = restrictive (defining). *Which* = nonrestrictive (nondefining, with commas).
