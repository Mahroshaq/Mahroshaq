# E-commerce storefront

Independent fictional QA exercise. No tests executed; defect below is hypothetical.

## Test cases

| ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC-01 | Search for a known product | Matching products appear | Not run |
| TC-02 | Search with no matches | Empty state is displayed | Not run |
| TC-03 | Filter by category | Only matching products appear | Not run |
| TC-04 | Add available product to cart | Correct SKU and quantity appear | Not run |
| TC-05 | Change quantity | Subtotal recalculates | Not run |
| TC-06 | Apply expired coupon | Clear rejection; total unchanged | Not run |
| TC-07 | Submit checkout with missing address | Validation prevents submission | Not run |

## Illustrative defect report

- **Title:** Cart total remains unchanged after quantity update
- **Environment:** Hypothetical staging build
- **Steps:** Add an item, change quantity from one to two, observe subtotal
- **Expected:** Subtotal reflects quantity and unit price
- **Hypothetical actual:** Subtotal still reflects one item
- **Status:** Example only; not verified

## Regression checklist
- [ ] Recheck affected workflow after fix
- [ ] Validate related totals, records and permissions
- [ ] Check negative scenarios and boundary values
- [ ] Verify persistence after refresh and navigation
- [ ] Check supported desktop and mobile layouts
