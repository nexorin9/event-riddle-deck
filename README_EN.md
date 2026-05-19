# EventRiddle-Deck — Adverse Event Contradiction Clue Card Investigation Ledger

CLI/TUI tool: input an adverse event ID, the system extracts contradictions from progress notes, nursing records, and billing records, and outputs "clue card style" step-by-step investigation cards. Users follow the clues to verify step by step, and finally generate an "Event Contradiction Investigation Report" for the department director/Medical Affairs Office to co-sign.

## Project Overview

**Core Function**: Detect contradictions in multi-source data of adverse events (progress notes, nursing records, billing records) using a "clue card" approach to guide users through step-by-step investigation, ultimately producing a signable investigation report.

**Target Users**: Medical Affairs Office, Quality Control Office, Information Technology Office, clinical department directors, and head nurses

## Core Modules

1. **DataLoader** — Quad-source data loading and querying
2. **ContradictionDetector** — Contradiction detection rule engine (existence/timeline/content)
3. **SeverityClassifier** — Severity classification and clue generation
4. **ClueDeckGenerator** — Clue card sequence generator
5. **ContradictionExplainer** — LLM-assisted explanation text (Mock)
6. **CLI** — Command-line entry point (analyze/list/clue/report)
7. **TUIViewer** — Terminal clue card interactive interface
8. **SignableReportGenerator** — Printable co-sign report generator

## Technology Stack

- **Language**: TypeScript / Node.js
- **CLI Framework**: Native Commander or Yargs
- **TUI**: chalk (terminal coloring)
- **Rule Engine**: Pure TypeScript implementation

## Command-Line Interface

```bash
# Analyze adverse event
event-riddle-deck analyze <eventId>

# List all events
event-riddle-deck list

# View clue card details
event-riddle-deck clue <clueId>

# Generate co-sign report
event-riddle-deck report <eventId>
```

## Data Description

The data/ directory contains 4 sets of de-identified simulation data:
- `events.json` — Adverse events table
- `progress.json` — Progress notes table
- `nursing.json` — Nursing records table
- `billing.json` — Billing records table

## Usage Example

```bash
# Initialize project
npm install

# Build
npm run build

# Analyze event
npm run analyze -- EVT001

# List all events
npm run list

# Generate co-sign report
npm run report -- EVT001
```

## Severity Levels

| Level | Color | Description |
|-------|-------|-------------|
| critical | Red | Severe contradiction, prioritize investigation |
| high | Yellow | High-risk contradiction |
| medium | Blue | Medium risk |
| low | Green | Low-risk notice |

## Project Structure

```
event-riddle-deck/
├── data/                  # Simulation data
├── src/
│   ├── types/            # Type definitions
│   ├── data/             # Data loading
│   ├── engine/           # Rule engine
│   ├── llm/              # LLM辅助模块
│   ├── cli/              # Command-line entry
│   ├── tui/              # Terminal UI
│   └── report/           # Report generation
├── bin/                   # CLI entry script
├── README.md
├── package.json
└── tsconfig.json
```

## License

MIT

---

## Support the Author

If you find this project helpful, feel free to buy me a coffee! ☕

![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| Chain | Address |
|-------|---------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |
