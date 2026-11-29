# Student Wallet — Traceability Matrix

Updated: 29 November 2026. Related issue: #42.

This matrix links all 13 functional and 7 non-functional requirements to their user stories, use cases, test cases, automated checks and recorded outcomes. Initial execution took place on 22–23 November 2026. Later corrective actions are identified separately below.

Sources: [requirements](../02-Requirements/requirements.md), [user stories](../02-Requirements/user-stories.md), [use case diagram](../02-Requirements/use-case-diagram.drawio.svg), [use case descriptions](../02-Requirements/use-case-descriptions.md), [test cases](test-cases.md), [test results](test-results.md) and [UAT results](uat-results.md).

Automated test filenames refer to `05-Final/prototype/tests/`. A dash means that no dedicated pytest file is listed for that row; the recorded outcome may instead rely on manual evidence, source review or the separate controlled checks in [supplemental-checks.txt](supplemental-checks.txt). A passing component test does not establish complete requirement coverage.

## Functional requirements

| Requirement | User story | Use case | Test cases | Automated tests | Status |
|---|---|---|---|---|---|
| FR-01 | US-01 | UC-02 | TC-01, TC-02 | — | Pass |
| FR-02 | US-02 | UC-03 | TC-03 | test_categorize.py, test_category_edit.py | Pass |
| FR-03 | US-03 | UC-05 | TC-04 | test_category_edit.py, test_dashboard.py | Pass |
| FR-04 | US-04 | UC-04 | TC-05 | test_dashboard.py | Pass |
| FR-05 | US-05 | UC-06 | TC-06 | test_budget.py, test_dashboard.py | Pass |
| FR-06 | US-06 | UC-07 | TC-07 | test_forecast.py; separate controlled conversion checks | Pass — see note 1 |
| FR-07 | US-07 | UC-08, UC-10 | TC-08, TC-09 | test_alerts.py, test_alert_target.py; separate AppTest boundary checks | Pass after target-reset fix and automated regression — see note 2 |
| FR-08 | US-08 | UC-14 | TC-10 | — | Not implemented |
| FR-09 | US-09 | UC-12 | TC-11 | — | Pass — manual read-only Dashboard comparison |
| FR-10 | US-10 | UC-11 | TC-12 | — | Not implemented |
| FR-11 | US-11 | UC-13 | TC-13 | — | Not implemented |
| FR-12 | US-12 | UC-09 | TC-14 | test_exchange_rates.py; separate refresh/fallback checks | Pass — refresh on app use, with a one-hour cache |
| FR-13 | US-13 | UC-01 | TC-15, TC-16 | test_auth.py | Pass for demo login and role navigation; registration Not implemented |

## Non-functional requirements

NFRs apply across the system and are not assigned individual user stories in the requirements documents.

| Requirement | User story | Use case | Test cases | Automated tests | Status |
|---|---|---|---|---|---|
| NFR-01 | — | UC-04 | TC-17 | — | Pass — approximate manual observation; see note 3 |
| NFR-02 | — | UC-02, UC-03 | TC-18 | — | Pass — import count/total and approximate timing; see note 3 |
| NFR-03 | — | UC-02, UC-04 | TC-19 | — | Pass — five student session records; see note 4 |
| NFR-04 | — | UC-01, UC-12 | TC-20 | test_auth.py; separate salted-hash and Sponsor guard checks | Pass within supported application actions |
| NFR-05 | — | UC-07, UC-09, UC-10 | TC-21 | Separate controlled offline AppTest in supplemental-checks.py | Pass — simulated 24/48-hour outage using an isolated cache |
| NFR-06 | — | — | TC-22 | GitHub Actions pytest workflow; repository ruleset review | Pass after required pytest check was added — see note 5 |
| NFR-07 | — | — | TC-23 | — | Pass — review of synthetic data and anonymous survey/UAT records |

## Evidence and follow-up notes

1. **Forecast conversion:** Manual testing showed the MYR forecast changing from RM400 to RM250 after an additional RM50 expense. The live-rate EUR values differed from the fixed-rate fixture. Separate controlled function checks at 1 EUR = 5 MYR returned EUR80 and EUR50. The exact fixed-rate conversion was not separately tested through the full UI.

2. **Target reset:** TC-09 initially failed because clearing a saved target restored its previous value. [Issue #86](https://github.com/matteoovalee/swe-student-wallet/issues/86) was resolved by [PR #88](https://github.com/matteoovalee/swe-student-wallet/pull/88), which added a **Use average** button and `test_alert_target.py`. The regression test checks removal of the saved target and use of the displayed average. The latest status reflects this revised interaction and automated regression evidence; a separate manual post-fix retest of the hosted app is not recorded. The original clearing-and-saving interaction should not be described as a successful manual retest.

3. **Performance:** TC-17 used 201 transactions rather than the planned 200. TC-17 and TC-18 timings were approximate tester observations, not instrumented measurements. The 500-row import confirmed 500 transactions and the expected RM125,250 total; every stored category was not independently exported and checked.

4. **Acceptance:** Five first-time international students from Taylor's identified September Food spending of RM65 within five minutes without reported assistance. They shared one signed-in session and all used EUR. Timing precision and other limitations are retained in `uat-results.md`.

5. **Merge checks:** TC-22 initially failed because successful tests were not required for merging. [Issue #87](https://github.com/matteoovalee/swe-student-wallet/issues/87) was closed after the repository configuration changed. Review on 29 November confirmed that the active [protect-main ruleset](https://github.com/matteoovalee/swe-student-wallet/rules/25620527) requires the `pytest` status check and one approving review. This is configuration verification, not a claim that a deliberately failing pull request was merged or tested.

6. **Unimplemented scope:** FR-08 selected-period export, FR-10 sponsor invitations and FR-11 category-list management remain unimplemented. Transaction category reassignment is distinct from admin category-list management. FR-13 is only partly implemented: demo-account login and role navigation passed, but registration is absent.

## Relationship to the initial results

The initial test-case execution remains **18 Pass, 2 Fail and 3 Not implemented**. This matrix preserves that history while identifying subsequent target-reset and merge-rule corrective actions. The automated suite initially recorded 76 passing tests; PR #88 reported 77 after adding the regression test. These automated test counts are separate from the 23 documented test cases. No new student sessions or manual retests were performed while updating this matrix.
