# 30 Days to Automation — Project Guide

[← Back to the concise portfolio overview](../README.md)

This guide retains the original README's suite references, workflow links, report details, and local API test commands. Linked project files use paths relative to this `docs/` directory.

> **Runtime alignment to verify:** The original guide below specifies Node.js 24 for local API tests, but the root `package.json` declares `26.x`, and the workflows use different Node settings. Confirm the appropriate runtime before relying on these steps. Aligning these versions is future work, not a verified fix.

# 30 Days to Automation

A Playwright and JavaScript test automation portfolio built during a 30-day challenge. It covers cross-browser UI testing, API checks, and test reporting in GitHub Actions.

## What to review

| Area | Coverage | GitHub Actions |
| --- | --- | --- |
| [Browser suite](../playwright.config.js) | Student and schedule workflows in Chromium, Firefox, and WebKit | [Playwright runs](https://github.com/dajat/30DaysToAutomation/actions/workflows/playwright.yml) |
| [API and smoke tests](../CI-CD/playwright.config.js) | JSONPlaceholder response checks, shop smoke tests, and a manual bank login check with GitHub Actions secrets | [CI/CD runs](https://github.com/dajat/30DaysToAutomation/actions/workflows/ci-cd-playwright.yml) |
| [Mini-Shop checkout](../Mini-Shop-Project/tests/checkout.spec.js) | Cart preservation through sign-in and navigation to checkout | [Mini-Shop runs](https://github.com/dajat/30DaysToAutomation/actions/workflows/mini-shop-playwright.yml) |

The [student tests](../tests/student.spec.js) use unique test data and clean up after each test. The workflows are configured to upload HTML reports, and the CI/CD workflow also collects available failure traces and videos.

## Try the API suite

From a checkout, use Node.js 24 to run the standalone API suite against the public JSONPlaceholder service.

```sh
cd CI-CD
npm ci
npm test -- --project=api
npx playwright show-report
```

## 📚 Documentation

- [Engineering challenges](engineering-challenges.md) explains test design, CI reproducibility, and debugging trade-offs.
- [Weekly exercises](../playwright.learning.config.js) cover locator practice and failure artifacts. [Week 4](../Week-Four-Learning/README.md) walks through the browser smoke workflow.
