---
name: ieee-writing-style
description: >-
  Write, edit, format, and review manuscripts for IEEE Transactions, Journals,
  and Letters according to the IEEE Editorial Style Manual for Authors (Updated
  29 July 2024). Use whenever the user asks to draft, copyedit, proofread,
  format, or audit an IEEE paper, LaTeX manuscript, abstract, title, byline,
  first footnote, section headings, references, figures/tables, equations,
  units, author biography, or inclusive terminology.
license: Apache-2.0
metadata:
  author: Daniel Freire
  version: "1.0.0"
  source: IEEE Editorial Style Manual for Authors (Updated 29 July 2024)
---

# IEEE Editorial Style Guide

Apply the house style defined in the *IEEE Editorial Style Manual for Authors* (IEEE Publishing Operations, updated 29 July 2024) to IEEE Transactions, Journals, and Letters manuscripts.

> For grammar and usage questions not covered by the IEEE manual, defer to *The Chicago Manual of Style* and the first spelling entry in *The Merriam-Webster Dictionary*.

## Editing Philosophy

Follow IEEE's editorial principle (Section I-C):
1. **Preserve technical meaning and author voice.** Perform a mechanical and stylistic edit—fix grammar, consistency, omissions, spelling, punctuation, math formatting, and inclusive language without altering technical claims.
2. **Flag ambiguities instead of guessing.** If a correction could change technical intent (e.g., an undefined symbol, missing unit, ambiguous equation punctuation, or missing funding/IRB details), mark it clearly for the author to confirm.
3. **Choose the right mode:**
   - **Drafting mode:** Structure sections in IEEE order and apply all formatting, typography, and citation conventions from the start.
   - **Review / Copyedit mode:** Audit the manuscript section by section, report concrete style violations with exact line/quote locations, and provide corrected rewrites.

## Progressive Disclosure: Reference Files

Load these reference files on demand when the task touches those areas:

- **[references/article-structure.md](references/article-structure.md)** — Canonical section order, title capitalization, bylines/ORCID/membership grades, first footnote (3+ paragraphs, dates, co-first/equal contribution, funding, human/animal research, affiliations, supplementary/color DOI), abstract, index terms, note to practitioners, nomenclature, 4-level section headings, theorems/proofs, drop caps, appendixes, acknowledgment (including AI-generated content disclosure), reference citation rules, figure/table captions (including the Lena image ban and copyright reuse), biographies/squibs, footnotes, lists (`run-in`, `displayed`, `where`), dedication, note added in proof, and other paper types (Editorials, Brief/Short Papers, Letters, Comments & Replies, Corrections/Errata/Addendums, Book Reviews, Obituaries).
- **[references/style-and-grammar.md](references/style-and-grammar.md)** — Acronyms, American English spelling, trademarks, plurals, hyphenation rules, en/em dashes, subject–verb agreement, contractions, capitalization, international dates, percentages/decimals, ranges with units, math formatting/ellipses/conditions/compound units/punctuation, displayed equations, layout rules, Rules of Grammar (1–16), and Words Often Confused.
- **[references/acronyms-and-spelling.md](references/acronyms-and-spelling.md)** — Complete Appendix A list of common acronyms/abbreviations (marking `*` terms that must be defined on first text use) and Appendix B common hyphenations and misspellings.
- **[references/units-and-symbols.md](references/units-and-symbols.md)** — Complete Appendix C Table of Units and Quantity Symbols, SI prefixes, and Appendix D Miscellaneous Alphabetical Abbreviations, Acronyms, and Symbols (`fn`, `s`, `u`, `*`).
- **[references/inclusive-language.md](references/inclusive-language.md)** — Appendix E Inclusive Language Guide (people-first language, preferred IEEE Thesaurus technical terms, and full replacement table).

## Core High-Impact Rules (Always Check)

### 1. Manuscript Order & Front Matter
- **Standard section order:** 1) Title Page (title, byline, membership, first footnote), 2) Abstract, 3) Index Terms, 4) Nomenclature (optional), 5) Introduction, 6) Body, 7) Conclusion, 8) Appendix(es), 9) Acknowledgment, 10) References, 11) Photographs and Biographies.
- **Title:** Capitalize nouns, pronouns, adjectives, verbs, adverbs, subordinating conjunctions (`If`, `Because`, `That`, `Which`), and prepositions with 4+ letters (`Before`, `From`, `Through`, `With`, `Versus`, `Among`, `Under`, `Between`, `Without`). Lowercase articles (`a`, `an`, `the`), coordinating conjunctions (`and`, `but`, `for`, `or`, `nor`), and short prepositions unless first or last word. Use `DC` (not `dc`) and `ON-OFF` (regular caps, not small caps). Discourage detailed equations in titles.
- **Byline & Membership:** Omit titles/affiliations in the byline; no comma before `Jr.`, `Sr.`, or Roman numerals (`K. S. Snyder Jr.`). Match full name and IEEE membership grade (`Student Member`, `Graduate Student Member`, `Associate Member`, `Member`, `Senior Member`, `Fellow`, and `Life ...` equivalents; never `Affiliate Member`) identically between byline and biography. Request ORCID for all authors; required for corresponding author.
- **First Footnote:** Unnumbered, at least 3 paragraphs (or 4 if Human/Animal Research blurb applies). All financial support goes in Paragraph 1 (not Acknowledgment, except exact OA funding statements when requested). Paragraph 1 ends with `(Shanjin Fan and Shiyuan Fan contributed equally to this work.)` or `(X and Y are co-first authors.)` before `(Corresponding author: Name.)` in italics. Use USPS state codes with no comma between state, ZIP, and `USA` (e.g., `Piscataway, NJ 08854 USA`).
- **Abstract & Index Terms:** Abstract must be **one single paragraph**, **150 to 250 words**, standalone, with **no numbered equations, no numbered reference citations, and no footnotes**. Variables are lightface italic; numbers/units remain bold (where styled). Follow with `Index Terms—` in **alphabetical order**, capitalizing only the first term (plus terms capitalized in text), spelling out acronyms followed by `(ACRONYM)`.

