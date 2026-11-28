# Agent Testing Guide

- Unit and component tests live in `src/test/__tests__/` and run in jsdom through Vitest. Use the `Run All Unit Tests` task through `runTask` for the full suite, or `Run UI Unit Tests` for the interactive Vitest UI.
- Browser tests live in `src/test/browser/` and run through Playwright. Use the `Run Browser Tests` task; it runs `npm run test:browser`, which builds the extension and starts the browser fixture servers automatically.

## Validation

- Before the first test, agree with the user on the test approach and coverage.

## Test quality

Test observable behavior with specific outcomes. Avoid placeholder tests, method-existence checks, or non-null assertions that do not meaningfully validate behavior.
