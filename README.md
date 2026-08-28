# fetchgram

Scrape article metadata into tidy CSV files

Side project, maintained when I have time.

## Getting started

```bash
pip install -r requirements.txt
```

## Usage

```bash
python crawler.py https://example.com/blog --pages 5 --out data.csv
```

## What it does

- Retries with exponential backoff
- Concurrent fetching with a worker pool
- Simple on-disk cache so reruns are fast
- Exports tidy CSV ready for pandas
- Per-domain delay to stay polite

## Project structure

```text
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   └── dependabot.yml
├── docs/
│   ├── configuration.md
│   ├── development.md
│   ├── faq.md
│   ├── roadmap.md
│   └── usage.md
├── examples/
│   └── quickstart.md
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── crawler.py
└── requirements.txt
```

## Development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
```

## License

MIT - see [LICENSE](LICENSE).