### 2. Headings, Sections & Citations
- **Four heading levels:**
  1. Primary: Centered Roman numeral (`I. INTRODUCTION`), singular `INTRODUCTION`, `CONCLUSION`, `ACKNOWLEDGMENT` (no `e` after `g`), `REFERENCES` (last two unnumbered).
  2. Secondary: Flush left, italic, title case (`A. Formal Frameworks`).
  3. Tertiary: 1-em indent, run-in, italic, title case, ending with colon (`1) Sophisticated Local Control: ...`).
  4. Quaternary: 2-em indent, run-in, italic, sentence case, ending with colon (`1a) Communication policies: ...`).
- **In-text section references:** Always write `Section II`, `Section II-A`, or `Section II-A1` (never `Subsection`, and no period between `II-A` and `1`).
- **In-text citations:** One reference per number (never bundle multiple works under one `[N]`). Write `in [1]`, not `in reference [1]`, and avoid `In Smith [1]` unless the author's name is grammatically integral (`Smith [1] showed...`). Never cite dates as identifiers. Use IEEE cross-reference notation: `[1, Fig. 2]`, `[1, eq. (8)]`, `[1, Sec. IV]`, `[1, Th. 4.2]`, `[1, Ch. 3]`.
- **Figures & Tables:** Cite in strict numerical order on first mention. Always abbreviate `Fig.` in text (even at the start of a sentence: `Fig. 1 shows...`) and captions (`Fig. 1.   Caption text.`), using singular `Fig.` even for `Fig. 1(a) and 1(b)`. Table captions use `TABLE I` (Roman numerals) centered above the table with descriptive text centered below, **no trailing period**, and avoid starting captions with `A`, `An`, or `The`.
- **Prohibited image:** Do **not** accept or include the "Lena image" (effective 1 April 2024).
- **AI-Generated Content Disclosure:** Any AI-generated content (text, figures, images, code) must be disclosed in `ACKNOWLEDGMENT` (written in the third person), naming the AI system, specific sections, and level of use (routine grammar/editing enhancement is outside the policy, though disclosure is recommended).

### 3. Language, Mechanics & Math
- **Spelling & Contractions:** Use American English per the first entry of *Merriam-Webster* (e.g., `behavior`, `center`, `polarization`, `modeling`, `appendixes`, `formulas`). Never use contractions (`don't`, `can't` -> `do not`, `cannot`), except established terms like `don't care`.
- **Acronyms:** Define on first use in the Abstract **and** first use in the body (`full term (ACRONYM)`), unless defined in Nomenclature (though still define if a section heading is only acronyms). Plurals take no apostrophe (`FETs`, `1990s`).
- **Punctuation & Dashes:** Use the **serial (Oxford) comma** in lists of 3+ items. Punctuation goes inside quotation marks, except colons and semicolons. Avoid double parentheses in text: `(see (10))` -> `[see (10)]`. Use an **en dash (`–`)** for ranges (`10–20 cm`, `pp. 10–15`), paired opposites/relations (`input–output`, `voltage–current`), joint names (`Jones–Smith theorem`), and alloys (`Ni–Al–Si`); use `from X to Y` (never `from X–Y`).
- **Dates, Numbers & Percentages:** International date format in body text (`4 June 2002`, `23–31 October 2019`). Repeat `%` in lists/ranges (`20%–30%`). Use thin spaces (not commas) for 5+ digit numbers (`62 000`, `100 000`, but `4000`). Spell out numbers below 11 when not paired with units (`7 to 13 times`, `3 V`). Always write `0.25` (leading zero, no trailing zeros like `0.80` unless significant). Use `zeroth`, `first`, `nth`, `(k + 1)th` (not `1st`, `2nd`).
- **Units & Math:** Regular space between number and unit (`2 A`, `3.05 mm`); hyphenate only as compound adjectives (`10-kV voltage`, `5-in-thick glass`). Use `Hz` (not `cps`/`cycle`), `µm` / `micrometer` (not `micron`), `b/s` (not `bps`), `r/min` (not `rpm`), `lb/in²` (not `psi` unless `psia`/`psig` also appear). Variables in italic, vectors in bold italic, function names/units/word subscripts in roman (`sin`, `exp`, `V_in`). At start of sentence write `Equation (1)`; in text write `(1)`.
- **Inclusive Language:** Use people-first language and IEEE Thesaurus preferred terms (`blocklist` not `blacklist`, `access list` not `whitelist`, `closed box`/`glass box` not `black box`/`white box`, `primary/secondary` or `leader/follower` not `master/slave`, `autonomous vehicles` not `unmanned vehicles`, `C.E.`/`B.C.E.` not `A.D.`/`B.C.`).

## Review Output Checklist

When reviewing a manuscript, organize findings into:
1. **Structural & Front-Matter Issues** (order, title, byline/ORCID, first footnote, abstract word count/paragraph/citations, index terms, headings, AI disclosure, Lena image check)
2. **References, Figures, Tables & Equations** (citation numbering, cross-reference syntax, `Fig.`/`TABLE` formatting, equation numbering and punctuation)
3. **Grammar, Spelling, Hyphenation & Units** (American spelling, contractions, serial commas, en/em dashes, SI units, thin spaces, acronyms)
4. **Inclusive Language** (flagged terms with IEEE Thesaurus / manual replacements)
5. **Corrected Excerpts / Suggested Diffs** (ready-to-paste text or LaTeX fixes, noting any items requiring author confirmation)
