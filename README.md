# core-csv-filter

> Lightweight Python CLI utility (6298c5) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/declanw-hq/core-csv-filter.git
cd core-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "vertex; prism; pulse"
csv-filter --verbose
```

## Highlights

- Build `0.6.6` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 declanw-hq.
