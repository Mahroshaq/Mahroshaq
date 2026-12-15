# Hotel and event booking

Independent fictional QA exercise. No tests executed; defect below is hypothetical.

## Test cases

| ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC-01 | Search available rooms | Only available rooms appear | Not run |
| TC-02 | Book available room | Reservation is recorded | Not run |
| TC-03 | Book overlapping dates | Conflict is prevented | Not run |
| TC-04 | Change event guest count | Package total recalculates | Not run |
| TC-05 | Cancel reservation | Availability follows cancellation policy | Not run |
| TC-06 | Assign staff permissions | Only authorized actions are available | Not run |

## Illustrative defect report

- **Title:** Booking accepts overlapping reservation
- **Environment:** Hypothetical staging build
- **Steps:** Reserve a room, then attempt another booking for overlapping dates
- **Expected:** Second reservation is rejected
- **Hypothetical actual:** Both reservations are accepted
- **Status:** Example only; not verified

## Regression checklist
- [ ] Recheck affected workflow after fix
- [ ] Validate related totals, records and permissions
- [ ] Check negative scenarios and boundary values
- [ ] Verify persistence after refresh and navigation
- [ ] Check supported desktop and mobile layouts
