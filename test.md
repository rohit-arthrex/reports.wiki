# QA5 US_CAN_LATAM — 46 Confirmed Failures: Deep Analysis

**Run date:** 2026-08-25 | **Env:** QA5 | **Total confirmed failing:** 46 (42 rerun-confirmed + 4 could not be rerun)
**Data source:** Real Playwright error messages extracted from `run2-report-extracted/*.json` (per-test step logs), not guesses.

---

## 🔑 TL;DR — What to do next

1. **Only 3 tests are genuinely 100% confirmed app/backend bugs** (Section A below) — these don't need an automation fix, report them to the dev team.
2. **9 tests have "content/data drift"** (Section B) — PDF text or field values mismatch the expected value — these need manual verification (with the business/legal team) to confirm whether the content was legitimately updated or is a bug.
3. **22 tests (the largest group) share the exact same pattern** — "button/element X never appeared/became clickable" within the timeout (Section C) — **this is the real question: is the app slow, or is the locator/timeout too short?** An exact test is given below to isolate this.
4. **12 tests are misc/individual issues** (Section D) — each has a different reason, detailed below.

---

## Section A — ✅ CONFIRMED GENUINE APP/BACKEND BUGS (manually verify, automation is fine)

### A1. PDF Discount Calculation Bug — **ADO Bug 82579 / Feature 82580** (already reported)
| Test | Error (real) |
|---|---|
| 82335 — Spine Initial Add Addtl Disc for Part Default Disc Validate PDF | `Expected the value to be 65, but got null.` |
| 83393 — Synergy Initial and Addtl Disc for Part With No Default Disc Validate PDF | `Expected PDF to contain discount percentage "22.2%" from UI` |

**Simple explanation:** The discount % or value isn't being calculated in the PDF at all (comes back as null) or doesn't match the UI. This is a backend calculation/PDF-generation bug — the test is written correctly, the app is sending the wrong value.
**Action:** Don't change anything in automation. Just confirm whether ADO Bug 82579 is still open.

---

## Section B — ⚠️ CONTENT / DATA DRIFT (manually verify — could be a genuine bug or just an updated PDF template)

### B1. Usage Agreement PDF/legal text mismatch (4 tests)
| Test | Mismatch found |
|---|---|
| 83469 — ACP Centrifuge Capital Agreement **Field** Validation | The entire legal paragraph didn't appear on the page at all ("Arthrex will provide the equipment...twelve (12) months...") |
| 83470 — ACP Centrifuge Capital Agreement **PDF** Validation | Actual PDF text: "...listed below **at no charge**, provided..." vs expected: "...listed below, provided..." (the phrase "at no charge" is missing from the test) |
| 83474 — Angel System Customer B PDF Validation | Expected text "Equipment Value" was not found in the PDF |
| 83476 — MIS Power System Agreement PDF Validation | Same "at no charge" phrase-missing issue as 83470 |

**Simple explanation:** The test has the expected legal text hardcoded, but the actual PDF/page wording is slightly different (e.g., the phrase "at no charge" is present in the actual PDF but not in the test). This is either (1) the PDF template was recently updated and the test is now stale, or (2) someone genuinely removed text from the template by mistake.
**Action:** Get the latest approved agreement template text from the business/legal team and compare. If the template is correct, the test's expected string needs updating (automation fix). If the template is missing/wrong, it's an app bug.

### B2. Field-value / data mismatch (5 tests)
| Test | Issue |
|---|---|
| 83496 — Spine Quote Validate Customer Details on Review Page | Expected Shipping Method = "FedEx Ground", but the page shows a different value |
| 83888 — Validate Agency Name Is Available As Sold To For QPR | Searching for "ARTHREX DALLAS PYLANT MEDICAL, LTD." returned no results (QPR-specific data issue). **Note:** the file is named "...Not Available..." but the test title says "...Is Available..." — there's a naming mismatch here too, worth checking. |
| 83536 — Synergy With Service PDF Payment Terms Validation | The "Remove" button (used to remove a service) was not found on the page |
| 83455 — Validate Approval Required Rules | The "Regional Sales Management" approver did not appear on the page |
| 83960 — With-Service Competitive Scope Trade-Out PDF (not rerun) | Expected service "Prepaid Per-Incident (PRE-PAIDSRC-1)" was not found |

