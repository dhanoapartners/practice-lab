# Architecture

How this repo's folders fit together. Read the diagram as a left-to-right story of one test run: **npm scripts** start Playwright, which runs the **specs**, which lean on reusable **page objects** and **helpers** (including the independent oracles), drive the **live lab site**, and leave behind **reports** that people and the triage script read afterwards. CI runs the whole thing on every push and nightly.

```mermaid
flowchart TB
    subgraph CFG["⚙️ Config — how the suite runs"]
        pkg["package.json<br/>npm scripts (test:smoke, test:bank...)"]
        pw["playwright.config.ts<br/>browsers, workers, reporters"]
        ts["tsconfig.json<br/>TypeScript strict mode"]
    end

    subgraph TESTS["🧪 specs/ — the tests themselves"]
        specs["16 spec files<br/>shop · checkout · bank · api<br/>a11y · locators · svg · AI samples"]
        triagespec["specs/triage/<br/>release-night.spec.ts"]
    end

    subgraph REUSE["♻️ Reusable test code (DRY layer)"]
        pages["pages/<br/>Page Objects<br/>ShopPage, CheckoutPage"]
        support["support/<br/>helpers &amp; oracles<br/>pricing · test-data · fixtures<br/>fallback-locator · healer"]
    end

    fixtures["📼 fixtures/<br/>catalog.har<br/>recorded API traffic"]

    SUT[("🌐 Live lab site<br/>store · REST API · bank")]

    subgraph OUT["📊 Outputs — what a run produces"]
        results["test-results/<br/>raw run data, traces"]
        pwrep["playwright-report/<br/>DEBUG: traces, steps, screenshots"]
        allure["allure-results/ + allure-report/<br/>SHARE: suites, timeline, history"]
        reports["reports/<br/>results.json (machine-readable)"]
    end

    triage["🔎 triage-basic/<br/>sorts failures by likely cause"]
    ci[".github/workflows/<br/>CI: push + nightly"]

    pkg --> pw --> specs
    specs --> triagespec
    specs --> pages
    specs --> support
    pages --> support
    support -. replays .-> fixtures
    specs --> SUT
    pages --> SUT
    SUT --> results
    results --> pwrep
    results --> allure
    results --> reports
    reports --> triage
    ci -. runs .-> pkg
```

## Every folder, top to bottom

| Folder / file | What it is | Why it's here |
|---|---|---|
| `specs/` | The 16 test files, one per area: shop, checkout, bank, api, a11y, locators, svg, network, hover, site, pages, plus the AI samples (healing, rag, eval, agent). | Where the actual assertions live. Start reading here. |
| `specs/triage/` | `release-night.spec.ts` — the staged "four things break" nightly run. | Feeds the triage exercise; failures here are *expected*. |
| `pages/` | Page Objects (`ShopPage`, `CheckoutPage`). | Hide selectors and page actions behind methods so specs stay readable and change in one place. |
| `support/` | Shared helpers and **independent oracles**: `pricing.ts` (re-computes totals), `test-data.ts` (all fixed values), `fixtures.ts` (hands tests ready-made page objects), `fallback-locator.ts` / `healer.ts` / `healing-reporter.ts` (self-healing), `lab.ts`, `locators.ts`, `rag-checks.ts`, `mock-server.mjs`. | The DRY layer. The oracles are what let the suite grade the site's answers instead of trusting them. |
| `fixtures/` | `catalog.har` — recorded API traffic (git-ignored; record with `npm run har:record`). | Lets the network spec replay real responses offline. |
| `triage-basic/` | `triage.ts` — sorts a run's failures by likely cause from error text + retry history. | The failure-triage sample; reads the `reports/` output. |
| `reports/` | `results.json` from the last run. | Machine-readable results the triage script consumes. |
| `playwright-report/` | The Playwright HTML report (`npm run report`). | The **debug** view: traces, screenshots, step-by-step actions. |
| `allure-results/` → `allure-report/` | Raw Allure data, then the generated Allure site (`npm run allure:*`). | The **share** view: suites, timelines, history, categories for non-coders. |
| `test-results/` | Playwright's raw per-run artifacts (traces, `.last-run.json`). | Regenerated every run; git-ignored. |
| `.github/workflows/` | `playwright.yml` — CI pipeline. | Runs typecheck → smoke → the rest, on every push, PR and nightly. |
| `playwright.config.ts` | Browsers, workers, base URL, reporters. | The knobs for *how* the suite runs. |
| `package.json` | The `npm run ...` scripts. | The entry points — every workflow in this repo is a named script. |
| `tsconfig.json` | TypeScript strict-mode settings. | `npm run typecheck` checks every file against it. |

> **Build outputs vs. source.** `allure-results/`, `allure-report/`, `playwright-report/`, `test-results/`, `reports/` and `fixtures/*.har` are generated — they're in `.gitignore` and appear only after you run the suite. The folders you *edit* are `specs/`, `pages/`, `support/` and `triage-basic/`.
