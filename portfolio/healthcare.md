# Patient tracking application

Independent fictional QA exercise. No tests executed; defect below is hypothetical.

## Test cases

| ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC-01 | Create synthetic patient record | Required fields validated | Not run |
| TC-02 | Search synthetic record | Correct record appears | Not run |
| TC-03 | Update appointment | New time is saved | Not run |
| TC-04 | Open record as unauthorized role | Access denied | Not run |
| TC-05 | Submit missing required field | Validation prevents save | Not run |
| TC-06 | Review audit history | Authorized changes are recorded | Not run |

## Illustrative defect report

- **Title:** Appointment update not reflected in schedule
- **Environment:** Hypothetical staging build
- **Steps:** Change a synthetic appointment time and reopen schedule
- **Expected:** Schedule shows updated time
- **Hypothetical actual:** Old time remains visible
- **Status:** Example only; not verified

## Regression checklist
- [ ] Recheck affected workflow after fix
- [ ] Validate related totals, records and permissions
- [ ] Check negative scenarios and boundary values
- [ ] Verify persistence after refresh and navigation
- [ ] Check supported desktop and mobile layouts
