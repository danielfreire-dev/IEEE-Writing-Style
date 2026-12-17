# IEEE Writing Style (`ieee-writing-style`)

An Agent Skill and cross-platform plugin for **Claude Code** and **OpenAI Codex** marketplaces that guides drafting, copyediting, formatting, and auditing manuscripts for **IEEE Transactions, Journals, and Letters**, based on the *IEEE Editorial Style Manual for Authors* (Updated 29 July 2024).

## Features

- **Article Structure & Front Matter:** Section order, title capitalization, bylines, ORCIDs, IEEE membership grades, multi-paragraph first footnotes (dates, grants, co-first/equal contribution, IRB/animal research, affiliations, DOIs), single-paragraph 150–250 word abstracts, alphabetical Index Terms, Note to Practitioners, Nomenclature, and 4-level headings.
- **Compliance & Editorial Policies:** AI-generated content disclosure in `ACKNOWLEDGMENT`, prohibition of the "Lena image" (effective 1 April 2024), copyrighted graphic permissions, and author biographies/squibs.
- **Citations, Figures, Tables & Math:** IEEE bracketed citation syntax (`[1]`, `[1, Fig. 2]`, `[1, eq. (8)]`), `Fig.` and `TABLE I` rules, equation numbering/punctuation, upright function names, thin spaces in 5+ digit numbers, and SI units/prefixes.
- **Grammar, Spelling & Hyphenation:** *Merriam-Webster* American English, no contractions, serial commas, en/em dashes, international dates, and comprehensive acronym/hyphenation/unit tables.
- **Inclusive Language:** People-first language and IEEE Thesaurus preferred terminology (`blocklist`, `access list`, `closed box`, `glass box`, `primary/secondary`, `autonomous vehicles`).

## Repository Structure

```text
.
├── .agents/plugins/marketplace.json           # OpenAI Codex marketplace catalog
├── .claude-plugin/marketplace.json            # Claude Code marketplace catalog
├── plugins/ieee-writing-style/
│   ├── .claude-plugin/plugin.json             # Claude Code plugin manifest
│   ├── .codex-plugin/plugin.json              # OpenAI Codex plugin manifest
│   ├── skills/ieee-writing-style/
│   │   ├── SKILL.md                           # Canonical Agent Skill (agentskills.io)
│   │   └── references/
│   │       ├── article-structure.md
│   │       ├── style-and-grammar.md
│   │       ├── acronyms-and-spelling.md
│   │       ├── units-and-symbols.md
│   │       └── inclusive-language.md
│   ├── CITATION.cff
│   ├── LICENSE
│   ├── PRIVACY.md
│   └── README.md
├── CITATION.cff
├── LICENSE
├── PRIVACY.md
└── README.md
```

## Installation

### Claude Code (Plugin Marketplace)
```text
/plugin marketplace add danielfreire-dev/IEEE-Writing-Style
/plugin install ieee-writing-style@ieee-writing-style-marketplace
```
To validate locally before publishing:
```bash
claude plugin validate ./plugins/ieee-writing-style
```

### OpenAI Codex (Plugin Marketplace / Local Repo)
Codex discovers plugins from `.agents/plugins/marketplace.json` and `plugins/ieee-writing-style/.codex-plugin/plugin.json`. Add this repository as a marketplace or install the `ieee-writing-style` plugin from the repository's `.agents/plugins/marketplace.json`.

### Universal Agent Skills CLI (`agentskills.io`)
Works across Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, and Antigravity:
```bash
npx skills add danielfreire-dev/IEEE-Writing-Style
```

## Example Prompts

- `"Review this IEEE Transactions paper draft against the IEEE Editorial Style Manual."`
- `"Format my title, byline, first footnote, abstract, and Index Terms in IEEE style."`
- `"Check this LaTeX manuscript for IEEE hyphenation, SI units, math typography, and inclusive language."`

## Data & Privacy Disclosure

This plugin contains **only static Markdown instruction and reference files**:
- **No executable scripts, hooks, or MCP servers** are included or executed.
- **No network requests, telemetry, analytics, or external data transmissions** occur.
- **No credentials or tokens** are requested or stored.

See [PRIVACY.md](PRIVACY.md) for the full Privacy Policy.

## Citation

Machine-readable citation metadata is provided in [CITATION.cff](CITATION.cff) (compatible with GitHub's **Cite this repository** sidebar).

### IEEE Style
> D. Freire, "IEEE Writing Style Agent Skill and Plugin," v1.0.0, Dec. 2026. [Online]. Available: https://github.com/danielfreire-dev/IEEE-Writing-Style

### Underlying Editorial Standard
> IEEE Publishing Operations, *IEEE Editorial Style Manual for Authors*, Piscataway, NJ, USA: IEEE, Jul. 29, 2024.

### BibTeX
```bibtex
@software{freire2026ieee_writing_style,
  author  = {Freire, Daniel},
  title   = {{IEEE Writing Style Agent Skill and Plugin}},
  version = {1.0.0},
  year    = {2026},
  month   = dec,
  url     = {https://github.com/danielfreire-dev/IEEE-Writing-Style},
  license = {Apache-2.0}
}

@manual{ieee2024editorial_style,
  title        = {{IEEE Editorial Style Manual for Authors}},
  organization = {IEEE Publishing Operations},
  address      = {Piscataway, NJ, USA},
  month        = jul,
  year         = {2024},
  note         = {Updated 29 July 2024}
}
```

## License & Attribution

- The skill, plugin manifests, and documentation in this repository are licensed under the [Apache License 2.0](LICENSE).
- The editorial guidelines summarized herein are based on the *IEEE Editorial Style Manual for Authors* (Updated 29 July 2024), © 2024 IEEE. IEEE is a registered trademark of the Institute of Electrical and Electronics Engineers, Inc.; this project is an independent author-assistance tool and is not officially endorsed by IEEE.
