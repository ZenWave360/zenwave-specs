# Arcadia Editions

Architects · 2026-12-24

| Source | Tag | Commit |
| --- | --- | --- |
| `arcadia-editions-architecture` | `website-docs/2026-12` | `28b8c6d` |
| `arcadia-editions-modulith-api` | `website-docs/2026-12` | `e9ed953` |
| `arcadia-editions-architecture`, use cases | | `a38d14e` |

## Contents

- [Use cases](#use-cases)
- [Place order flow](#place-order-flow)
- [Blueprints](#blueprints)
  - [Orders Checkout](#orders-checkout)
  - [Product Catalog](#product-catalog)
- [Glossary](#glossary)

## Use cases

### Place an order

- **Actor:** Customer
- **Goal:** get a piece of a limited edition before it sells out, and pay only if the order goes ahead
- **Ends:**
  - the order is confirmed, paid and scheduled for shipping, and the customer is told
  - the edition is sold out: no order is created and nothing is charged
  - the order is cancelled, because the payment, the shipping or the time to pay failed: nothing is charged
  - the order ends in one of these ways, but the message to the customer cannot be delivered
- **Model:** [Place order flow](#place-order-flow). Contexts: [Orders Checkout](#orders-checkout), Catalog Inventory, Payments Processing, Fulfillment Shipping, Notifications Consumer

### Put a product on sale

- **Actor:** Catalog manager
- **Goal:** let customers buy a limited edition from its launch date
- **Ends:**
  - the product is published, and is on sale from its launch date
  - it is refused, because the product is already published or is retired
- **Model:** [`publishProduct`](#publishproduct), in [Product Catalog](#product-catalog)

## Place order flow

Covers the full lifecycle of a customer order during a limited edition drop, from the moment the customer submits their intent through payment capture and shipping confirmation — or cancellation if any step fails.

Stock reservation happens before payment. In a scarcity-driven drop, inventory is the binding constraint. We hold the item first and charge second.

Payment runs in two phases. Authorization at checkout places a hold on the customer's funds without moving money. Capture happens later, as soon as fulfillment is scheduled (FulfillmentScheduled); the warehouse may mark the order ready to ship only after capture. If fulfillment fails after authorization but before capture, the hold is voided — no charge ever appears on the customer's statement.

Transient payment errors are retried a bounded number of times. A hard decline from the processor is not retried — it goes straight to cancellation.

Reservation expiry is owned by the Scheduler. If payment has not started ten minutes after the order was created, the stock is returned to the pool. Once payment has started, payment owns the end: at most 3 attempts of at most 30 seconds each, with 5 and 15 seconds of backoff between them.

Redelivery: every policy is a no-op, with no event, when the aggregate is already in a target state of that command.

Source: `place-order-flow.zfl`.

### Happy path

```mermaid
sequenceDiagram
    actor Customer
    participant Orders as OrdersCheckout
    participant Inventory as CatalogInventory
    participant Payments as PaymentsProcessing
    participant Fulfillment as FulfillmentShipping
    participant Notifications as NotificationsConsumer
    Customer->>Orders: startOrderCheckout
    Orders->>Inventory: reserveStock
    Inventory-->>Orders: StockReservedResult
    Orders-->>Payments: OrderCreated
    Payments->>Payments: authorizePayment
    Payments-->>Orders: PaymentAuthorized
    Orders->>Orders: confirmOrder
    Orders->>Inventory: confirmStockReservation
    Inventory-->>Orders: StockReservationConfirmedResult
    Orders-->>Fulfillment: OrderConfirmed
    Fulfillment->>Fulfillment: scheduleFulfillment
    Fulfillment-->>Payments: FulfillmentScheduled
    Payments->>Payments: capturePayment
    Payments-->>Fulfillment: PaymentCaptured
    Fulfillment->>Fulfillment: recordPaymentCaptured
    Payments-->>Notifications: PaymentCaptured
    Notifications->>Notifications: sendOrderConfirmation
    Note over Notifications: OrderConfirmationSent, completed
```

### Alternative paths

| Starts at | Path | End |
| --- | --- | --- |
| `startOrderCheckout` | `StockUnavailable` → `sendStockUnavailableNotification` | `stockGone` |
| `authorizePayment` | `PaymentDeclined` → `releaseStock` → `StockReleased` → `cancelOrder` | `orderCancelled` |
| `authorizePayment` | `PaymentFailed` → `retryPayment` → `PaymentRetried` → `reauthorizePayment` | back to `PaymentAuthorized`, `PaymentDeclined` or `PaymentFailed` |
| `retryPayment` | `PaymentRetryExhausted` → `releaseStock` → `StockReleased` → `cancelOrder` | `orderCancelled` |
| `confirmOrder` | `OrderConfirmationRejected` → `voidPayment` → `releaseStock` → `StockReleased` → `cancelOrder` | `orderCancelled` |
| `scheduleFulfillment` | `FulfillmentFailed` → `voidPayment` → `releaseStock` → `StockReleased` → `cancelOrder` | `orderCancelled` |
| `capturePayment` | `PaymentCaptureFailed` → `voidPayment` → `releaseStock` → `StockReleased` → `cancelOrder` | `orderCancelled` |
| timer, 10 minutes after `OrderCreated` | `expireReservation` → `StockReleased` → `cancelOrder` | `orderCancelled` |
| any notification | `NotificationDeliveryFailed` | `notificationFailed` |

### Ends

| End | Event | State |
| --- | --- | --- |
| `completed` | `OrderConfirmationSent` | Order: CONFIRMED, Payment: CAPTURED |
| `stockGone` | `StockUnavailableNotificationSent` | no Order, no Payment |
| `orderCancelled` | `OrderCancelledNotificationSent` | Order: CANCELLED, StockReservation: RELEASED, Payment: none, DECLINED, FAILED, RETRY_EXHAUSTED, VOIDED or VOID_FAILED |
| `notificationFailed` | `NotificationDeliveryFailed` | |

notificationFailed hides the business outcome: NotificationDeliveryFailed.type says which one (ORDER_CONFIRMATION, STOCK_UNAVAILABLE, ORDER_CANCELLED).

### Systems

| System | Commands in this flow | Blueprint |
| --- | --- | --- |
| `OrdersCheckout` | `startOrderCheckout`, `confirmOrder`, `cancelOrder` | [Orders Checkout](#orders-checkout) |
| `CatalogInventory` | `reserveStock`, `confirmStockReservation`, `releaseStock`, `expireReservation` | not in this example |
| `PaymentsProcessing` | `authorizePayment`, `reauthorizePayment`, `retryPayment`, `capturePayment`, `voidPayment`, `getPaymentStatus` | not in this example |
| `FulfillmentShipping` | `scheduleFulfillment`, `recordPaymentCaptured`, `cancelFulfillment` | not in this example |
| `NotificationsConsumer` | `sendOrderConfirmation`, `sendStockUnavailableNotification`, `sendOrderCancelledNotification` | not in this example |

### Rules

- `stockBeforePayment`: Stock is reserved before any payment is attempted: inventory is the binding constraint of a drop
- `authorizeThenCapture`: Funds are held at checkout and captured only once fulfillment is scheduled
- `voidNotRefund`: If the order fails after authorization and before capture, the hold is voided: no charge ever appears on the statement
- `reservationExpiry`: Stock reserved for an order with no payment started after 10 minutes goes back to the pool and the order is cancelled
- `paymentOwnsEnd`: Once payment has started, payment decides the end: at most 3 attempts of 30 seconds, 5 and 15 seconds apart
- `singleOutcome`: Every order ends in exactly one outcome: completed, stockGone, orderCancelled or notificationFailed
- `customerToldOnce`: The customer is told the outcome of the order exactly once, and the confirmation only after capture
- `cancelOnce`: An order is cancelled at most once, however many paths lead to the release of its stock
- `idempotentSteps`: Every step is a no-op, with no event, when its aggregate is already in a target state of that command

Always true:

- `neverChargedAndCancelled`: An order is never both CANCELLED and with a CAPTURED Payment
- `confirmedHoldsStock`: A CONFIRMED Order has every StockReservation line CONFIRMED
- `cancelledReleasesStock`: A CANCELLED Order has every StockReservation line RELEASED and no READY_TO_SHIP Fulfillment
- `noShipWithoutCapture`: A Fulfillment is READY_TO_SHIP only if the Payment is CAPTURED
- `noCaptureWithoutFulfillment`: A Payment is CAPTURED only if the Order is CONFIRMED and has a Fulfillment
- `noOrderWithoutStock`: When stock is unavailable there is neither an Order nor a Payment
- `amountsMatch`: Payment.amount and currency equal Order.totalAmount and currency
- `contentsMatch`: Fulfillment.items and shippingAddress equal those of the Order

## Blueprints

### Orders Checkout

Used by [Place an order](#place-an-order). Source: `orders-checkout-domain-model.zdl`.

Left out: `getOrder`.

#### APIs

| Operation | Command |
| --- | --- |
| `POST /orders/start-checkout` | [`startOrderCheckout`](#startordercheckout) |

#### Aggregate `Order`

```mermaid
stateDiagram-v2
    [*] --> CREATED : startOrderCheckout
    CREATED --> CONFIRMED : confirmOrder
    CREATED --> CANCELLED : cancelOrder
    CONFIRMED --> CANCELLED : cancelOrder
    CANCELLED --> [*]
```

<details>
<summary>Fields of Order (13)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` | yes |  |
| `status` | `OrderStatus` | yes |  |
| `customerId` | `String` | yes | Customer snapshot taken at checkout (there is no customers bounded context yet). |
| `customerEmail` | `String` | yes |  |
| `paymentMethodId` | `String` | yes |  |
| `items` | `OrderItem[]` | yes |  |
| `shippingAddress` | `ShippingAddress` | yes |  |
| `totalAmount` | `BigDecimal` | yes |  |
| `currency` | `String` | yes |  |
| `createdAt` | `Instant` |  |  |
| `confirmedAt` | `Instant` |  |  |
| `cancelledAt` | `Instant` |  |  |
| `cancellationReason` | `String` |  |  |

</details>

#### Commands

##### `startOrderCheckout`

Persists the Order only on OrderCreated; StockUnavailable answers 409 and persists nothing (P-03 A).

- Triggered by: `POST /orders/start-checkout`
- Calls: `InventoryService.reserveStock`, in Catalog Inventory
- Emits: [`OrderCreated`](#ordercreated) or [`StockUnavailable`](#stockunavailable)
- Output: [`Order`](#aggregate-order)

<details>
<summary>Input StartOrderCheckoutInput (6)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | `String` | yes |  |
| `customerEmail` | `String` | yes |  |
| `paymentMethodId` | `String` | yes |  |
| `currency` | `String` | yes |  |
| `items` | `OrderItemInput[]` | yes |  |
| `shippingAddress` | `ShippingAddressInput` | yes |  |

`OrderItemInput`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | `String` | yes |  |
| `quantity` | `Integer` | yes |  |
| `unitPrice` | `BigDecimal` | yes |  |

`ShippingAddressInput`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `String` | yes |  |
| `line1` | `String` | yes |  |
| `line2` | `String` |  |  |
| `city` | `String` | yes |  |
| `region` | `String` |  |  |
| `postalCode` | `String` | yes |  |
| `country` | `String` | yes |  |

</details>

##### `confirmOrder`

No-op on CONFIRMED (redelivery). On CANCELLED, or when the stock is no longer held (NOT_HELD), the Order is not confirmed and OrderConfirmationRejected asks payments to void.

- Triggered by: event `PaymentAuthorized`, in Payments Processing
- Calls: `InventoryService.confirmStockReservation`, in Catalog Inventory
- Emits: [`OrderConfirmed`](#orderconfirmed) or [`OrderConfirmationRejected`](#orderconfirmationrejected)
- Output: [`Order`](#aggregate-order)

<details>
<summary>Input ConfirmOrderInput (1)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` | yes |  |

</details>

##### `cancelOrder`

No-op, no event, on CANCELLED (redelivered StockReleased).

- Triggered by: event `StockReleased`, in Catalog Inventory
- Emits: [`OrderCancelled`](#ordercancelled)
- Output: [`Order`](#aggregate-order)

<details>
<summary>Input CancelOrderInput (2)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` | yes |  |
| `reason` | `String` | yes | From StockReleased.reason (StockReleaseReason name). |

</details>

#### Events

##### `OrderCreated`

- Emitted by: [`startOrderCheckout`](#startordercheckout)
- Channel: `order-created-event-v1`
- Topic: `orders-checkout.order-created.event.avro.v1`

```mermaid
classDiagram
    class OrderCreated {
        <<event>>
        String orderId
        Integer version
        String customerId
        String customerEmail
        String paymentMethodId
        BigDecimal amount
        String currency
    }
```

<details>
<summary>Fields of OrderCreated (7)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` |  |  |
| `version` | `Integer` |  |  |
| `customerId` | `String` |  |  |
| `customerEmail` | `String` |  |  |
| `paymentMethodId` | `String` |  |  |
| `amount` | `BigDecimal` |  | Order total (Order.totalAmount), named to match AuthorizePaymentInput. |
| `currency` | `String` |  |  |

</details>

##### `StockUnavailable`

- Emitted by: [`startOrderCheckout`](#startordercheckout)
- Channel: `stock-unavailable-event-v1`
- Topic: `orders-checkout.stock-unavailable.event.avro.v1`

```mermaid
classDiagram
    class StockUnavailable {
        <<event>>
        String orderId
        String customerId
        String customerEmail
        StockUnavailableItem[] unavailableItems
    }
    class StockUnavailableItem {
        String sku
        Integer requestedQuantity
        Integer availableQuantity
    }
    StockUnavailable --> "*" StockUnavailableItem : unavailableItems
```

<details>
<summary>Fields of StockUnavailable (4)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` |  |  |
| `customerId` | `String` |  |  |
| `customerEmail` | `String` |  |  |
| `unavailableItems` | `StockUnavailableItem[]` |  |  |

`StockUnavailableItem`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | `String` |  |  |
| `requestedQuantity` | `Integer` |  |  |
| `availableQuantity` | `Integer` |  |  |

</details>

##### `OrderConfirmed`

- Emitted by: [`confirmOrder`](#confirmorder)
- Channel: `order-confirmed-event-v1`
- Topic: `orders-checkout.order-confirmed.event.avro.v1`

```mermaid
classDiagram
    class OrderConfirmed {
        <<event>>
        String orderId
        Integer version
        String customerId
        Instant confirmedAt
        OrderConfirmedItem[] items
        OrderConfirmedShippingAddress shippingAddress
    }
    class OrderConfirmedItem {
        String sku
        Integer quantity
    }
    class OrderConfirmedShippingAddress {
        String name
        String line1
        String line2
        String city
        String region
        String postalCode
        String country
    }
    OrderConfirmed --> "*" OrderConfirmedItem : items
    OrderConfirmed --> OrderConfirmedShippingAddress : shippingAddress
```

<details>
<summary>Fields of OrderConfirmed (6)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` |  |  |
| `version` | `Integer` |  |  |
| `customerId` | `String` |  |  |
| `confirmedAt` | `Instant` |  |  |
| `items` | `OrderConfirmedItem[]` |  |  |
| `shippingAddress` | `OrderConfirmedShippingAddress` |  |  |

`OrderConfirmedItem`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | `String` |  |  |
| `quantity` | `Integer` |  |  |

`OrderConfirmedShippingAddress`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `String` |  |  |
| `line1` | `String` |  |  |
| `line2` | `String` |  |  |
| `city` | `String` |  |  |
| `region` | `String` |  |  |
| `postalCode` | `String` |  |  |
| `country` | `String` |  |  |

</details>

##### `OrderCancelled`

- Emitted by: [`cancelOrder`](#cancelorder)
- Channel: `order-cancelled-event-v1`
- Topic: `orders-checkout.order-cancelled.event.avro.v1`

```mermaid
classDiagram
    class OrderCancelled {
        <<event>>
        String orderId
        Integer version
        String customerId
        String customerEmail
        String reason
        Instant cancelledAt
    }
```

<details>
<summary>Fields of OrderCancelled (6)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` |  |  |
| `version` | `Integer` |  |  |
| `customerId` | `String` |  |  |
| `customerEmail` | `String` |  |  |
| `reason` | `String` |  | Order.cancellationReason |
| `cancelledAt` | `Instant` |  |  |

</details>

##### `OrderConfirmationRejected`

The authorization arrived for an order that is cancelled or whose stock is no longer held; payments voids it.

- Emitted by: [`confirmOrder`](#confirmorder)
- Channel: `order-confirmation-rejected-event-v1`
- Topic: `orders-checkout.order-confirmation-rejected.event.avro.v1`

```mermaid
classDiagram
    class OrderConfirmationRejected {
        <<event>>
        String orderId
        String customerId
        String reason
        Instant rejectedAt
    }
```

<details>
<summary>Fields of OrderConfirmationRejected (4)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | `String` |  |  |
| `customerId` | `String` |  |  |
| `reason` | `String` |  | ORDER_CANCELLED or STOCK_NOT_HELD |
| `rejectedAt` | `Instant` |  |  |

</details>

#### Rules

- `orderTotal`: totalAmount equals the sum of quantity * unitPrice over all items, in the order's currency
- `checkoutSnapshotFixed`: customerId, customerEmail, paymentMethodId, items, shippingAddress, totalAmount and currency are fixed at checkout and never change
- `orderOnlyWithReservedStock`: An Order exists only if its stock was reserved: StockUnavailable persists nothing
- `cancelledIsFinal`: CANCELLED is terminal: no command takes an Order out of it
- `cancelledNeverConfirmed`: A CANCELLED Order is never confirmed: a late authorization is answered with OrderConfirmationRejected
- `confirmationData`: confirmedAt is set exactly when the Order reaches CONFIRMED and is never cleared
- `cancellationData`: cancelledAt and cancellationReason are set if and only if the Order is CANCELLED
- `singleCancellation`: An Order is cancelled at most once: a redelivered cancellation is a no-op with no event
- `reserveBeforePersist`: startOrderCheckout reserves stock (InventoryService.reserveStock) before persisting the Order; all lines are reserved or none
- `confirmOnlyWithHeldStock`: An Order is confirmed only if InventoryService.confirmStockReservation answers CONFIRMED: every line is still RESERVED
- `rejectedConfirmationVoids`: A confirmation refused because the Order is CANCELLED or its stock is NOT_HELD emits OrderConfirmationRejected, so payments voids the authorization
- `cancellationOwner`: OrdersCheckout is the only owner of OrderCancelled: it cancels only in reaction to StockReleased
- `cancellationReasonFromRelease`: cancellationReason is the StockReleaseReason carried by StockReleased
- `orderCreatedCarriesAmount`: OrderCreated.amount and currency are Order.totalAmount and currency: they are the amount payments authorizes

### Product Catalog

Used by [Put a product on sale](#put-a-product-on-sale). Source: `catalog-products-domain-model.zdl`.

Left out: `createProduct`, `updateProduct`, `retireProduct`, `ProductRetired`.

#### APIs

| Operation | Command |
| --- | --- |
| `POST /products/{id}/publish` | [`publishProduct`](#publishproduct) |

#### Aggregate `Product`

```mermaid
stateDiagram-v2
    DRAFT --> PUBLISHED : publishProduct
```

<details>
<summary>Fields of Product (9)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | `String` | yes |  |
| `name` | `String` | yes |  |
| `description` | `String` |  |  |
| `price` | `BigDecimal` | yes |  |
| `currency` | `String` | yes |  |
| `editionSize` | `Integer` | yes |  |
| `trackingMode` | `InventoryTrackingMode` | yes |  |
| `launchAt` | `Instant` |  |  |
| `status` | `ProductStatus` | yes |  |

</details>

#### Commands

##### `publishProduct`

- Triggered by: `POST /products/{id}/publish`
- Emits: [`ProductPublished`](#productpublished)
- Input: `id`
- Output: [`Product`](#aggregate-product)

#### Events

##### `ProductPublished`

- Emitted by: [`publishProduct`](#publishproduct)
- Channel: `product-published-event-v1`
- Topic: `catalog-products.product-published.event.avro.v1`

```mermaid
classDiagram
    class ProductPublished {
        <<event>>
        String productId
        String sku
        String name
        BigDecimal price
        String currency
        Integer editionSize
        InventoryTrackingMode trackingMode
        Instant launchAt
        Instant publishedAt
    }
    class InventoryTrackingMode {
        <<enumeration>>
        QUANTITY
        SERIALIZED
    }
    ProductPublished --> InventoryTrackingMode : trackingMode
```

<details>
<summary>Fields of ProductPublished (9)</summary>

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | `String` |  |  |
| `sku` | `String` |  |  |
| `name` | `String` |  |  |
| `price` | `BigDecimal` |  |  |
| `currency` | `String` |  |  |
| `editionSize` | `Integer` |  |  |
| `trackingMode` | `InventoryTrackingMode` |  |  |
| `launchAt` | `Instant` |  |  |
| `publishedAt` | `Instant` |  |  |

`InventoryTrackingMode`

| Value |
| --- |
| `QUANTITY` |
| `SERIALIZED` |

</details>

#### Rules

- `positiveEditionSize`: editionSize is at least 1
- `nonNegativePrice`: price is not negative
- `identityFixed`: sku, editionSize and trackingMode never change after creation
- `retiredIsFinal`: RETIRED is terminal: a retired Product is never edited or published again
- `editUnpublishes`: Editing a PUBLISHED Product takes it back to DRAFT: it must be published again
- `onlyPublishedIsSold`: Only a PUBLISHED Product can be ordered; DRAFT and RETIRED products are not on sale
- `noSaleBeforeLaunch`: A Product with launchAt is not on sale before launchAt

## Glossary

| Term | Context | Description |
| --- | --- | --- |
| `Fulfillment` | Fulfillment Shipping | |
| `Notification` | Notifications Consumer | |
| `Order` | Orders Checkout | |
| `Payment` | Payments Processing | |
| `Product` | Product Catalog | |
| `StockReservation` | Catalog Inventory | |
