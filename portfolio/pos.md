# POS and restaurant order management

> Independent test-design case study for a fictional application. Requirements and data are assumed; no live execution or observed defects are claimed.

## Scope
Order lifecycle and kitchen synchronization. Functional, negative, boundary and regression coverage.

## Preconditions and test data
Cashier and kitchen roles; table T1; item A $10; item B $5. Reset to baseline before each case unless specified. Use a fictional staging environment.

## Test case specification

| ID | Scenario | Type | Priority | Test steps | Expected result |
|---|---|---|---|---|---|
| TC-01 | Create order | Positive | Medium | Select T1; create order | Unique order ID |
| TC-02 | Add menu item | Positive | High | Add A twice | Subtotal $20 |
| TC-03 | Send to kitchen | Positive | High | Send order once | One linked ticket |
| TC-04 | Modify sent order | Positive | High | Add B; send update | Only delta or linked update appears |
| TC-05 | Cancel item | Positive | High | Remove B; confirm | Subtotal and kitchen state updated |
| TC-06 | Unauthorized discount | Negative | High | As cashier without permission apply discount | Rejected |
| TC-07 | Zero quantity | Boundary | High | Set A quantity to zero | Reject or remove according to rule |

## Illustrative defect report — BUG-001

- **Title:** Duplicate kitchen ticket after order update
- **Module:** Order lifecycle and kitchen synchronization
- **Environment:** Fictional staging build; browser/version to be recorded during real execution
- **Preconditions:** Cashier and kitchen roles; table T1; item A $10; item B $5
- **Reproduction steps:** Send A to kitchen; add B; send update
- **Expected result:** Linked update only
- **Hypothetical actual result:** Duplicate full ticket
- **Suggested severity:** High
- **Suggested priority:** High (subject to triage)
- **Business impact:** Incorrect workflow state can affect downstream operations and user confidence.
- **Evidence:** Not applicable to a hypothetical report; attach screenshots/logs for a real defect.

## Regression checklist
- [ ] Create order — verify expected behavior after changes.
- [ ] Add menu item — verify expected behavior after changes.
- [ ] Send to kitchen — verify expected behavior after changes.
- [ ] Modify sent order — verify expected behavior after changes.
- [ ] Cancel item — verify expected behavior after changes.
- [ ] Unauthorized discount — verify expected behavior after changes.
- [ ] Zero quantity — verify expected behavior after changes.
- [ ] Verify persistence after refresh and navigation.
- [ ] Check supported desktop and mobile layouts.

## Exit criteria for future execution
All critical workflows pass, high-severity defects are resolved or explicitly accepted, and execution evidence is recorded.
