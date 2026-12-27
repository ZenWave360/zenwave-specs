# FV/7: the walk on Arcadia's experimental flow

Task [FV/7](backlog.md): run the walk ([FV-R4](../dsl-kotlin/state-machines.md#fv-r4), with timers per [FV-R5](../dsl-kotlin/state-machines.md#fv-r5)) on `place-order-flow.experimental.zfl` against the modulith ZDLs, and record what it finds without fixing the ZDLs.

**Run:** dsl-kotlin `feature/fx7-acceptance` 7921fdd, merged into develop as 2d90aaf on 2026-11-28, with `rowChaining=steps` and FX-S5 `rowThenName`. The input was the flow rewritten on 2026-11-28 and today's modulith ZDLs. The run is in `ArcadiaAcceptanceTest`. The full triage, explorer included, is in `zenwave-platform-vscode/tmp/grok-work-rescue/fx7-build-reports/fx7-triage.md`.

**Result:** 110 variants and 746 findings. The same finding repeats across variants, so the counts below are variants.

## The D4 defect of FV/3

The walk of FV/3 found an `orderCancelled` with Payment CAPTURED and Fulfillment SCHEDULED, when `expireReservation` fired early. On today's flow:
- **Fulfillment SCHEDULED** at `orderCancelled` no longer appears: `cancelFulfillment` handles it.
- **Payment CAPTURED** at `orderCancelled` remains in 1 variant. It is reachable only when the expiry answers `NoPaymentResult` after payment has started. It is therefore a real defect only if `getPaymentStatus` can answer wrongly. The walk has no payment data, so it takes both answers.

## Findings

| Variants | Finding | Class |
| --- | --- | --- |
| 98 | `confirmOrder` runs on Order CANCELLED | Real race, of type D2/D11: the timer fires before `authorizePayment`. The flow answers it with the `order-cancelled` outcome, written only in prose ([FX-G2](../dsl-kotlin/flow-explorer.md#fx-g2)). |
| 98 | `confirmStockReservation` runs on a RELEASED StockReservation | Real race, of type D11, in the same variants |
| 6 | `completed` ends with Order CANCELLED | Real race, of type D1/D11: the expiry cancels a completed variant. The real flow asks `getPaymentStatus` first. |
| 1 | `orderCancelled` ends with Payment CAPTURED | Real race, of type D1; see above |
| 1 | `stockGone` ends with Order CREATED | Semantics: `startOrderCheckout` keeps the row `to: CREATED` for `StockUnavailable` ([FX-S5](../dsl-kotlin/flow-explorer.md#fx-s5)) |
| 2 | Bound of 64 interleavings reached | Semantics: the walk's bound, FV-D11 |
| 24, 26, 108 | `cancelFulfillment` on Fulfillment CANCELLED, FAILED or none | By design: the javadoc says "no-op", and there is no syntax for it ([FX-G2](../dsl-kotlin/flow-explorer.md#fx-g2)) |
| 96 | `cancelOrder` on Order CANCELLED | By design, same |
| 96, 94 | `expireReservation` on StockReservation CONFIRMED or RELEASED | By design, same (a late fire) |
| 96 | `releaseStock` on StockReservation RELEASED | By design, same |

**Reading:** most of the volume is no-ops that the flow states only in javadoc. They will go once there is syntax for what a command does outside its `from` ([FX-G2](../dsl-kotlin/flow-explorer.md#fx-g2), [FX/5](backlog.md)). The real defects are the cancellation and capture races against the reservation expiry. The explorer finds the same ones, in the [FX-AC3](../dsl-kotlin/flow-explorer.md#fx-ac3) triage.

The ZDLs were not changed.
