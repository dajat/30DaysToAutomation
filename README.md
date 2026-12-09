# 30 Days to Automation

**Playwright · JavaScript · GitHub Actions · API Testing · Cross-Browser CI**

## Business problem

Manual regression tests slow feedback; inconsistent CI makes failures harder to diagnose. This guided portfolio explores repeatable automated checks for release confidence.

## Approach and solution

Building on QA practices, Playwright tests student, scheduling, API, and Mini-Shop workflows. GitHub Actions executes suites; reports, screenshots, traces, and videos support troubleshooting.

| Engineering area | Evidence |
| --- | --- |
| Cross-browser UI testing | [Browser tests and CI workflow](.github/workflows/playwright.yml) |
| API and smoke tests | [CI/CD Playwright workflow](.github/workflows/ci-cd-playwright.yml) |
| Checkout validation | [Mini-Shop workflow](.github/workflows/mini-shop-playwright.yml) |

## Results and business value

The [troubleshooting retrospective](docs/troubleshooting-and-rca.md) documents fixes to dependency reproducibility, selectors, test isolation, and CI environments. Three PR workflow runs were reported successful; this does not prove every test passed.

The work demonstrates systematic debugging and automated feedback, not measured production savings.

## Technical documentation

- [Project guide: suites, workflows, and API commands](docs/project-guide.md)
- [Engineering challenges](docs/engineering-challenges.md)
- [Root cause analysis](docs/troubleshooting-and-rca.md)

**Next step:** Align documented Node.js runtimes and extend automated validation into an AWS deployment pipeline.