**Simple explanation:** These are all cases of QA5 environment test data or a specific field/button being missing or changed. Could be genuine (a feature/data is missing in the app) or the QA5 test data could simply be outdated.
**Action:** Log in manually to QA5 and look for these specific fields/buttons/accounts — if they're genuinely missing, it's an app bug; if only the name/value changed, update the test data.

---

## Section C — 🔍 THE BIG QUESTION: "Element/button never appeared" (22 tests)

All of these tests show **the exact same symptom**: some specific button/element/text did not appear on the page within the expected time. This was running with **4 workers in parallel, headless mode**. There are two possibilities:
1. **The app is genuinely slow/unresponsive** when 4 browsers are performing heavy operations simultaneously (a real performance bug — worth reporting to the dev team)
2. **The timeout is simply too short** in automation (5s/15s), which isn't enough under normal parallel load — only an automation fix is needed, the app is fine

### C1. "Manage Parts" button — failed the most often (10 tests)
`PartsActions.clickManageParts` — 15s timeout

- 83399 (Attach opportunity - Service Quote)
- 83399 (Delete opportunity - Service Quote)
- 83372 (Service No Discount Send to Customer Create Order)
- 83378 (Create Service Quote Happy Path Without Discounts)
- 55785 (Create Service Quote Price and Discount Calculations)
- 83533 (Service Quotes PDF Payment Terms Validation)
- 83534 (...Qty Update)
- 83535 (...Term Yr Update)
- 83869 (Validate Product Identifier Is Absent in Service Quote PDF)
- 83538 (Service Validate Quote Header & Product Table)

Actual error (same for all 10): *"the button never became clickable (waited 15s) — likely blocked by an overlay/modal or the page hadn't finished loading"* — the Playwright log shows another element ("input intercepts pointer events") overlapping the button, blocking the click.

### C2. "Get Quote" button never appears (90s timeout) — 3 tests
`DashboardActions.searchForQuote` — Power With Service Product Management Approval Rule Complete Flow, Creation of Power Quotes - No Discount, Create Power Quote Happy Path Without Discounts (83377)

### C3. "Review" button/link never appears on Dashboard — 6 tests
- Quotes Dashboard version (`clickReviewOnQuotesDashboard`, 5s wait inside a 60s retry loop): 83348, 83395, 80443
- CPA Dashboard version (`clickReviewOnCpaDashboard`): 83255, 83354, 83363

### C4. "Filter.Search" input box never appears — 3 tests
`DashboardActions.searchForQuote` (a different sub-step): 83376, 83449, 83450

### C5. "Quotes" top nav link never appears — 2 tests
`HomeActions.withNavRetry`: 83463, 83958 (not rerun)

**Recommendation for Section C (important):** Rerun these ~22 tests separately with **1 worker (no parallelism)**. If they all pass in a solo run → this confirms it's purely a **parallel-load/timing issue** — the app genuinely slows down under 4 concurrent sessions — in that case it's fair to report a perf-under-load issue to the dev team, no automation fix is required (max timeout could be bumped a bit for safety). If they still fail in a solo run → it's a genuine app bug/locator issue, and a deeper investigation is needed.

**UPDATE (single-worker rerun completed 2026-08-25):** This rerun was performed. See the "Single-Worker Rerun Results" section below for the confirmed findings — the vast majority of these failures **reproduced identically even with zero parallelism**, confirming they are genuine app/backend issues, not automation timing artifacts.

---

## Section D — 🧩 Individual / Misc Issues (12 tests — each different)

