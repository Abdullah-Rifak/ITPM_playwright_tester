Playwright Thanglish→Tamil test suite

What this repo contains
- test_cases.json: 24 positive + 10 negative Thanglish sample scenarios (expected outputs provided for positives).
- test_cases_filled.csv: Excel/CSV-friendly test case sheet following the assignment template.
- run-tests.js: Node script using Playwright to open https://tamil.changathi.com/, enter inputs and capture outputs to `test_results.csv`.

Quick setup
1. From this folder install dependencies:

```bash
npm install
npx playwright install
```

2. Run the tests:

```bash
npm test
```

Output
- `test_results.csv` will be created containing Actual output, Status (Pass/Fail/Manual) and short accuracy notes.

Notes & selector robustness
- The runner uses several fallback selectors for input/output; if the site changes drastically, selectors may need adjustment in `run-tests.js`.
- Negative tests have empty expected outputs by design; `Status` will be set to `Manual` for human review.

If you want, I can:
- adjust selectors to target specific input/output elements if you point them out,
- run the tests locally here and attach `test_results.csv`, or
- convert `test_cases_filled.csv` to an Excel `.xlsx` file.
