# Mardo Plugins

Official plugins and Starter Packs for **[Mardo](https://mardo.app/)** (requires Mardo `1.2.0+`), the native macOS Markdown viewer and editor.

Browse the live catalog and install individual plugins or Starter Packs with one click at **[mardo.app/plugins](https://mardo.app/plugins/)** (no Terminal required).

## Core plugins (actively maintained)

These are the six flagship plugins we focus on day-to-day and actively maintain with close attention.

| Plugin | ID | Scope | Description | CLI install |
| --- | --- | --- | --- | --- |
| [**File Explorer**](https://github.com/mardo-plugins/explorer) | `mardo.explorer` | `app` | 120 Hz native project tree with live Markdown & image preview, Apple Notes / VS Code / Obsidian navigation modes, folder CLI launch, and full file management. | `mardo plugin install mardo.explorer` |
| [**Callouts**](https://github.com/mardo-plugins/callouts) | `mardo.callouts` | `editor` | Native Obsidian callouts with custom titles, clickable folding, [! autocomplete and a command to convert selected lines. *(Mardo 1.2.9+)* | `mardo plugin install mardo.callouts` |
| [**Git Heat**](https://github.com/mardo-plugins/git-heat) | `mardo.git-heat` | `editor` | Uncommitted Git diff bars and live edit-churn thermal glow inside the line-numbers gutter — hot areas brighten as you revise them before committing, drawn natively with zero WebKit. *(Mardo 1.2.9+)* | `mardo plugin install mardo.git-heat` |
| [**JSX**](https://github.com/mardo-plugins/jsx) | `mardo.jsx` | `editor` | Runs the JSX in MDX documents in place, live as you write: components from the document, its imports, and mdx-components.jsx. | `mardo plugin install mardo.jsx` |
| [**Large Super Search**](https://github.com/mardo-plugins/large-super-search) | `mardo.large-super-search` | `app` | Indexed search for multi-gigabyte logs, NDJSON, JSON, CSV, and text files with a live indexing progress meter and validated persistent indexes. *(Mardo 1.2.8+)* | `mardo plugin install mardo.large-super-search` |
| [**Vi-Lite**](https://github.com/mardo-plugins/vi-lite) | `mardo.vi-lite` | `editor` | Vi-Lite modal editing for Mardo: Normal, Insert, Visual, motions, operators, text objects, counts, session registers, search, and dot repeat. Native AppKit Insert mode, 0 WebKit. *(Mardo 1.2.8+)* | `mardo plugin install mardo.vi-lite` |

## Starter Packs

Curated combinations of official plugins tailored to common workflows — remixable as plain JSON and installable in one click with Mardo `1.2.14+` (`mardo plugin install-pack <slug>`).

- **[Browse all 40 Starter Pack guides on mardo.app/plugins/packs/](https://mardo.app/plugins/packs/)**
- **[Starter Packs repository (`github.com/mardo-plugins/packs`)](https://github.com/mardo-plugins/packs)**

| Workflow group | Packs | Featured examples |
| --- | ---: | --- |
| [**Writing & publishing**](https://github.com/mardo-plugins/packs#writing-and-publishing) | 7 | [Typora Writer Pro](https://mardo.app/plugins/packs/typora-writer-pro/), [Academic LaTeX, BibTeX & Mermaid](https://mardo.app/plugins/packs/academic-latex-bibtex/), [Book Author, Manuscript & EPUB 3.3](https://mardo.app/plugins/packs/book-author-and-epub/) |
| [**Notes & study**](https://github.com/mardo-plugins/packs#notes-and-study) | 8 | [Replace Obsidian on Mac](https://mardo.app/plugins/packs/replace-obsidian/), [Obsidian Power User Pro](https://mardo.app/plugins/packs/obsidian-power-user-pro/), [Modal Vim & Keyboard Power](https://mardo.app/plugins/packs/vim-keyboard-power/) |
| [**Engineering & science**](https://github.com/mardo-plugins/packs#engineering-and-science) | 7 | [Electrical Engineering, RF & Circuit Design](https://mardo.app/plugins/packs/electrical-rf-and-circuit-design/), [STEM Lab Notes & CS](https://mardo.app/plugins/packs/stem-science-and-cs/) |
| [**Data & economics**](https://github.com/mardo-plugins/packs#data-and-economics) | 5 | [Offline Jupyter, Statistics & Markdown Charts](https://mardo.app/plugins/packs/data-science-and-notebooks/), [Data Science, ML Math & Linear Algebra](https://mardo.app/plugins/packs/machine-learning-and-linear-algebra/) |
| [**Software & operations**](https://github.com/mardo-plugins/packs#software-and-operations) | 8 | [Claude Code & AI Plan Review](https://mardo.app/plugins/packs/claude-code-review/), [Multi-GB Log & NDJSON Inspector](https://mardo.app/plugins/packs/multi-gb-logs/) |
| [**Product & design**](https://github.com/mardo-plugins/packs#product-and-design) | 5 | [Product Roadmaps & OKR Planning](https://mardo.app/plugins/packs/product-and-okr-planning/), [Typography, SVG Icons & Vector Design](https://mardo.app/plugins/packs/typography-and-svg-design/) |

## Full official plugin catalog

Beyond the six core plugins above, this organization maintains **227 additional official Floof Logic plugins** (**233 plugins** total) across Obsidian and Typora workflows, academic writing, diagrams, data analysis, software engineering, and specialized domains.

Every plugin in this catalog is an official Floof Logic repository and ships in the live catalog at **[mardo.app/plugins](https://mardo.app/plugins/)**. While the six core plugins above get our most active day-to-day focus, we support the entire catalog and prioritize deeper updates and polish based on what people install, use, and report — if you rely on a plugin here or hit an edge case, please open an issue or pull request in its repository.

- **[Search the live catalog (`mardo.app/plugins`)](https://mardo.app/plugins/)**
- **[Browse Starter Packs (`github.com/mardo-plugins/packs`)](https://github.com/mardo-plugins/packs)**
- **[View all repositories on GitHub (`github.com/orgs/mardo-plugins/repositories`)](https://github.com/orgs/mardo-plugins/repositories)**

<details>
<summary>Browse all 227 additional official plugins (A–Z GitHub links)</summary>

| Plugin | ID | Scope | Description |
| --- | --- | --- | --- |
| [ADR & Changelog Studio](https://github.com/mardo-plugins/adr-changelog) | `mardo.adr-changelog` | `app` | Manage decisions and statuses, audit supersession and plan Keep a Changelog releases with SemVer suggestions. |
| [Advanced Tables](https://github.com/mardo-plugins/advanced-tables) | `mardo.advanced-tables` | `editor` | Edit, sort and transpose Markdown tables, evaluate TBLFM formulas and exchange CSV or TSV with spreadsheets. |
| [Agent Review](https://github.com/mardo-plugins/agent-review) | `mardo.agent-review` | `editor` | Compare revisions with a saved baseline, annotate passages, and copy a structured review prompt for a coding agent. |
| [Airfoil & Flight Studio](https://github.com/mardo-plugins/fluid-aerodynamics-airfoil) | `mardo.fluid-aerodynamics-airfoil` | `editor` | Solve NACA sections with thin-airfoil theory and a vortex panel method. Plot pressure, explore the standard atmosphere and size wing performance offline. |
| [Amortization Lab](https://github.com/mardo-plugins/financial-amortization-lab) | `mardo.financial-amortization-lab` | `editor` | Model loans in exact cents, value dated or periodic cash flows, and forecast SaaS runway. Copy schedules, CSV tables and SVG charts. |
| [Anki Deck](https://github.com/mardo-plugins/anki-deck) | `mardo.anki-deck` | `editor` | Exchange Markdown flashcards with Anki TSV and CrowdAnki JSON, review local media and plan ID-based changes across a vault. |
| [Architecture C4](https://github.com/mardo-plugins/architecture-c4) | `mardo.architecture-c4` | `editor` | Explore Structurizr models at three levels, check dependency cycles and export SVG, Mermaid or Markdown. |
| [ASCII Diagrams](https://github.com/mardo-plugins/ascii-diagrams) | `mardo.ascii-diagrams` | `editor` | Preview ASCII and Unicode architecture diagrams, copy accessible SVG, and wrap or normalize boxes in Markdown. |
| [Asset Manager](https://github.com/mardo-plugins/asset-manager) | `mardo.asset-manager` | `editor` | Audit project media, review alt text and large files, convert embeds, organize images and repair paths after note moves. |
| [B+ Tree Studio](https://github.com/mardo-plugins/database-index-bplustree) | `mardo.database-index-bplustree` | `editor` | Trace B+ tree changes and leaf scans, simulate Bloom filters and compare LSM compaction costs in offline SVG diagrams. |
| [Backlinks & Graph](https://github.com/mardo-plugins/backlinks-graph) | `mardo.backlinks-graph` | `app` | Interactive vault graph, incoming and outgoing links, and unlinked mentions. |
| [Bases](https://github.com/mardo-plugins/bases) | `mardo.bases` | `editor` | Explore project files in local tables, cards and lists with computed properties and summaries. |
| [Bayes & Decision Trees](https://github.com/mardo-plugins/bayes-decision-tree) | `mardo.bayes-decision-tree` | `editor` | Compare posterior probabilities, diagnostic accuracy, A/B experiments and decisions under uncertainty with offline diagrams and Markdown reports. |
| [Beam & Truss Statics](https://github.com/mardo-plugins/beam-statics-fea) | `mardo.beam-statics-fea` | `editor` | Solve beam reactions, shear, moment and deflection or planar truss forces and displacements. Preview and copy annotated SVG diagrams. |
| [Biostatistics Lab](https://github.com/mardo-plugins/epidemiology-biostats-lab) | `mardo.epidemiology-biostats-lab` | `editor` | Audit 2×2 tables, compare censored survival cohorts and pool study effects in Markdown. Copy survival curves and forest plots as standalone SVG. |
| [Board](https://github.com/mardo-plugins/board) | `mardo.board` | `editor` | Shows a document of headings and lists as a board of columns and cards. Drag a card and its line moves in the text. Opens boards made with the Obsidian Kanban plugin. |
| [Book Concordance](https://github.com/mardo-plugins/book-concordance) | `mardo.book-concordance` | `app` | Compile a subject index and check cross-references across Markdown chapters. Export Markdown, HTML or LaTeX, rank words and phrases, or look up a term in context. |
| [Bookmarks & Clipper](https://github.com/mardo-plugins/bookmarks-clipper) | `mardo.bookmarks-clipper` | `app` | Turn saved articles and browser bookmarks into local Markdown notes. Track reading time, progress and duplicate links across a project. |
| [Boolean Logic Studio](https://github.com/mardo-plugins/boolean-sat-horn-2sat) | `mardo.boolean-sat-horn-2sat` | `editor` | Solve formulas and DIMACS CNF, count models, follow contradictory implications and minimize logic with Gray-coded Karnaugh maps offline. |
| [Bracket & Indent Rainbow](https://github.com/mardo-plugins/bracket-rainbow) | `mardo.bracket-rainbow` | `editor` | Color nested brackets by depth, flag mismatches, and highlight the pair at the caret. Optionally tint indentation. |
| [Brewing, Coffee & Fermentation](https://github.com/mardo-plugins/brewing-coffee-fermentation) | `mardo.brewing-coffee-fermentation` | `editor` | Calculate beer gravity, color, bitterness and carbonation, plot coffee extractions and scale sourdough with levain-aware hydration. Copy offline SVG recipe cards. |
| [Bézier & Spline Studio](https://github.com/mardo-plugins/bezier-spline-svg) | `mardo.bezier-spline-svg` | `editor` | Inspect Bézier, Hermite, Catmull–Rom, cubic spline and NURBS paths. Measure length and curvature, preview a curvature comb and copy SVG. |
| [Calendar & Chronology](https://github.com/mardo-plugins/calendar-chronology-iso) | `mardo.calendar-chronology-iso` | `editor` | Compare six calendar systems and Easter dates, plan business days and inspect exact day-count fractions with an inline annual holiday heatmap. |
| [Cellular Automata · Life Studio](https://github.com/mardo-plugins/cellular-automata-life) | `mardo.cellular-automata-life` | `editor` | Simulate elementary rules, Life, Brian’s Brain and Langton’s Ant. Detect periods and motion, then copy crisp SVG figures or Golly RLE offline. |
| [Charts Studio](https://github.com/mardo-plugins/charts-studio) | `mardo.charts-studio` | `editor` | Render Markdown charts, GFM tables and CSV blocks as accessible inline SVG, with box plots, waterfalls, heatmaps and sparklines. |
| [Chess · PGN & SVG](https://github.com/mardo-plugins/chess-pgn-svg) | `mardo.chess-pgn-svg` | `editor` | Replay legal PGN variations, explore FEN positions and copy annotated, reversible vector chess diagrams offline. |
| [CIDR Studio](https://github.com/mardo-plugins/net-cidr-studio) | `mardo.net-cidr-studio` | `editor` | Plan IPv4 and IPv6 subnets in Markdown, audit conflicts and copy an IPAM table or an SVG allocation map. |
| [Circuit Schematic SVG](https://github.com/mardo-plugins/circuit-schematic-svg) | `mardo.circuit-schematic-svg` | `editor` | Inspect SPICE-Lite circuits in Markdown. Solve DC operating points, find Thévenin ports and time constants, and copy annotated SVG schematics or Markdown reports. |
| [Citations](https://github.com/mardo-plugins/citations) | `mardo.citations` | `editor` | Search local BibTeX and CSL-JSON libraries, insert citations, and generate a formatted references section. |
| [Code Studio](https://github.com/mardo-plugins/code-studio) | `mardo.code-studio` | `editor` | Annotate fenced code with titles, line numbers, highlights, diffs and folds. Jump between snippets and copy clean code. |
| [Color Contrast & Palette](https://github.com/mardo-plugins/color-contrast-palette) | `mardo.color-contrast-palette` | `editor` | Audit WCAG and APCA contrast, preview color-vision differences, and export OKLCH ramps, design tokens and SVG swatch cards offline. |
| [Command Toolbar](https://github.com/mardo-plugins/command-toolbar) | `mardo.command-toolbar` | `editor` | Toggle Markdown formatting, build custom buttons and preview multi-column layouts offline. |
| [Consensus Lab](https://github.com/mardo-plugins/distributed-consensus-lab) | `mardo.distributed-consensus-lab` | `editor` | Inspect vector clocks, audit Raft replicas, rebalance consistent hashing rings and model Dynamo quorums with offline SVG diagrams. |
| [Cooklang Meal Studio](https://github.com/mardo-plugins/cooklang-meal-studio) | `mardo.cooklang-meal-studio` | `editor` | Scale recipes with exact fractions, convert kitchen units, and turn a week of Cooklang recipes into an aisle checklist and an SVG cooking schedule. |
| [Cron & Quartz](https://github.com/mardo-plugins/cron-quartz) | `mardo.cron-quartz` | `editor` | Explain UTC schedules, predict previous and next runs, and chart exact job conflicts from Markdown runbooks. |
| [CSS Grid & Flexbox Studio](https://github.com/mardo-plugins/css-grid-flexbox-studio) | `mardo.css-grid-flexbox-studio` | `editor` | Size tracks, inspect responsive boxes and overflow, and copy CSS, Markdown or a pixel-ruler SVG blueprint. |
| [CSV Studio](https://github.com/mardo-plugins/csv-studio) | `mardo.csv-studio` | `editor` | Explore, filter and summarize local data. Convert spreadsheet selections, data fences and Markdown tables in either direction. |
| [Cutlist Blueprint Studio](https://github.com/mardo-plugins/woodworking-cutlist-guillotine) | `mardo.woodworking-cutlist-guillotine` | `editor` | Plan kerf-aware lumber and guillotine sheet cuts. Compare stock layouts, lock grain, recover usable offcuts and copy dimensioned SVG blueprints. |
| [CV & Resume Studio](https://github.com/mardo-plugins/cv-resume-studio) | `mardo.cv-resume-studio` | `editor` | Convert JSON Resume and Markdown CVs, audit contacts and experience, and export four print layouts or an SVG career timeline. |
| [DAG Scheduler](https://github.com/mardo-plugins/graph-scheduling-dag-tasks) | `mardo.graph-scheduling-dag-tasks` | `editor` | Plan parallel task graphs with Graham and HEFT, inspect critical paths and communication, and compare CI runner cost against speedup. |
| [Daily Calendar](https://github.com/mardo-plugins/daily-calendar) | `mardo.daily-calendar` | `app` | Open and create daily and weekly notes from a monthly calendar with word-count indicators. |
| [Data Workbench](https://github.com/mardo-plugins/data-workbench) | `mardo.data-workbench` | `editor` | Query, compare, format and convert JSON, YAML, TOML and NDJSON files or Markdown fences. Project records into GFM tables. |
| [Dataview](https://github.com/mardo-plugins/dataview) | `mardo.dataview` | `editor` | Live DQL queries (TABLE, LIST, TASK, CALENDAR) inside fenced dataview code blocks across project Markdown notes. |
| [Day Planner](https://github.com/mardo-plugins/day-planner) | `mardo.day-planner` | `editor` | Plan a Markdown day on a timeline, spot conflicts, shift blocks and export an iCalendar file. |
| [Decision Matrix](https://github.com/mardo-plugins/decision-matrix) | `mardo.decision-matrix` | `editor` | Rank options by weighted criteria, see which weight changes could reverse the ranking and export Markdown scorecards or SVG charts. |
| [Dependency & SBOM Audit](https://github.com/mardo-plugins/dependency-sbom-audit) | `mardo.dependency-sbom-audit` | `editor` | Inspect local manifests and CycloneDX 1.5 graphs, review SPDX policy findings, and copy a bill of materials or SVG chart. |
| [Design Tokens](https://github.com/mardo-plugins/design-tokens) | `mardo.design-tokens` | `editor` | Preview token palettes and WCAG contrast matrices. Resolve aliases and export CSS, Tailwind colors, design tokens, Markdown or SVG. |
| [Diagram Studio](https://github.com/mardo-plugins/diagram-studio) | `mardo.diagram-studio` | `editor` | Render sequence, flow, Graphviz, D2, PlantUML, WaveDrom, Vega and more Mermaid diagrams as offline SVG. Copy previews or jump to errors. |
| [Diff & Merge](https://github.com/mardo-plugins/diff-merge) | `mardo.diff-merge` | `editor` | Compare local Markdown notes, track moved sections and resolve Git or sync conflicts in the editor. |
| [Dither & Halftone Studio](https://github.com/mardo-plugins/image-dither-halftone) | `mardo.image-dither-halftone` | `editor` | Turn procedural rasters and pixel grids into dithered prints. Compare histograms, extract palettes and copy crisp SVG or Unicode Braille offline. |
| [DNA Align](https://github.com/mardo-plugins/bioinformatics-dna-align) | `mardo.bioinformatics-dna-align` | `editor` | Inspect FASTA and FASTQ, translate six frames, compare global and local alignments, and copy vector ribbons and dot plots. |
| [EBNF Railroad](https://github.com/mardo-plugins/ebnf-railroad-svg) | `mardo.ebnf-railroad-svg` | `editor` | Draw offline SVG syntax diagrams and audit EBNF or ABNF rules for recursion, LL(1) conflicts, and FIRST and FOLLOW sets. |
| [Emmet & Snippets](https://github.com/mardo-plugins/emmet-snippets) | `mardo.emmet-snippets` | `editor` | Expand HTML abbreviations and Markdown snippets with Tab, then step through editable fields. |
| [EPUB Studio](https://github.com/mardo-plugins/epub-studio) | `mardo.epub-studio` | `editor` | Compile Markdown manuscripts to EPUB 3.3, check links and inspect local books. |
| [ERD Studio](https://github.com/mardo-plugins/erd-studio) | `mardo.erd-studio` | `editor` | Draw crow’s-foot diagrams, document tables, convert SQL and DBML, and compare schemas in a note. |
| [Error Correction Studio](https://github.com/mardo-plugins/coding-theory-ecc) | `mardo.coding-theory-ecc` | `editor` | Explore bit errors, CRC checks and Reed–Solomon recovery. Visualize parity, syndromes and canonical Huffman trees in Markdown, entirely offline. |
| [EV Range & Charge Studio](https://github.com/mardo-plugins/battery-thermal-ev-range) | `mardo.battery-thermal-ev-range` | `editor` | Model road load, elevation, regenerative braking and thermal charge limits in Markdown. Plot consumption, range and CC-CV charging as portable SVG. |
| [Excalidraw Studio](https://github.com/mardo-plugins/excalidraw-studio) | `mardo.excalidraw-studio` | `editor` | Edit Excalidraw scenes and linked Obsidian drawing notes offline. Copy SVG or preview an exported drawing in Mardo. |
| [FD Normalization Studio](https://github.com/mardo-plugins/sql-normalization-fd) | `mardo.sql-normalization-fd` | `editor` | Audit relational schemas, explore candidate keys and functional dependencies, and prove lossless 3NF and BCNF decompositions offline. |
| [Feed Digest](https://github.com/mardo-plugins/feed-digest) | `mardo.feed-digest` | `app` | Clip articles or compile daily and weekly digests from saved RSS, Atom and JSON Feed snapshots. Combine OPML subscriptions offline. |
| [FFT Spectrum Studio](https://github.com/mardo-plugins/signal-fft-spectrum) | `mardo.signal-fft-spectrum` | `editor` | Synthesize signals and inspect complex FFTs, distortion and digital filter responses in Markdown. Copy an SVG or the underlying measurements offline. |
| [Finite Automaton SVG](https://github.com/mardo-plugins/finite-automaton-svg) | `mardo.finite-automaton-svg` | `editor` | Compile regular expressions and ε-NFAs to minimal DFAs, prove equivalence, trace words and export transition diagrams in SVG. |
| [Fitness Training Log](https://github.com/mardo-plugins/fitness-training-log) | `mardo.fitness-training-log` | `editor` | Track lifting records, endurance pace, race projections and rolling workload across one Markdown log or a project. |
| [Focus Pomodoro](https://github.com/mardo-plugins/focus-pomodoro) | `mardo.focus-pomodoro` | `app` | Run a Pomodoro or Flowtime clock in the status bar, log sessions to daily notes and review weekly focus. |
| [Folder Index](https://github.com/mardo-plugins/folder-index) | `mardo.folder-index` | `app` | Build linked maps of your notes, follow breadcrumbs, and give each folder its own icon. |
| [Game Theory · Nash Studio](https://github.com/mardo-plugins/game-theory-nash) | `mardo.game-theory-nash` | `editor` | Find exact Nash equilibria, trace dominance, check coalition stability, match partners and clear VCG auctions with offline SVG figures. |
| [Gantt Roadmap](https://github.com/mardo-plugins/gantt-roadmap) | `mardo.gantt-roadmap` | `app` | Plan Markdown tasks on an offline Gantt chart with dependencies, critical paths, scheduling warnings and Mermaid export. |
| [Geo Maps SVG](https://github.com/mardo-plugins/geo-maps-svg) | `mardo.geo-maps-svg` | `app` | Map field notes, GPX tracks and GeoJSON offline. Preview routes and elevation, then export SVG, GeoJSON, GPX or a Markdown report. |
| [Geometry SVG CAD](https://github.com/mardo-plugins/geometry-svg-cad) | `mardo.geometry-svg-cad` | `editor` | Draft dimensioned SVG blueprints and measure polygons, triangulations and Voronoi cells directly from Markdown. |
| [Gherkin Specs](https://github.com/mardo-plugins/gherkin-specs) | `mardo.gherkin-specs` | `editor` | Expand and lint Gherkin, trace requirements and generate JavaScript, TypeScript and Python step definitions. |
| [Ghost Text](https://github.com/mardo-plugins/ghost-text) | `mardo.ghost-text` | `editor` | Complete from the current draft offline, or send up to 4,000 characters to Anthropic on pause with your key. Accept a word, line or full suggestion. |
| [Git Blame](https://github.com/mardo-plugins/git-blame) | `mardo.git-blame` | `editor` | Inline end-of-line Git blame annotations, hover commit details, and active branch badge in the status bar. |
| [Git Checkpoints](https://github.com/mardo-plugins/git-checkpoints) | `mardo.git-checkpoints` | `editor` | Review saved changes, inspect Git patches, and create local commits from the editor. |
| [Glossary Wiki](https://github.com/mardo-plugins/glossary-wiki) | `mardo.glossary-wiki` | `editor` | See definitions in prose, preview wikilinks, audit repeated acronyms and build a glossary index. |
| [Go to File](https://github.com/mardo-plugins/go-to-file) | `mardo.go-to-file` | `editor` | Find notes by path, alias, heading or symbol, jump to a line or create a Markdown note. |
| [Graph Algorithms](https://github.com/mardo-plugins/graph-algorithms) | `mardo.graph-algorithms` | `editor` | Explore shortest paths, spanning forests and components in Markdown or DOT. Inspect vertex statistics and export styled SVG or JSON. |
| [Guitar Tab Studio](https://github.com/mardo-plugins/guitar-tab-studio) | `mardo.guitar-tab-studio` | `editor` | Preview guitar, bass and ukulele tabs, inspect pitches, transpose fingerings and copy vector chord sheets offline. |
| [Habit Tracker](https://github.com/mardo-plugins/habit-tracker) | `mardo.habit-tracker` | `app` | Turn daily notes and tracker blocks into streaks, calendars and metric trends, entirely offline. |
| [Harmony & Theory](https://github.com/mardo-plugins/music-harmony-theory) | `mardo.music-harmony-theory` | `editor` | Spell scales and chords, analyze progressions, audit four voices and compare tunings with an inline circle of fifths and piano keyboard. |
| [Heat Transfer Studio](https://github.com/mardo-plugins/heat-transfer-conduction) | `mardo.heat-transfer-conduction` | `editor` | Solve composite walls, radial insulation, fins, heat exchangers and two-dimensional conduction from Markdown. Copy thermal maps and interface profiles as SVG. |
| [Hindley–Milner Type Studio](https://github.com/mardo-plugins/type-inference-hindley-milner) | `mardo.type-inference-hindley-milner` | `editor` | Infer principal types, explore proof trees and check type preservation through normal-order or call-by-value reduction. |
| [HTTP Cache & CORS Audit](https://github.com/mardo-plugins/http-cache-cors-audit) | `mardo.http-cache-cors-audit` | `editor` | Trace browser and CDN freshness, simulate CORS preflights and rank representations from local HTTP headers. Copy the audit or a vector diagram. |
| [i18n Locale Studio](https://github.com/mardo-plugins/i18n-locale-studio) | `mardo.i18n-locale-studio` | `editor` | Audit JSON, YAML, Markdown and PO translations, preview ICU messages, sort catalogs and hand off CSV or XLIFF diffs. |
| [ICS Calendar](https://github.com/mardo-plugins/ics-calendar) | `mardo.ics-calendar` | `editor` | Expand recurring iCalendar events, refresh Markdown agendas, preview weekly and monthly grids, and export dated notes as ICS. |
| [IEEE 754 Precision Lab](https://github.com/mardo-plugins/floating-point-ieee754) | `mardo.floating-point-ieee754` | `editor` | Inspect FP16, BF16, FP32 and FP64 registers, compare exact values, audit fixed-point rounding and compensated sums, and copy SVG diagrams. |
| [Infra Spec Lint](https://github.com/mardo-plugins/infra-spec-lint) | `mardo.infra-spec-lint` | `editor` | Check Docker builds, Compose services, Kubernetes workloads and GitHub Actions dependencies offline. Jump to issues and export layered SVG diagrams from specs and runbooks. |
| [Inventory & Supply Planning](https://github.com/mardo-plugins/inventory-supply-eoq) | `mardo.inventory-supply-eoq` | `editor` | Optimize production and purchase lots, plan buffers and replenishment, classify SKUs, diagnose line losses, and explode time-phased bills of materials. |
| [Invoice & Estimate Studio](https://github.com/mardo-plugins/invoice-estimate-studio) | `mardo.invoice-estimate-studio` | `editor` | Bill time and line items in exact minor units. Review taxes, print invoices, and track outstanding balances by client, currency and age. |
| [Jupyter Markdown](https://github.com/mardo-plugins/jupyter-markdown) | `mardo.jupyter-markdown` | `editor` | Round-trip notebooks and Markdown, inspect saved cell outputs and extract scripts offline. |
| [Kalman Tracking Studio](https://github.com/mardo-plugins/digital-filter-kalman) | `mardo.digital-filter-kalman` | `editor` | Filter noisy tracks, smooth with RTS and inspect uncertainty, innovations and consistency in offline SVG plots. |
| [Kepler • Orbits & Δv](https://github.com/mardo-plugins/orbital-mechanics-kepler) | `mardo.orbital-mechanics-kepler` | `editor` | Solve conics, convert state vectors and compare transfers against a staged rocket budget in Markdown. Copy a scaled orbit diagram as SVG. |
| [Kubernetes Capacity Planner](https://github.com/mardo-plugins/kubernetes-capacity-planner) | `mardo.kubernetes-capacity-planner` | `editor` | Pack CPU and memory across zones, test single-zone loss, and audit QoS, scaling and disruption budgets in an offline SVG diagram. |
| [LaTeX Suite](https://github.com/mardo-plugins/latex-suite) | `mardo.latex-suite` | `editor` | Write and check equations with context-aware snippets, symbols, matrices and references. |
| [Linear Programming](https://github.com/mardo-plugins/linear-programming-lp) | `mardo.linear-programming-lp` | `editor` | Solve LPs and integer models with exact fractions. Inspect duals, sensitivity and improving rays, or export a two-variable SVG plot. |
| [Link Completion](https://github.com/mardo-plugins/links) | `mardo.links` | `editor` | Finishes links as you type them: files next to the document, images, headings here and in other files, reference labels, and footnotes. |
| [Literate Tangle](https://github.com/mardo-plugins/literate-tangle) | `mardo.literate-tangle` | `editor` | Check Markdown chunks, trace output lines back to their sources and copy tangled files or linked Markdown and HTML indexes. |
| [Local History](https://github.com/mardo-plugins/local-history) | `mardo.local-history` | `editor` | Automatic per-file save snapshots with line-by-line diff preview and atomic restore. |
| [Log Lens](https://github.com/mardo-plugins/log-lens) | `mardo.log-lens` | `editor` | Filter logs by severity or field, inspect structured records, and follow new entries in live log files. |
| [Manuscript](https://github.com/mardo-plugins/manuscript) | `mardo.manuscript` | `app` | Arrange scenes, track writing goals and compile a book from a project folder or Longform index. |
| [Markdown Pivot & OLAP](https://github.com/mardo-plugins/markdown-table-pivot-olap) | `mardo.markdown-table-pivot-olap` | `editor` | Cross-tabulate Markdown and CSV data with subtotals, SQL windows and chi-square tests. Copy tables, heatmaps and bar charts offline. |
| [Markdownlint Lens](https://github.com/mardo-plugins/markdownlint-lens) | `mardo.markdownlint-lens` | `editor` | Offline Markdown linting through MD058, project configuration, inline diagnostics, navigation and atomic selection or document fixes. |
| [Material Fatigue · Fracture](https://github.com/mardo-plugins/material-fatigue-fracture) | `mardo.material-fatigue-fracture` | `editor` | Audit stress histories, mean stress, fatigue life and Mode I crack growth in Markdown. Inspect the numbers and copy vector charts. |
| [Math Calc](https://github.com/mardo-plugins/math-calc) | `mardo.math-calc` | `editor` | Calculate in Markdown with named variables, budgets, percentages, unit conversions and native inline results. |
| [Matrix & Calculus Studio](https://github.com/mardo-plugins/math-matrix-cas) | `mardo.math-matrix-cas` | `editor` | Solve exact rational systems, inspect row operations, differentiate and plot functions, then copy the worked solution as LaTeX or a paired curve plot as SVG. |
| [Matrix Studio](https://github.com/mardo-plugins/matrix-svd-pca-ml) | `mardo.matrix-svd-pca-ml` | `editor` | Decompose matrices, fit ridge regression, explore principal components and cluster observations in Markdown. Includes vector figures and numerical diagnostics. |
| [Meeting Notes](https://github.com/mardo-plugins/meeting-notes) | `mardo.meeting-notes` | `app` | Continue a meeting series, carry open actions forward and trace decisions to their source. |
| [Memory • Cache & Paging Studio](https://github.com/mardo-plugins/memory-cache-simulator) | `mardo.memory-cache-simulator` | `editor` | Map addresses to cache lines, explain misses, compare memory hierarchies and find FIFO anomalies with offline cache grids and page-fault curves. |
| [Mendelian & Pedigree Studio](https://github.com/mardo-plugins/genetics-mendelian-pedigree) | `mardo.genetics-mendelian-pedigree` | `editor` | Explore exact linked crosses, Hardy-Weinberg tests, selection and Wright kinship in Markdown. Copy a color-coded Punnett grid or a clinical-style pedigree as SVG. |
| [Microeconomics Studio](https://github.com/mardo-plugins/economics-micro-elasticity) | `mardo.economics-micro-elasticity` | `editor` | Solve market equilibria, measure tax incidence and lost surplus, compare five industry structures, and plot consumer choice under a budget. |
| [Mind Map](https://github.com/mardo-plugins/mindmap) | `mardo.mindmap` | `editor` | Explore Markdown headings and tasks as a live map. Jump to the source or export a portable outline. |
| [Modal Forms](https://github.com/mardo-plugins/modal-forms) | `mardo.modal-forms` | `app` | Turn declarative forms into Markdown notes or update properties in the active editor. |
| [Modular Lab](https://github.com/mardo-plugins/number-theory-modular-lab) | `mardo.number-theory-modular-lab` | `editor` | Explore exact integer arithmetic, prime factors, congruences, continued fractions and Pell equations. Draw Ulam spirals and modular multiplication circles. |
| [Mohr & Seismic Studio](https://github.com/mardo-plugins/geology-seismology-mohr) | `mardo.geology-seismology-mohr` | `editor` | Explore plane and 3D stress, failure envelopes and P–S arrival times in Markdown. Copy Mohr circles and epicenter maps as standalone SVG. |
| [Monte Carlo Risk Studio](https://github.com/mardo-plugins/risk-monte-carlo-sim) | `mardo.risk-monte-carlo-sim` | `editor` | Simulate seeded models with nine distributions, Latin hypercube sampling, VaR and CVaR, rank sensitivity and exportable SVG charts. |
| [MVCC Transaction Studio](https://github.com/mardo-plugins/database-mvcc-transactions) | `mardo.database-mvcc-transactions` | `editor` | Inspect conflict and view serializability, recovery, strict two-phase locking, deadlocks and version visibility across five isolation models. |
| [Network Flow & Matching](https://github.com/mardo-plugins/network-flow-matching) | `mardo.network-flow-matching` | `editor` | Solve exact flows, matchings and rational assignments in Markdown. Inspect certificates and copy annotated vector diagrams. |
| [Numerical Methods Studio](https://github.com/mardo-plugins/numerical-quadrature-roots) | `mardo.numerical-quadrature-roots` | `editor` | Compare five root finders, integrate with adaptive Gauss–Kronrod and explore Runge error with Chebyshev interpolation offline. |
| [Nutrition • Macro & TDEE Studio](https://github.com/mardo-plugins/nutrition-macro-tdee) | `mardo.nutrition-macro-tdee` | `editor` | Audit meal energy, check protein goals and chart a weekly weight scenario from a Markdown fence, entirely offline. |
| [Obsidian Config Migrator](https://github.com/mardo-plugins/obsidian-config-migrator) | `mardo.obsidian-config-migrator` | `app` | Plan an Obsidian vault migration with plugin matches, shortcut conflicts, settings, bookmarks and a CSS review. Copy a dry-run checklist or JSON without changing the vault. |
| [Obsidian Vault](https://github.com/mardo-plugins/obsidian) | `mardo.obsidian` | `app` | Open an Obsidian vault in Mardo with its appearance settings, daily notes, bookmarks and saved tabs. Follow wikilinks, explore backlinks and update links when you rename a note. |
| [Offline Importer](https://github.com/mardo-plugins/importer) | `mardo.importer` | `app` | Preview local Notion, Bear, Roam, Logseq, Evernote, Apple Notes, Google Keep, HTML and CSV exports before writing Markdown. |
| [OKR Scorecard](https://github.com/mardo-plugins/okr-scorecard) | `mardo.okr-scorecard` | `editor` | Review weighted objectives from a note or vault, compare quarters and export Markdown reviews or SVG scorecards. |
| [Omnisearch](https://github.com/mardo-plugins/omnisearch) | `mardo.omnisearch` | `app` | Fast full-text BM25 vault search across note filenames, headings, and body text. |
| [OpenAPI Docs](https://github.com/mardo-plugins/openapi-docs) | `mardo.openapi-docs` | `editor` | Inspect and lint local OpenAPI and JSON Schema documents. Generate Markdown references, examples, and TypeScript declarations. |
| [Optical Bench Studio](https://github.com/mardo-plugins/optics-lens-raytrace) | `mardo.optics-lens-raytrace` | `editor` | Trace glass surfaces with Snell’s law, inspect ABCD cardinal points, dispersion and depth of field, and copy an offline SVG optical bench. |
| [Origami Split & Writing Sprint](https://github.com/mardo-plugins/origami-sprint) | `mardo.origami-sprint` | `app` | Side-by-side native split view, Zen Typewriter centering with inactive-paragraph dimming, and session writing sprint timer. |
| [Outline Interop](https://github.com/mardo-plugins/outline-interop) | `mardo.outline-interop` | `editor` | Convert an outline between Org, OPML 2.0, indented text, Markdown headings and nested bullets. |
| [Outliner](https://github.com/mardo-plugins/outliner) | `mardo.outliner` | `editor` | Move, indent, select, and fold Markdown list items and heading sections with keyboard commands. |
| [Pandoc Export](https://github.com/mardo-plugins/pandoc-export) | `mardo.pandoc-export` | `editor` | Preview Pandoc arguments and export manuscripts, slides and reference documents with five built-in offline writers. |
| [Parsing • LR Studio](https://github.com/mardo-plugins/parsing-lr0-slr-lalr) | `mardo.parsing-lr0-slr-lalr` | `editor` | Compare four LR constructions, investigate conflicts and run token streams through shift-reduce tables. Export item automata and concrete parse trees offline. |
| [PDF Citations](https://github.com/mardo-plugins/pdf-citations) | `mardo.pdf-citations` | `editor` | Index PDF page references, insert annotated deep links and turn reading exports into sorted Markdown quote callouts. |
| [Peacock Styles](https://github.com/mardo-plugins/peacock-styles) | `mardo.peacock-styles` | `app` | Native light and dark writing presets, project accent colors and editor typography. |
| [Periodic Notes](https://github.com/mardo-plugins/periodic-notes) | `mardo.periodic-notes` | `app` | Open daily through yearly journals, turn English dates into links, and return to your vault homepage and workspaces. |
| [Petri Net Studio](https://github.com/mardo-plugins/petri-net-concurrency) | `mardo.petri-net-concurrency` | `editor` | Simulate weighted Petri nets, trace shortest deadlocks and audit liveness, coverability and exact token invariants offline. |
| [Phase Portrait](https://github.com/mardo-plugins/ode-phase-portrait) | `mardo.ode-phase-portrait` | `editor` | Solve coupled ODEs offline with RK4 or adaptive RK45. Inspect conservation, classify equilibria and copy time series or phase portraits as SVG. |
| [Photo Exposure & Cinema](https://github.com/mardo-plugins/photo-exposure-cinema) | `mardo.photo-exposure-cinema` | `editor` | Solve exposure, check shutter timing and plan shots with anamorphic frame lines, reciprocity ladders, lighting notes and media estimates. |
| [PID Control Studio](https://github.com/mardo-plugins/pid-control-systems) | `mardo.pid-control-systems` | `editor` | Study continuous-time plants and feedback loops with Routh tables, frequency margins, RK4 step metrics, PID tuning and three SVG plots. |
| [Plain Text Accounting](https://github.com/mardo-plugins/plain-text-accounting) | `mardo.plain-text-accounting` | `editor` | Validate double-entry journals in notes, copy exact Markdown statements and registers, and chart expenses and monthly cash flow by currency. |
| [Podcast & Video Studio](https://github.com/mardo-plugins/podcast-video-studio) | `mardo.podcast-video-studio` | `editor` | Time spoken scripts and A/V cues, audit episode chapters, and copy YouTube, Podlove, FFmpeg, WebVTT, show notes or a pacing diagram. |
| [Portfolio & Options Studio](https://github.com/mardo-plugins/portfolio-markowitz-risk) | `mardo.portfolio-markowitz-risk` | `editor` | Plot long-only efficient frontiers, measure return series risk and inspect European option prices, Greeks and implied volatility offline. |
| [Power Systems · Phasors](https://github.com/mardo-plugins/power-systems-phasors) | `mardo.power-systems-phasors` | `editor` | Solve RMS phasors, RLC networks, power factor and three-phase loads in Markdown. Inspect sequence components and copy vector diagrams. |
| [Print Typesetter](https://github.com/mardo-plugins/print-typesetter) | `mardo.print-typesetter` | `editor` | Prepare an offline, print-ready HTML edition of a Markdown paper, book, report or letter with numbered cross-references. |
| [Probability Distributions Lab](https://github.com/mardo-plugins/probability-distributions-lab) | `mardo.probability-distributions-lab` | `editor` | Explore 15 probability laws, compare tails and information, and copy shaded density and cumulative plots from Markdown. |
| [Project Controls](https://github.com/mardo-plugins/project-pert-cpm-evm) | `mardo.project-pert-cpm-evm` | `editor` | Trace critical paths, price schedule compression, forecast PERT deadlines and compare earned value with plan and actuals. |
| [Prompt Workbench](https://github.com/mardo-plugins/prompt-workbench) | `mardo.prompt-workbench` | `app` | Estimate tokens and costs, package selected project files, and compare or fill local Markdown prompts. |
| [Properties Card](https://github.com/mardo-plugins/properties-card) | `mardo.properties-card` | `editor` | Obsidian-style interactive YAML frontmatter properties editor. |
| [Prose Lint](https://github.com/mardo-plugins/prose-lint) | `mardo.prose-lint` | `editor` | Review English prose, track readability, apply local Vale-style rules and polish Markdown typography offline. |
| [Protobuf & GraphQL Studio](https://github.com/mardo-plugins/protobuf-graphql-studio) | `mardo.protobuf-graphql-studio` | `editor` | Inspect Protobuf and GraphQL fences, audit schema changes, and copy Markdown catalogs, GraphQL previews or SVG type graphs offline. |
| [Publish Bundle](https://github.com/mardo-plugins/publish-bundle) | `mardo.publish-bundle` | `app` | Audit opt-in notes and build a local site or newsletter bundle with RSS and a sitemap. |
| [QR & Barcode SVG](https://github.com/mardo-plugins/barcode-qr-svg) | `mardo.barcode-qr-svg` | `editor` | Preview and copy offline QR, Code 128, EAN-13 and UPC-A symbols from Markdown fences as print-ready SVG. |
| [Quantum Circuit Studio](https://github.com/mardo-plugins/quantum-circuit-qasm) | `mardo.quantum-circuit-qasm` | `editor` | Simulate up to 12 qubits from fenced OpenQASM, inspect Bloch vectors and entanglement, and copy circuit and probability SVGs. |
| [Queueing & Markov Lab](https://github.com/mardo-plugins/queueing-markov-lab) | `mardo.queueing-markov-lab` | `editor` | Size service pools, solve Jackson networks and Markov chains, and export latency curves or weighted state diagrams offline. |
| [Quick Capture](https://github.com/mardo-plugins/quick-capture) | `mardo.quick-capture` | `editor` | Capture thoughts in an inbox, daily note, or specific section, and create notes from templates. |
| [Quiz Exam Studio](https://github.com/mardo-plugins/quiz-exam-studio) | `mardo.quiz-exam-studio` | `editor` | Author Markdown assessments, prepare shuffled student exams and instructor keys, grade responses and export Moodle GIFT or IMS QTI 2.1. |
| [Readability & Stylometry](https://github.com/mardo-plugins/text-readability-stylometry) | `mardo.text-readability-stylometry` | `editor` | Measure English prose, spot repeated sentence rhythms and explore lexical diversity with offline pacing and Zipf charts. |
| [Reading Notes](https://github.com/mardo-plugins/reading-notes) | `mardo.reading-notes` | `app` | Track books and papers, review daily highlights and turn CSV or BibTeX records into Markdown notes. |
| [Regex Workbench](https://github.com/mardo-plugins/regex-workbench) | `mardo.regex-workbench` | `editor` | Explain ECMAScript patterns, inspect capture ranges and replacements, and run Markdown regex examples offline. |
| [REST Book](https://github.com/mardo-plugins/rest-book) | `mardo.rest-book` | `editor` | Validate HTTP books, chain recorded responses and export redacted cURL, HTTPie, JavaScript, Python and Go examples. |
| [Rewrap](https://github.com/mardo-plugins/rewrap) | `mardo.rewrap` | `editor` | Hard-wrap prose, blockquotes, lists, and comments to configured columns with cycling, full-document rewrap, and Emacs-style auto-wrap. |
| [RF Smith Studio](https://github.com/mardo-plugins/electromagnetics-rf-smith) | `mardo.electromagnetics-rf-smith` | `editor` | Plot complex loads on a Smith chart, design L and stub matches, transform lines and budget link and receiver noise. |
| [RFC Spec Studio](https://github.com/mardo-plugins/rfc-spec-studio) | `mardo.rfc-spec-studio` | `editor` | Audit BCP 14 requirements, trace them to conformance tests, and turn bit-field fences into annotated SVG wire diagrams. |
| [Robotics & Kinematics Studio](https://github.com/mardo-plugins/kinematics-robotics-ik) | `mardo.kinematics-robotics-ik` | `editor` | Inspect DH frames and planar IK, test Jacobians and singularities, and copy a minimum-jerk trajectory or SVG arm diagram. |
| [Room Acoustics Studio](https://github.com/mardo-plugins/acoustics-audio-room) | `mardo.acoustics-audio-room` | `editor` | Audit room modes, Bonello counts and octave-band decay. Tune absorbers, sum sound levels and copy a print-ready SVG plate offline. |
| [Routing • BGP, OSPF & STP Studio](https://github.com/mardo-plugins/networking-bgp-routing-sim) | `mardo.networking-bgp-routing-sim` | `editor` | Trace BGP choices, follow every OSPF equal-cost path and inspect spanning-tree ports with offline SVG maps. |
| [Schema Codegen](https://github.com/mardo-plugins/schema-codegen) | `mardo.schema-codegen` | `editor` | Infer strict JSON Schema and generate TypeScript, Zod, Pydantic, dataclasses, Go, Rust, Swift, SQL and Markdown. |
| [Science Blocks](https://github.com/mardo-plugins/science-blocks) | `mardo.science-blocks` | `editor` | Balance reactions with exact integers, inspect molar masses and elemental composition, and publish chemical notation as Markdown, HTML or SVG. |
| [Screenplay](https://github.com/mardo-plugins/screenplay) | `mardo.screenplay` | `editor` | Write screenplays in Fountain: formatting as you type, Enter and Tab move between elements, names and places complete. |
| [SemVer Changelog Studio](https://github.com/mardo-plugins/semver-changelog-studio) | `mardo.semver-changelog-studio` | `editor` | Audit and format a changelog, turn Conventional Commits into release notes, solve dependency ranges and chart release cadence in SVG. |
| [Share Redact](https://github.com/mardo-plugins/share-redact) | `mardo.share-redact` | `editor` | Review sensitive details offline and make a redacted note with reversible session placeholders. |
| [Sheet Music](https://github.com/mardo-plugins/sheet-music) | `mardo.sheet-music` | `editor` | Transpose ChordPro and ABC in place, calculate capo shapes, preview engraved staves, and export SVG, Markdown or HTML. |
| [Sheets Calc](https://github.com/mardo-plugins/sheets-calc) | `mardo.sheets-calc` | `editor` | Calculate linked spreadsheet formulas in Markdown tables, retain formulas in comments and restore editable expressions on demand. |
| [Sketch Canvas](https://github.com/mardo-plugins/sketch-canvas) | `mardo.sketch-canvas` | `editor` | Edit JSON Canvas 1.0 files and legacy mardo-canvas Markdown blocks using cards, groups and labeled connectors. |
| [Slides](https://github.com/mardo-plugins/slides) | `mardo.slides` | `editor` | Preview Markdown slide decks and present them with notes, a timer, and source jumps. |
| [SLO Budget Studio](https://github.com/mardo-plugins/software-slo-budget) | `mardo.software-slo-budget` | `editor` | Audit outages and request budgets, model shared dependencies, visualize burn and export Markdown and Prometheus alert rules offline. |
| [Smart Connections](https://github.com/mardo-plugins/smart-connections) | `mardo.smart-connections` | `app` | Find related notes, suggest wikilinks and review similar drafts and topic groups entirely on this device. |
| [Snippets Vault](https://github.com/mardo-plugins/snippets-vault) | `mardo.snippets-vault` | `editor` | Expand reusable text, navigate linked fields and complete words from your writing and glossary. |
| [Solar Ephemeris](https://github.com/mardo-plugins/astronomy-solar-ephemeris) | `mardo.astronomy-solar-ephemeris` | `editor` | Calculate the Sun’s position, daylight, twilight windows and Moon phases offline. Plot a stereographic sun path or annual analemma and export SVG. |
| [Solar • PV & Battery Sizing](https://github.com/mardo-plugins/photovoltaics-battery-sizing) | `mardo.photovoltaics-battery-sizing` | `editor` | Audit AC and DC loads, string voltages and cable losses, size storage and chart a day of solar dispatch in Markdown. Copy the chart as SVG. |
| [Source Trace](https://github.com/mardo-plugins/source-trace) | `mardo.source-trace` | `editor` | Inspect exact raw passages behind wiki citations and find pages that cite a source. |
| [Spaced Repetition](https://github.com/mardo-plugins/spaced-repetition) | `mardo.spaced-repetition` | `app` | Review Markdown flashcards and tagged notes offline with FSRS-4.5 or SM-2. |
| [Spatial Partition Studio](https://github.com/mardo-plugins/spatial-kdtree-quadtree) | `mardo.spatial-kdtree-quadtree` | `editor` | Build k-d trees, quadtrees and packed R-trees in Markdown. Visualize searches, measure pruning and copy verified matches or an SVG diagram offline. |
| [Spectral Network Studio](https://github.com/mardo-plugins/graph-spectral-centrality) | `mardo.graph-spectral-centrality` | `editor` | Rank nodes, trace shortest paths, compare Fiedler cuts with modularity communities, and export weighted network maps offline. |
| [SQL Dialect Studio](https://github.com/mardo-plugins/sql-dialect-studio) | `mardo.sql-dialect-studio` | `editor` | Format, inspect, lint and translate PostgreSQL, SQLite, MySQL, DuckDB, Snowflake and BigQuery SQL. |
| [SSA Studio](https://github.com/mardo-plugins/compiler-ir-ssa-cfg) | `mardo.compiler-ir-ssa-cfg` | `editor` | Explore three-address code and structured programs with dominance, SSA, liveness, optimization, execution traces and exportable control-flow diagrams. |
| [State Logic Studio](https://github.com/mardo-plugins/state-logic-studio) | `mardo.state-logic-studio` | `editor` | Explore state machines, trace shortest paths, export vector diagrams or XState and Mermaid, and minimize Boolean expressions with exact truth tables. |
| [Stats Notebook](https://github.com/mardo-plugins/stats-notebook) | `mardo.stats-notebook` | `editor` | Explore tables, CSV and stats blocks with descriptive statistics, correlations, regression and exportable SVG charts. |
| [Stoichiometry Lab](https://github.com/mardo-plugins/chemistry-stoichiometry-lab) | `mardo.chemistry-stoichiometry-lab` | `editor` | Balance atoms and charges, calculate yields and gas states, and draw composition and titration plots in Markdown. |
| [Story Bible](https://github.com/mardo-plugins/story-bible) | `mardo.story-bible` | `app` | Audit a project for continuity errors, compare POV and chapter pacing, and export a faction-grouped relationship graph as SVG. |
| [Stringology Studio](https://github.com/mardo-plugins/string-matching-suffix) | `mardo.string-matching-suffix` | `editor` | Compare exact Unicode matches, inspect suffixes and palindromes, and trace reversible BWT and move-to-front coding in Markdown. |
| [Struct Memory Layout](https://github.com/mardo-plugins/struct-memory-layout) | `mardo.struct-memory-layout` | `editor` | Audit C and Rust field offsets, padding and cache lines. Compare field orders and copy memory maps, Markdown tables and compile-time checks. |
| [Supply Chain Routing Studio](https://github.com/mardo-plugins/supply-chain-routing-tsp) | `mardo.supply-chain-routing-tsp` | `editor` | Solve TSP, capacitated delivery routes and p-median facility locations in Markdown. Inspect costs and bounds and copy annotated route maps as SVG. |
| [SVG Icon Path Optimizer](https://github.com/mardo-plugins/svg-icon-path-optimizer) | `mardo.svg-icon-path-optimizer` | `editor` | Inspect SVG paths on a measured grid, transform arcs and curves, compare compact path data and copy an annotated SVG blueprint. |
| [Tabletop Dice Probability Studio](https://github.com/mardo-plugins/tabletop-rpg-dice-prob) | `mardo.tabletop-rpg-dice-prob` | `editor` | Compare dice pools, advantage, successes and attack damage with exact fractions and export probability and survival charts offline. |
| [Tabs](https://github.com/mardo-plugins/tabs) | `mardo.tabs` | `app` | Switch, reorder and pin open documents in a tab strip. Use keyboard shortcuts to cycle through tabs or jump to a position. |
| [Tag Refactor](https://github.com/mardo-plugins/tag-refactor) | `mardo.tag-refactor` | `app` | Explore and rename nested Markdown tags, extract or split notes with a preview, and manage footnotes offline. |
| [TaskNotes](https://github.com/mardo-plugins/tasknotes) | `mardo.tasknotes` | `app` | Plan task notes by day and project, see blockers, and track estimated and actual time. |
| [Tasks](https://github.com/mardo-plugins/tasks) | `mardo.tasks` | `editor` | Filter, sort and group tasks across vault notes. Track deadlines and recurring tasks in the sidebar. |
| [Templater templates](https://github.com/mardo-plugins/templater) | `mardo.templater` | `app` | Run Obsidian Templater templates in Mardo using your vault’s settings. Answer prompts in one form, insert templates at the cursor and apply folder templates to new notes. |
| [Terminus Runner](https://github.com/mardo-plugins/terminus-runner) | `mardo.terminus-runner` | `editor` | Review fenced shell and Python scripts from margin badges and stream live stdout/stderr in an interactive terminal panel. |
| [TextMate Transforms](https://github.com/mardo-plugins/textmate-transforms) | `mardo.textmate-transforms` | `editor` | Convert case, encode values, sort and number lines, align tables and transform multiple selections in one Undo step. |
| [Thermo & Flow](https://github.com/mardo-plugins/thermo-fluid-psychrometrics) | `mardo.thermo-fluid-psychrometrics` | `editor` | Solve moist-air processes, pipe losses, ideal cycles and nozzle flow. Plot psychrometric and Moody charts from fenced Markdown worksheets. |
| [Tidy](https://github.com/mardo-plugins/tidy) | `mardo.tidy` | `editor` | Finds small Markdown mistakes as you write (stray spaces, headings that skip a level, bare web addresses, backwards links), says what each one is, and fixes them. |
| [Time Series Forecast Studio](https://github.com/mardo-plugins/time-series-forecast-arima) | `mardo.time-series-forecast-arima` | `editor` | Decompose seasonal series, tune exponential smoothing, fit autoregressions and export SVG forecasts and correlograms offline. |
| [Timeline Chronicle](https://github.com/mardo-plugins/timeline-chronicle) | `mardo.timeline-chronicle` | `editor` | Map Markdown events and vault notes onto horizontal or vertical SVG timelines, then copy a chart, table or changelog. |
| [Timezone Meeting Grid](https://github.com/mardo-plugins/timezone-meeting-grid) | `mardo.timezone-meeting-grid` | `editor` | Find fair meeting times across IANA zones, preview a 24-hour availability strip, audit 52 weeks of clock changes and export UTC calendar invitations. |
| [TOC Blocks](https://github.com/mardo-plugins/toc-blocks) | `mardo.toc-blocks` | `editor` | Maintain and preview Markdown tables of contents, jump to sections and number headings with GitHub, Typora, Obsidian or Pandoc links. |
| [Todo Tree](https://github.com/mardo-plugins/todo-tree) | `mardo.todo-tree` | `app` | Find tasks and custom markers across projects, filter by owner and priority, jump to source and export a Markdown checklist. |
| [Track Changes](https://github.com/mardo-plugins/track-changes) | `mardo.track-changes` | `editor` | Compare Markdown drafts, review CriticMarkup redlines and comments, and resolve individual edits or the whole document. |
| [Transcript Studio](https://github.com/mardo-plugins/transcript-studio) | `mardo.transcript-studio` | `editor` | Clean local captions and transcripts, compare speaker time, jump to chapters and export Markdown, SRT or WebVTT. |
| [Travel Itinerary Studio](https://github.com/mardo-plugins/travel-itinerary-studio) | `mardo.travel-itinerary-studio` | `editor` | Audit connections in UTC, settle group expenses, weigh a packing list and export a trip report, calendar or timeline. |
| [Typography Grid Studio](https://github.com/mardo-plugins/typography-grid-studio) | `mardo.typography-grid-studio` | `editor` | Preview modular scales, fluid type, contrast and baseline rhythm from Markdown. Copy CSS, Tailwind font sizes, typography tokens, a spec table or an SVG specimen. |
| [UI Wireframe SVG](https://github.com/mardo-plugins/ui-wireframe-svg) | `mardo.ui-wireframe-svg` | `editor` | Preview screen layouts in Markdown specs and copy self-contained SVG wireframes for desktop, web and mobile. |
| [Unicode Encoding Inspector](https://github.com/mardo-plugins/unicode-encoding-inspector) | `mardo.unicode-encoding-inspector` | `editor` | Explore graphemes, byte layouts and normalization changes. Locate invisible controls, bidi overrides and lookalike letters in source text. |
| [Unit & Dimensional Lab](https://github.com/mardo-plugins/unit-dimensional-lab) | `mardo.unit-dimensional-lab` | `editor` | Evaluate engineering formulas, check SI and data dimensions, and copy conversion sheets or SVG charts from Markdown fences. |
| [Vault Bookmarks](https://github.com/mardo-plugins/vault-bookmarks) | `mardo.vault-bookmarks` | `app` | Organize Obsidian bookmarks, jump to headings and blocks, and check links in the active vault. |
| [Vault Replace](https://github.com/mardo-plugins/vault-replace) | `mardo.vault-replace` | `app` | Find text or patterns across Markdown notes, review each change and apply selected replacements. |
| [Vault Schema](https://github.com/mardo-plugins/vault-schema) | `mardo.vault-schema` | `app` | Validate typed frontmatter, complete enum values and review safe migrations across a vault. |
| [Vault SQL](https://github.com/mardo-plugins/vault-sql) | `mardo.vault-sql` | `editor` | Query notes, tasks, links and tags with read-only SQL. Render results in Markdown and export CSV, JSON or Markdown tables. |
| [Vault Stats](https://github.com/mardo-plugins/vault-stats) | `mardo.vault-stats` | `app` | Explore a year of writing, track goals and discover connections across your local notes. |
| [Voting & Social Choice](https://github.com/mardo-plugins/voting-social-choice) | `mardo.voting-social-choice` | `editor` | Compare ranked, approval and score outcomes, audit transferable votes, and apportion seats with Markdown reports and SVG charts. |
| [WaveDrom Timing & Pinouts](https://github.com/mardo-plugins/wavedrom-timing-svg) | `mardo.wavedrom-timing-svg` | `editor` | Preview digital timing diagrams and numbered pin headers in Markdown. Copy a self-contained SVG with aligned cycles, bus labels and causal arrows. |
| [Wavelet & DCT Studio](https://github.com/mardo-plugins/wavelet-compression-dct) | `mardo.wavelet-compression-dct` | `editor` | Explore Haar, db4, integer CDF 5/3 and cosine transforms, sweep distortion, and export subband and basis diagrams offline. |
| [Web Performance Waterfall](https://github.com/mardo-plugins/web-perf-waterfall-cwv) | `mardo.web-perf-waterfall-cwv` | `editor` | Simulate shared bandwidth, trace the rendering path, and grade Web Vitals and compressed asset budgets in an offline SVG waterfall. |
| [WGS-84 Navigation Studio](https://github.com/mardo-plugins/geodesy-wgs84-nav) | `mardo.geodesy-wgs84-nav` | `editor` | Solve WGS-84 routes, convert ECEF, ENU and UTM coordinates, decode grid locators and compare great circles with rhumb lines on an SVG chart. |
| [Wiki Check](https://github.com/mardo-plugins/wiki-check) | `mardo.wiki-check` | `editor` | Check a Markdown vault for broken links, missing anchors, orphan pages, duplicate titles, and outdated sources. |
| [Writing Desk](https://github.com/mardo-plugins/writing-desk) | `mardo.writing-desk` | `editor` | Navigate a live outline, track writing goals, and focus on the current paragraph while drafting. |
| [Zettelkasten Tree](https://github.com/mardo-plugins/zettelkasten-tree) | `mardo.zettelkasten-tree` | `app` | Browse Markdown notes as a tree, create linked branches and preview Dendron renames across the vault. |

</details>

## Installing plugins and packs

- **One click:** Open **[mardo.app/plugins](https://mardo.app/plugins/)** and click **Install in Mardo** or **Install Pack in Mardo**.
- **In Mardo:** Open **Settings (`⌘,`) → Plugins** to update, enable/disable, or install a local `.mardoplugin` folder or `.zip` archive.
- **From Terminal:** Enable **Mardo → Use Mardo from Terminal…**, then run:

```sh
mardo plugin install mardo.explorer
mardo plugin install-pack replace-obsidian
mardo plugin update
```

## Build a plugin or pack (with AI or by hand)

A Mardo plugin is a plain local folder containing `plugin.json` and JavaScript running in an isolated worker process outside Mardo's core engine. A Starter Pack is a plain `pack.json` combining plugins with workflow defaults.

**Building with an AI (Claude Code, Codex, etc.)? Have it start at the compact index first:**
- **[Plugin API v1 — AI Index (start here)](https://github.com/FloofLogic/mardo/blob/main/docs/plugin-manual-index.md)** *(or run `mardo plugin manual --index` / MCP `read_plugin_manual`)*
- **[Full Plugin API v1 Manual](https://github.com/FloofLogic/mardo/blob/main/docs/plugin-manual.md)**
- **[Starter Packs Schema (`mardo-plugins/packs`)](https://github.com/mardo-plugins/packs/blob/main/SCHEMA.md)**

Scaffold and hot-reload a local plugin folder:

```sh
mardo plugin new my-plugin
mardo plugin install ./my-plugin
```

- **[Install Mardo](https://mardo.app/)**
