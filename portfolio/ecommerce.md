# E-commerce storefront

> Independent test-design case study for a fictional application. Requirements and data are assumed; no live execution or observed defects are claimed.

## Scope
Catalog, cart and checkout. Functional, negative, boundary and regression coverage.

## Preconditions and test data
Shopper; SKU A costs $20, stock 5; expired coupon OLD10. Reset to baseline before each case unless specified. Use a fictional staging environment.

## Test case specification

| ID | Scenario | Type | Priority | Test steps | Expected result |
|---|---|---|---|---|---|
| TC-01 | Search SKU A | Positive | Medium | Enter SKU A; submit | Matching product shown |
| TC-02 | Search unknown | Negative | High | Enter ZZZ999; submit | Empty state shown |
| TC-03 | Filter catalog | Positive | High | Select Shoes category | Only Shoes shown |
| TC-04 | Add to cart | Positive | High | Open SKU A; add one | SKU A quantity 1; subtotal $20 |
| TC-05 | Change quantity | Positive | High | Set quantity 2; save | Subtotal $40 |
| TC-06 | Expired coupon | Negative | High | Enter OLD10; apply | Rejected; total unchanged |
| TC-07 | Missing address | Negative | High | Leave address blank; submit checkout | Order not created; field error |
| TC-08 | Stock boundary | Boundary | High | Set quantity 5 then 6 | 5 accepted; 6 rejected |

## Illustrative defect report — BUG-001

- **Title:** Cart total remains unchanged after quantity update
- **Module:** Catalog, cart and checkout
- **Environment:** Fictional staging build; browser/version to be recorded during real execution
- **Preconditions:** Shopper; SKU A costs $20, stock 5; expired coupon OLD10
- **Reproduction steps:** Set quantity from 1 to 2
- **Expected result:** Subtotal $40
- **Hypothetical actual result:** Subtotal $20
- **Suggested severity:** High
- **Suggested priority:** High (subject to triage)
- **Business impact:** Incorrect workflow state can affect downstream operations and user confidence.
- **Evidence:** Not applicable to a hypothetical report; attach screenshots/logs for a real defect.

## Regression checklist
- [ ] Search SKU A — verify expected behavior after changes.
- [ ] Search unknown — verify expected behavior after changes.
- [ ] Filter catalog — verify expected behavior after changes.
- [ ] Add to cart — verify expected behavior after changes.
- [ ] Change quantity — verify expected behavior after changes.
- [ ] Expired coupon — verify expected behavior after changes.
- [ ] Missing address — verify expected behavior after changes.
- [ ] Stock boundary — verify expected behavior after changes.
- [ ] Verify persistence after refresh and navigation.
- [ ] Check supported desktop and mobile layouts.

## Exit criteria for future execution
All critical workflows pass, high-severity defects are resolved or explicitly accepted, and execution evidence is recorded.
