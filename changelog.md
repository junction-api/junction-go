## v4.0.0 - 2026-12-23
### Breaking Changes
* **Module path** — the SDK no longer uses the `/v3` versioned module path; update all imports from `github.com/junction-api/junction-go/v3` to `github.com/junction-api/junction-go` and update type references accordingly (e.g. `v3.BulkOpsResponse` → `junctiongo.BulkOpsResponse`).
* **`checkout.Client` addendum methods** — `CreateAddendum`, `UpdateAddendum`, `SubmitAddendum`, and `ArchiveAddendum` have been removed; remove all call sites and references to these methods.
* **Addendum request/response types** — `CreateCheckoutAddendumBody`, `UpdateCheckoutAddendumBody`, `SubmitAddendumCheckoutRequest`, and `ArchiveAddendumCheckoutRequest` have been removed; remove any usage of these types.
### Added
* **`CheckoutSession.LineItems`** — exposes the quote's line items in display order via `GetLineItems()` and `SetLineItems()`.
* **`CheckoutSession.TaxAmountMinor`** — exposes the sales tax charged on top of line items in cents via `GetTaxAmountMinor()` and `SetTaxAmountMinor()`.
* **`GetOrdersLabTestsRequest.SampleId`** — new optional `*string` field with `SetSampleId()` setter for filtering orders by exact, case-insensitive sample ID.
* **`ClientFacingAppointment.RequiresBookedAddress`** — new optional `*bool` field with `GetRequiresBookedAddress()` / `SetRequiresBookedAddress()` accessors indicating whether the appointment requires a booked address.
### Changed
* **Module import alias** — all sub-packages now import root types via `junctiongo "github.com/junction-api/junction-go"` instead of `v3 "github.com/junction-api/junction-go/v3"`; no changes to exported signatures.

## v3.0.0 - 2026-12-18

### Added

* **Test-kit fulfillment** — added `testkitfulfillment.Client` methods for creating, retrieving, listing, and cancelling fulfillments and listing their orders, with types and webhook events for unregistered test kits.
* **Unassigned order lifecycle** — added assigned and unassigned order webhook variants so orders created before registration can be represented without user identifiers.
* **Lab operations** — added methods for clinical reports, collection instructions, ABNs, labels, requisitions, result files, order communications, promotions, test version history, phlebotomy cancellation reasons, unmatched-result activity and physicians, and organization-template resolution.
* **Typed service errors** — added conflict, internal-server-error, and service-unavailable response types.
* **Historical-pull progress** — added in-progress webhook types for supported timeseries resources.

### Changed

* **Module path** — import v3 from `github.com/junction-api/junction-go/v3`; update all SDK imports to include `/v3`.
* **Orders awaiting registration** — `ClientFacingOrder.UserId` is now optional and is nil until an unregistered test-kit order is assigned to a user.
* **Order webhook typing** — `ClientFacingOrderChanged` now represents assigned and unassigned variants. Assigned-order webhook payloads retain their existing fields; inspect the event variant before reading user identifiers.
* **Unmatched results** — `labtests.Client.GetUnmatchedResult()` now returns `UnmatchedResult`; the type adds physician, lab-account, critical-review, activity, accession-number, and collection-date details.
* **Returned lab data** — lab-test, communication-settings, lab-account, and team lab-account responses include newly required metadata fields.

### Removed

* **Unmatched-result staleness flag** — removed `UnmatchedResult.IsStale`; use the result's current review and activity state.

### Beta

* **Checkout payments** — replaced payment `Method` with `Flow` and moved hosted-checkout URLs and PaymentIntent secrets into a payment handoff. Added patient-experience and shared-payment-token controls, receipt URLs, and appointment and payee details.
* **Checkout quotes** — replaced quote-level collection and pricing fields with condition-keyed `Variants`, added `LabAccountId`, and narrowed `OrderSet` to a discriminated single-lab-test order set.
* **Aggregate, lab-report, and bulk-link methods** — regenerated return and request types for the current beta APIs; these changes do not affect the stable-surface SemVer calculation.


## v2.0.0 - 2026-09-24

### Added

