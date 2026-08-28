# focusfolio

MV3 extension playground: page reading-time estimator

## Installation

```bash
# no build step needed
# chrome://extensions -> load unpacked -> select this folder
```

## How to use

```bash
# click the toolbar icon to see today's reading time
```

## Highlights

- Popup shows today's total focus time
- Manifest V3, service worker based
- Per-tab time persisted to chrome.storage
- No remote calls, everything stays local

## Project structure

```text
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   └── pull_request_template.md
├── docs/
│   ├── configuration.md
│   ├── development.md
│   ├── faq.md
│   └── usage.md
├── examples/
│   └── quickstart.md
├── src/
│   └── config.js
├── .editorconfig
├── .gitattributes
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── background.js
├── manifest.json
├── popup.html
└── popup.js
```

## License

MIT - see [LICENSE](LICENSE).
