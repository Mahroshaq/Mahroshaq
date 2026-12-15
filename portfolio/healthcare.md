# Patient tracking application

> Independent test-design case study for a fictional application. Requirements and data are assumed; no live execution or observed defects are claimed.

## Scope
Synthetic records, scheduling and permissions. Functional, negative, boundary and regression coverage.

## Preconditions and test data
Synthetic patient P001; authorized scheduler and read-only role; appointment 10:00. Reset to baseline before each case unless specified. Use a fictional staging environment.

## Test case specification

| ID | Scenario | Type | Priority | Test steps | Expected result |
|---|---|---|---|---|---|
| TC-01 | Create record | Positive | Medium | Enter synthetic P002 and required fields; save | Record created |
| TC-02 | Search record | Positive | High | Search P001 | Correct synthetic record shown |
| TC-03 | Update appointment | Positive | High | Change 10:00 to 11:00; save | Schedule shows 11:00 |
| TC-04 | Unauthorized edit | Negative | High | As read-only role attempt update | Denied; record unchanged |
| TC-05 | Missing field | Negative | High | Clear required name; save | Validation shown |
| TC-06 | Audit history | Positive | High | Update appointment; open audit history | Change and actor recorded |
| TC-07 | Name length boundary | Boundary | High | Enter configured maximum length then one extra character | Maximum accepted; excess rejected |

## Illustrative defect report — BUG-001

- **Title:** Appointment update not reflected in schedule
- **Module:** Synthetic records, scheduling and permissions
- **Environment:** Fictional staging build; browser/version to be recorded during real execution
- **Preconditions:** Synthetic patient P001; authorized scheduler and read-only role; appointment 10:00
- **Reproduction steps:** Change P001 appointment to 11:00; reopen schedule
- **Expected result:** 11:00 shown
- **Hypothetical actual result:** 10:00 shown
- **Suggested severity:** High
- **Suggested priority:** High (subject to triage)
- **Business impact:** Incorrect workflow state can affect downstream operations and user confidence.
- **Evidence:** Not applicable to a hypothetical report; attach screenshots/logs for a real defect.

## Regression checklist
- [ ] Create record — verify expected behavior after changes.
- [ ] Search record — verify expected behavior after changes.
- [ ] Update appointment — verify expected behavior after changes.
- [ ] Unauthorized edit — verify expected behavior after changes.
- [ ] Missing field — verify expected behavior after changes.
- [ ] Audit history — verify expected behavior after changes.
- [ ] Name length boundary — verify expected behavior after changes.
- [ ] Verify persistence after refresh and navigation.
- [ ] Check supported desktop and mobile layouts.

## Exit criteria for future execution
All critical workflows pass, high-severity defects are resolved or explicitly accepted, and execution evidence is recorded.
