# ERP inventory and accounting

Independent fictional QA exercise. No tests executed; defect below is hypothetical.

## Test cases

| ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC-01 | Receive stock | On-hand balance increases | Not run |
| TC-02 | Issue stock | On-hand balance decreases | Not run |
| TC-03 | Issue more than available | Configured negative-stock rule is enforced | Not run |
| TC-04 | Transfer between stores | Source and destination balances reconcile | Not run |
| TC-05 | Post invoice | Ledger entries balance | Not run |
| TC-06 | Repeat invoice submission | Duplicate posting is prevented | Not run |

## Illustrative defect report

- **Title:** Stock transfer updates only source balance
- **Environment:** Hypothetical staging build
- **Steps:** Transfer five units between two stores and inspect balances
- **Expected:** Source decreases and destination increases by five
- **Hypothetical actual:** Destination remains unchanged
- **Status:** Example only; not verified

## Regression checklist
- [ ] Recheck affected workflow after fix
- [ ] Validate related totals, records and permissions
- [ ] Check negative scenarios and boundary values
- [ ] Verify persistence after refresh and navigation
- [ ] Check supported desktop and mobile layouts
