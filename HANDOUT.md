# Practice Lab — Student Handout

*A hands-on Playwright lab for testers. By Avneet Dhanoa (QualityFirstQA LLC).*

Work through this top to bottom. Each step has a **Do** (run something) and a **Check** (what you should see). Tick the checkpoints as you go — if a Check fails, stop and fix it before moving on.

**Time:** ~90 minutes (more if you explore). **You need:** Node.js 20+, a terminal, and Java 11+ if you want the Allure reports.

---

## The one idea to hold onto: a good test is a skeptic

A weak test asks the page, *"Did that work?"* and believes the answer. A strong test **never trusts the thing it's testing to grade its own homework.** It works out the right answer independently, then compares.

That's the whole mindset of this repo:

- The store says the total is **$54.00**. A skeptic doesn't read that number off the screen and assert it equals itself — it **re-computes the price from the rules** (`support/pricing.ts`) and checks the page matches.
- The bank says your balance is **$7,707.30**. A skeptic runs the amortization math itself and compares — which is how this suite **catches four planted money bugs** nobody told it about.
- An AI agent says *"I added it to your cart."* A skeptic checks **what the agent did**, not what it said.

Everywhere in this lab, the pattern is: **independent oracle, then compare.** Keep that phrase in your head.

---

## Part 1 — Set up

**Do:**
```bash
npm install
npx playwright install chromium
```

**Check** ☐ Both finish with no errors.

> Tests run against the **live** lab (dhanoapartners.com) by default, with 2 workers so the site's rate limit (100 API requests / 10s / IP) doesn't block you. All data is synthetic — never put real personal data in a test.

---

## Part 2 — Smoke first, then the full suite

**Do:**
```bash
npm run test:smoke
```
This runs only the key journeys tagged `@smoke` — a fast "is anything badly broken?" check.

**Check** ☐ The smoke tests pass.

**Then the whole thing:**
```bash
npm test
```

**Check** ☐ You get a large green run (the suite is **255 tests** across 16 spec files). A few may be slow against the live site — that's the rate limit, not a bug.

☐ Write down: how long did the full run take? _______

---

## Part 3 — Read the two reports

Testers live in reports. This repo writes two, for two different audiences.

**Do (for debugging — traces, screenshots, each step):**
```bash
npm run report
```

**Check** ☐ The Playwright HTML report opens. Click any test → open its **trace** → scrub the timeline and watch the actions replay.

**Do (for sharing — suites, timelines, history, categories):**
```bash
npm run allure:generate
npm run allure:open
```

**Check** ☐ The Allure report opens (needs Java 11+). This is the view you'd show someone who doesn't read code.

☐ Which report would you send to a developer to fix a failure? Which to a manager? _______

---

## Part 4 — See the skeptic catch a real bug (the bank)

This is the heart of the lab. Open `specs/bank.spec.ts` and `support/pricing.ts` alongside it.

**Do:** run the bank suite.
```bash
npm run test:bank
```

**Check** ☐ It passes against the healthy site.

**Now break the bank on purpose.** The site can inject a money bug with a header. Find where `specs/bank.spec.ts` uses `X-Bank-Bug` and read the four defect names: `double_post`, `limit_off_by_one`, `rounding`, `stale_balance`.

☐ Pick one defect. In your own words: what would go wrong, and **which independent calculation** in the test would catch it? _______

> The point: the test isn't reading the bank's number and trusting it. It computes the running balance (or the loan payment via the amortization formula) itself, then compares. That's why a planted off-by-one or rounding bug has nowhere to hide.

---

## Part 5 — Stable locators and no sleeps

Open any spec and notice two habits that make these tests reliable:

- **Test IDs first, then roles/labels. No XPath, no CSS chains tied to layout.** Find a `getByTestId` and a `getByRole` in `specs/shop.spec.ts`.
- **No `sleep`.** Every wait is an assertion that retries — `toHaveText`, `toBeEnabled`, `expect.poll`. Search the repo for a hard sleep. (You won't find one.)

☐ Find one `expect.poll` or `toHaveText` and explain what it waits *for* (a condition), not how *long* it waits. _______

---

## Part 6 — AI-era testing samples

Small, readable examples of the ideas the course teaches. Run each and read it.

**Self-healing (fallback) locators** — watch a plain locator break on a "release," then a fallback chain survive it:
```bash
npm run demo:broken    # plain locators on UI v2: FAILS (this is expected)
npm run demo:healed    # fallback chain: passes, and logs each fallback it used
```
☐ UI v2 renames `add-to-cart` → `add-to-bag`. The fallback chain (`support/fallback-locator.ts`) tries test ID, then role + name, then text. ☐ What did `demo:healed` log about which fallback it fell back to?

**RAG, LLM-as-judge, and AI agent** samples together:
```bash
npm run test:ai
```
☐ In `specs/agent.spec.ts`, find the assertion that checks **what the agent did** (the resulting state), not the agent's claim. That's the skeptic again.

---

## Part 7 — Failure triage (release night)

**Do:**
```bash
npm run demo:triage
```
This replays a nightly run where **four things break, eight tests go red, but only two are real bugs** — then sorts each failure by likely cause using simple rules on the error text and retry history.

**Check** ☐ Compare the output with the table at the top of `specs/triage/release-night.spec.ts`.

☐ **The exercise:** the basic rules get **one** failure wrong — the error text can't tell a missing element from a page whose backend is down. Which one, and **what extra evidence** (a screenshot? a health check? a network log?) would let a smarter triage tell them apart? _______

---

## Part 8 — Your turn (exercises)

1. **Catch a planted bug end to end.** Pick one `X-Bank-Bug` defect, write a focused test that turns it on, and prove the independent oracle catches it — *and* that the same test passes with the bug off. (Every checker must be tested both ways.)
2. **Add a "remove from cart" check** to `specs/checkout.spec.ts`: add a line, remove it (handle the confirm), then assert the total recomputed by `pricing.ts` matches the page.
3. **Fix the triage miss** from Part 7: describe the extra evidence and sketch the rule that would sort that failure correctly.
4. **Turn a planted a11y bug into a test:** `specs/a11y.spec.ts` proves axe finds four planted bugs. Pick one and write the smallest test that fails on it and passes once it's fixed.

---

## Done — what you should be able to say now

Tick each once you can explain it to the person next to you:

- ☐ Why a good test uses an **independent oracle** instead of reading the page's own number.
- ☐ How this suite **catches planted money bugs** the test was never told about.
- ☐ Why **test IDs + retrying assertions** (not XPath + sleeps) make a suite reliable and parallel-safe.
- ☐ The difference between the **Playwright report** (debug) and the **Allure report** (share).
- ☐ Why you test an AI feature by checking **what it did**, not what it said — and why triage sometimes needs **more evidence** than the error text.

---

*Part of a five-repo portfolio — this is the hub. Companions: [ai-agents-lab](https://github.com/dhanoapartners/ai-agents-lab), [k6-lab](https://github.com/dhanoapartners/k6-lab), [mobile-lab](https://github.com/dhanoapartners/mobile-lab), [selenium-migration-lab](https://github.com/dhanoapartners/selenium-migration-lab). All data synthetic.*