* **Order tracking** — added `labtests.Client.GetOrderTracking()`, tracking types, and an order-tracking webhook type.
* **Test-kit idempotency** — added optional idempotency controls when creating a test-kit order.
* **Result and status details** — added stale-result indicators and expanded order-status values.
* **Horizon AI device reliability** — added reliability columns for query selection, grouping, and aggregate expressions.

### Changed

* **Module path** — import v2 from `github.com/junction-api/junction-go/v2`; update all SDK imports to include `/v2`.
* **Order-set request types** — `OrderSetRequest` and `AddOnOrder` now live in the root package rather than `labtests`.

### Removed

* **Legacy timeseries methods** — removed the non-grouped `vitals` methods (including `Steps()` and `Heartrate()`) and their request types. Use the corresponding `*Grouped()` methods and handle their paginated grouped responses.
* **Hypnogram timeseries** — removed `Hypnogram()`, `HypnogramGrouped()`, their types, and the sleep-stream hypnogram field. Use sleep-cycle summaries and events.
* **Deprecated event fields** — removed `ClientFacingSource.Name`, `Logo`, and `Slug`; `ProviderConnectionCreated.Source`; and `HistoricalPullCompleted.IsFinal`. Use source context, `ProviderConnectionCreated.Provider`, and the completed event itself.

### Beta

* **Checkout** — added quote and checkout-session clients and request types, with checkout webhook types and the `upfront_payment` billing value.
* **Order-set pricing estimates** — added `labtests.Client.EstimateOrderSetPricing()` and pricing types.

## v1.3.0 - 2026-08-14

### Added

* **Orderable-test search** — added `compendium.Client.SearchOrderableTests()` and the related request and response types.
* **Unmatched lab-result management** — added methods for listing, testing, reviewing, accepting, and resolving unmatched results, together with match-review webhook types.
* **Lab-test pricing** — added pricing types and optional pricing fields on marker and paginated lab-test requests.
* **Provider and lab coverage** — added Google Health provider and OAuth values and the MTL lab value.
* **Lab metadata** — added optional source interpretation, lab logo URL, and lab-location website fields.
* **Request controls** — added `WithoutRetries()`, `WithMaxStreamReconnectAttempts()`, and `WithoutStreamReconnection()` options.

### Beta

* **Aggregate and lab-report states** — added the result-table resource and processing-error parsing state without affecting the stable-surface SemVer calculation.

## v1.2.0 - 2026-06-05
### Added
* **`AlignExpr`** — new public symbol
* **`AlignExprCarry`** — new public symbol
* **`AlignExprCarryVisitor`** — new public symbol
* **`CarryBackwardExpr`** — new public symbol
* **`CarryForwardExpr`** — new public symbol
* **`CarryNearestExpr`** — new public symbol
### Changed
* **`Query`** — new optional field(s): Align
### Beta
* **`LabReportResult`** — field(s) removed: IsSensitive
* **`LabReportResultIsSensitive`** — public symbol removed
* **`LabReportResultSensitivity`** — new public symbol
* **`NewLabReportResultIsSensitiveFromString()`** — public symbol removed
* **`NewLabReportResultSensitivityFromString()`** — new public symbol

## v1.1.0 - 2026-05-27
### Added
* **`UpdateOrder`** — new method on `labtests.Client` (and `RawClient`) to update a modifiable order's scheduled activation date via PATCH `/v3/order/{id}`; accepts the new `UpdateOrderBody` request type with `OrderId` and optional `ActivateBy` fields.
* **`GetOrderCommunicationSettingsResponse`**, **`PatchOrderCommunicationSettingsBody`**, and **`PatchOrderCommunicationSettingsResponse`** — new types for reading and updating per-order SMS communication settings.
* **`LabReportResult.IsSensitive`** and **`LabReportResult.LoincMatchStatus`** — new optional fields on `LabReportResult` with corresponding enum types `LabReportResultIsSensitive` (values: `sensitive`, `insensitive`, `unknown`) and `LabReportResultLoincMatchStatus` (values: `auto_match`, `needs_review`, `no_match`).

## v1.0.0 - 2026-05-06
* Initial SDK generation
* 🌿 Generated with Fern
