# POS and restaurant order management

Independent fictional QA exercise. No tests executed; defect below is hypothetical.

## Test cases

| ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC-01 | Create dine-in order | Unique order is created | Not run |
| TC-02 | Add menu item | Correct price appears | Not run |
| TC-03 | Send order to kitchen | Kitchen receives order once | Not run |
| TC-04 | Modify sent order | Only intended changes reach kitchen | Not run |
| TC-05 | Cancel item | Order total and kitchen status update | Not run |
| TC-06 | Attempt unauthorized discount | Permission check prevents change | Not run |

## Illustrative defect report

- **Title:** Duplicate kitchen ticket after order update
- **Environment:** Hypothetical staging build
- **Steps:** Send order to kitchen, add one item, resend update
- **Expected:** Existing ticket is updated or delta ticket is clearly linked
- **Hypothetical actual:** Duplicate full ticket appears
- **Status:** Example only; not verified

## Regression checklist
- [ ] Recheck affected workflow after fix
- [ ] Validate related totals, records and permissions
- [ ] Check negative scenarios and boundary values
- [ ] Verify persistence after refresh and navigation
- [ ] Check supported desktop and mobile layouts
