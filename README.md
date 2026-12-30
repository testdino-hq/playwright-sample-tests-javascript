# Ecommerce-demo-test-playwright

Automated end-to-end tests for Ecommerce Demo store using [Playwright](https://playwright.dev/).

---

## Project Structure

- `pages/` — Page Object Models
- `tests/` — Test specifications
- `playwright.config.js` — Playwright configuration
- `playwright-report/` — HTML test reports
- `.github/workflows/test.yml` — CI/CD pipeline

---

## Prerequisites

- [Node.js](https://nodejs.org/) v16+
- [npm](https://www.npmjs.com/)

---

## Installation

```sh
npm install
```

---

## Local Test Execution

Run all tests:
```sh
npx playwright test
```

View the HTML report:
```sh
npx playwright show-report
```

---

## TestDino Integration

This project sends results to [TestDino](https://testdino.com/) with the `@testdino/playwright` reporter, which is set up in `playwright.config.js`.

### Local Execution

Set your TestDino API key, then run the tests. Results stream to TestDino while they run:

```sh
export TESTDINO_TOKEN="your-token"
npx playwright test
```

---

## CI/CD Pipeline Integration

### GitHub Actions

Save your API key as a repository secret named `TESTDINO_TOKEN`. In `.github/workflows/test.yml`, each shard saves a blob report, and the merge job sends all of them to TestDino as one test run:

```yaml
- name: Merge reports and send them to TestDino
  env:
    TESTDINO_TOKEN: ${{ secrets.TESTDINO_TOKEN }}
  run: npx playwright merge-reports --config=playwright.config.js ./all-blob-reports
```

To learn more, see [Send a finished report](https://docs.testdino.com/cli/testdino-playwright-nodejs#send-a-finished-report).

---

## Continuous Integration

Automated test runs and report merging are configured in `.github/workflows/test.yml`.

---

## Contributing

Pull requests and issues are welcome!

---

## License

