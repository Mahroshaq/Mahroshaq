# ERP inventory and accounting

> Independent test-design case study for a fictional application. Requirements and data are assumed; no live execution or observed defects are claimed.

## Scope
Stock movements and ledger integrity. Functional, negative, boundary and regression coverage.

## Preconditions and test data
Store A stock 10; B stock 0; negative stock disabled; invoice $100. Reset to baseline before each case unless specified. Use a fictional staging environment.

## Test case specification

| ID | Scenario | Type | Priority | Test steps | Expected result |
|---|---|---|---|---|---|
| TC-01 | Receive stock | Positive | Medium | Receive 5 into A | A becomes 15 |
| TC-02 | Issue stock | Positive | High | Issue 3 from A | A becomes 7 |
| TC-03 | Excess issue | Negative | High | Issue 11 from A | Rejected; A stays 10 |
| TC-04 | Transfer | Positive | High | Transfer 5 from A to B | A=5; B=5 |
| TC-05 | Post invoice | Positive | High | Post $100 invoice | Balanced debit and credit |
| TC-06 | Duplicate invoice | Negative | High | Submit same invoice reference twice | No duplicate posting |
| TC-07 | Exact stock | Boundary | High | Issue 10 from A | A becomes 0 |

## Illustrative defect report — BUG-001

- **Title:** Stock transfer updates only source balance
- **Module:** Stock movements and ledger integrity
- **Environment:** Fictional staging build; browser/version to be recorded during real execution
- **Preconditions:** Store A stock 10; B stock 0; negative stock disabled; invoice $100
- **Reproduction steps:** Transfer 5 from A to B; reopen balances
- **Expected result:** A=5; B=5
- **Hypothetical actual result:** A=5; B=0
- **Suggested severity:** High
- **Suggested priority:** High (subject to triage)
- **Business impact:** Incorrect workflow state can affect downstream operations and user confidence.
- **Evidence:** Not applicable to a hypothetical report; attach screenshots/logs for a real defect.

## Regression checklist
- [ ] Receive stock — verify expected behavior after changes.
- [ ] Issue stock — verify expected behavior after changes.
- [ ] Excess issue — verify expected behavior after changes.
- [ ] Transfer — verify expected behavior after changes.
- [ ] Post invoice — verify expected behavior after changes.
- [ ] Duplicate invoice — verify expected behavior after changes.
- [ ] Exact stock — verify expected behavior after changes.
- [ ] Verify persistence after refresh and navigation.
- [ ] Check supported desktop and mobile layouts.

## Exit criteria for future execution
All critical workflows pass, high-severity defects are resolved or explicitly accepted, and execution evidence is recorded.
