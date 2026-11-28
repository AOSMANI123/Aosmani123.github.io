# Changelog

## 0.1.1 — November 27, 2026

- Web scorer works by keyboard: each check opens with Enter or Space and tells screen readers whether it's open
- The text box has a visible label
- The Score button's text now passes contrast in dark mode, and C, D and F grades read clearly in light mode
- Results scroll into view without animation when the reader has reduced motion turned on

## 0.1.0 — October 1, 2026

- Initial release: seven deterministic checks, CLI interface, web scorecard
- Checks: hedge/weasel words, passive voice, data density, adjective bloat, sentence length variance, buried lede detection, opening specificity
- CLI supports stdin, --file, and --json output modes
- Web demo implements the same rules client-side in vanilla JavaScript
- Precision-over-recall bar: flags only high-confidence findings
- Unit test suite covering all seven checks