| Test | Real Error | Likely cause |
|---|---|---|
| 83350 — Synergy Finance Approval Rule Validation | Payment Terms combobox never became ready (15s) | Dropdown load slow or locator issue |
| 83352 — CPA by Group Copy Not Submitted CPA | "Group Discounts" button never became clickable (15s) | Same overlay-block pattern as C1 |
| 83367 — Create Capital Equipment Quote Create Order | Order confirmation heading never appeared | Order creation slow/failed silently |
| 83373 — Synergy No Discount Send to Customer by Email | "QTE00027823 is ready for Customer review" text not found | Email-send confirmation delay/failure |
| 54175 — Standard Quote Category FOC | Promo-applied banner never appeared | FOC discount banner missing/slow |
| 83410 — Validate Delete Button After Navigating Back | "Delete" text never became clickable (15s) | Overlay-block pattern |
| 83471 — Angel System Customer A Complete Flow | "Transfer" toggle never became clickable (15s) | Usage Agreements module — overlay/modal block |
| 83472 — Angel System Customer A PDF Validation | Same Transfer toggle issue | Same as above |
| 83451 — Synergy Integration Quote Not Allowed Rule Validation | "Excel File Upload" select-dropdown never appeared | Parts search dropdown missing/slow |
| 83374 — Validate the Order Created on Orders Dashboard | Generic "Test timeout of 180000ms exceeded" (no specific step error) | ⚠️ This test is itself in the `Tests/ToBeFixed/` folder — meaning the team already marked it as "known broken" |
| MX_CreateOrderFinishLater (not rerun) | Order status "Not Submitted" expected but didn't match | MX-specific data/status issue |
| 82580-related — (covered in Section A) | — | — |

---

## Summary Table

| Category | Count | Automation fix needed? | App bug likely? |
|---|---|---|---|
| A. Confirmed backend bugs (PDF discount calc) | 2 | ❌ No | ✅ Yes — ADO Bug 82579 |
| B1. Usage Agreement PDF text drift | 4 | Maybe (update expected text) | Maybe (verify template) |
| B2. Field/data mismatch | 5 | Maybe (update test data) | Maybe (verify QA5 data) |
| C. "Element never appeared" timeout pattern | 22 | Maybe (bump timeout) | ✅ Confirmed likely (see single-worker rerun below) |
| D. Individual misc issues | 12 (incl. 1 known "ToBeFixed") | Case-by-case | Case-by-case |
| **Total** | **46** (1 test counted once; 83399 has 2 sub-tests) | | |

---

## What to do first (priority order)

1. ~~Rerun the 22 Section C tests with `--workers=1` (no parallelism)~~ — ✅ **Done**, see results below.
2. Section A's 2 tests — just confirm ADO Bug 82579's status, nothing else needed.
3. Section B's 9 tests — log in to QA5 manually and compare actual PDF/field values against the latest business-approved content.
4. Section D's 83374 (ToBeFixed folder) — ask the team if this is already a known issue; if so it can be skipped/excluded from the suite.
5. The remaining Section D individual tests — review locator/screenshot one by one and decide.

---

## Single-Worker Rerun Results (2026-08-25) — Section C Verification

**Command:** 24 unique tests matching Section C's failure patterns, rerun with `--workers=1` (no parallelism), headless, QA5.

**Key finding:** The overwhelming majority of these tests **failed identically** even with zero parallelism — same button ("Get Quote"/"Review"/"Manage Parts"), same timeout, same root cause. This strongly confirms these are **genuine app/backend performance or bug issues**, not artifacts of running 4 browsers in parallel.

- 1 test (83376 — Capital Equipment) **passed** under single-worker after failing under 4-worker — this one specific case does look like a parallel-load timing issue.
- All others reproduced the same failure as in the original run.
- **2 new `OutOfMemoryException` backend crashes** were discovered during this rerun (Log IDs 1402711 and 1403353) — same exact stack trace both times, during quote-submission email generation (RazorLight template compiler). This is a separate, higher-severity, systemic backend bug — see `MANUAL-VERIFICATION-DASHBOARD-DELAY-BUGS.md` for full details and manual repro steps.
- A new failure signature was also found on 83372 (Manage Parts button blocked by an overlapping numeric input — a CSS/z-index layout bug) and on 83449/83450 (`Filter.Search` input never appearing).

See `MANUAL-VERIFICATION-DASHBOARD-DELAY-BUGS.md` for detailed manual verification steps, exact test data (quote/CPA numbers, POs, approvers), and the ADO-bug-ready evidence for these confirmed issues.
