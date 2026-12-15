# Hotel and event booking

> Independent test-design case study for a fictional application. Requirements and data are assumed; no live execution or observed defects are claimed.

## Scope
Room availability and event pricing. Functional, negative, boundary and regression coverage.

## Preconditions and test data
Room R1 available June 10–12; event package $20/head; capacity 100. Reset to baseline before each case unless specified. Use a fictional staging environment.

## Test case specification

| ID | Scenario | Type | Priority | Test steps | Expected result |
|---|---|---|---|---|---|
| TC-01 | Search rooms | Positive | Medium | Search June 10–12 | R1 listed |
| TC-02 | Book room | Positive | High | Select R1; confirm dates | Reservation created |
| TC-03 | Overlapping booking | Negative | High | Book R1 June 10–12; attempt June 11–13 | Second booking rejected |
| TC-04 | Guest count | Positive | High | Change 50 to 60 guests | Total $1200 |
| TC-05 | Cancel reservation | Positive | High | Cancel eligible booking | Room becomes available |
| TC-06 | Staff permissions | Negative | High | As read-only staff attempt booking edit | Rejected |
| TC-07 | Capacity boundary | Boundary | High | Enter 100 then 101 guests | 100 accepted; 101 rejected |

## Illustrative defect report — BUG-001

- **Title:** Booking accepts overlapping reservation
- **Module:** Room availability and event pricing
- **Environment:** Fictional staging build; browser/version to be recorded during real execution
- **Preconditions:** Room R1 available June 10–12; event package $20/head; capacity 100
- **Reproduction steps:** Book R1 June 10–12; attempt June 11–13
- **Expected result:** Second booking rejected
- **Hypothetical actual result:** Both bookings accepted
- **Suggested severity:** High
- **Suggested priority:** High (subject to triage)
- **Business impact:** Incorrect workflow state can affect downstream operations and user confidence.
- **Evidence:** Not applicable to a hypothetical report; attach screenshots/logs for a real defect.

## Regression checklist
- [ ] Search rooms — verify expected behavior after changes.
- [ ] Book room — verify expected behavior after changes.
- [ ] Overlapping booking — verify expected behavior after changes.
- [ ] Guest count — verify expected behavior after changes.
- [ ] Cancel reservation — verify expected behavior after changes.
- [ ] Staff permissions — verify expected behavior after changes.
- [ ] Capacity boundary — verify expected behavior after changes.
- [ ] Verify persistence after refresh and navigation.
- [ ] Check supported desktop and mobile layouts.

## Exit criteria for future execution
All critical workflows pass, high-severity defects are resolved or explicitly accepted, and execution evidence is recorded.
