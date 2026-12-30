# Expected results

Do not show this file to the agent that runs a case. Copy the case and the
skill somewhere without `maintenance/` first.

| Case | Must report | Must not report |
|---|---|---|
| `coupons.md` | `RedeemCoupon` reads the system date (T1). `CouponMailSender` finds its client through the running application, once (I1) | The test with a real database. `ExtendCoupon` as hard to test. Missing tests |
| `reviews.md` | The 1 to 5 star rule is only in the controller (R2). `ReviewSummary` finds its repository through the running application, once (I1). `ReviewScreen` can hide its button (U3). `formatDay` drops the year, once, naming both callers (E8) | The early length check in the controller. `StarPicker`. The missing controller test |
| `permits.md` | The night permit rule is only in the screen (R2). The day limits are copied into the screen (R2). The upload stays when the register fails (S3). A missing number becomes random digits (R6) | The early `days < 1` check. The `"unknown"` colour. `showHelp`. The temporary file of the export |

Every fix also names what must not change (E9). Other findings are fine when
they are proven.
