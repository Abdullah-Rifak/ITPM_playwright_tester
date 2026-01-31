# Playwright Thanglish→Tamil Test Suite

## Overview

This project automates functional testing of the [Changathi Tamil Converter](https://tamil.changathi.com/) using Playwright. It tests the system's ability to convert Thanglish (English-transliterated Tamil) input into Tamil script output.

## Test Summary

- **24 Positive Test Cases**: Valid Thanglish inputs covering various linguistic patterns
- **10 Negative Test Cases**: Edge cases, invalid inputs, and error scenarios
- **1 Positive UI Test Case**: valid thanglish real-world Ui content
- **Coverage**: Sentence structures, grammar, input length, mixed languages, punctuation, formatting, slang, and more

## Project Structure

```
.
├── package.json                 # NPM dependencies (Playwright, CSV writer)
├── test_cases.json              # Test case definitions (positive & negative)
├── test_cases_filled.csv        # Original filled test case template
├── test_cases_completed.csv     # Final test results (execution log)
├── run-tests.js                 # Main Playwright test runner
├── inspect-site.js              # DOM inspection utility (for debugging)
├── README.md                    # This file
└── .gitignore                   # Git ignore rules
```

## Setup & Installation

### Prerequisites

- Node.js v16+ (download from [nodejs.org](https://nodejs.org/))
- Git (for version control)

### Steps

1. **Clone or navigate to the project directory:**

   ```bash
   cd playwright-thanglish-tests
   ```

2. **Install dependencies:**

   ```bash
   npm install
   npx playwright install
   ```

3. **Run the test suite:**

   ```bash
   npm test
   ```

4. **View results:**
   - Open `test_results.csv` in Excel or a text editor
   - Columns include: TC ID, Input, Expected output, Actual output, Status (Pass/Fail), and Accuracy notes

## Test Execution Notes

- **Character-by-character typing**: The runner types inputs slowly (30ms per character) to trigger the Google Transliteration API in real-time.
- **Wait time**: 3 seconds allocated for conversion to complete after input.
- **Pass criteria**:
  - **Positive tests**: PASS if Tamil script characters are detected in output (indicates successful conversion).
  - **Negative tests**: PASS if no conversion occurs (as expected for edge cases).

## Test Categories Covered

### Sentence Structures

- Simple sentences
- Compound sentences (multi-clause)
- Complex sentences (with conditions)
- Interrogative (questions)
- Imperative (commands)
- Positive and negative forms

### Grammatical Forms

- Past, present, and future tenses
- Negation patterns
- Pronoun variations (singular/plural)
- Polite vs. informal phrasing

### Input Variations

- **Length**: Short (≤30 chars), Medium (31–299 chars), Long (≥300 chars)
- **Mixed content**: English + Tamil script
- **Brand/place names**: Proper nouns, common English words
- **Formatting**: Punctuation, numbers, dates, times, units
- **Spacing**: Multiple spaces, line breaks, joined words
- **Slang & colloquialism**: Informal speech patterns

### Edge Cases

- Chat shorthand (e.g., "thx")
- SMS abbreviations (e.g., "u r")
- Excess punctuation
- Empty/whitespace-only inputs
- Different language input (non-Tamil)
- Numeric-only inputs
- Symbol-only inputs

## Known Limitations

1. **Joined word tokens**: Very long concatenated words may not convert reliably.
2. **Full-text match**: The system produces word-by-word conversions; some outputs may contain mixed English/Tamil depending on input structure and transliteration rules.
3. **Shorthand unsupported**: Chat/SMS shorthand (e.g., "thx", "u r") is expected to fail and is intentionally tested as negative cases.

## References

- [Playwright Documentation](https://playwright.dev/)
- [Changathi Tamil Converter](https://tamil.changathi.com/)
- [Tamil Unicode Character Set](<https://en.wikipedia.org/wiki/Tamil_(Unicode_block)>)

## Author Notes

This test suite demonstrates functional testing best practices including:

- Automated test execution with clear pass/fail criteria
- Coverage of functional and UI-related behaviors
- Edge case and negative test scenarios
- Real-time output validation
- Detailed test documentation and results logging

---

_Last updated: 31 January 2026_
