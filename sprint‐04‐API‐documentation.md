# Scooter Rental System API Documentation - sprint-4.0

> Notes:
>
> 1. This document records Sprint 4 **additions, fixes, and migrations** for backend APIs.
> 2. Together with `sprint‐01‐API-documentation.md`, `sprint-02-API-documentation.md`, `sprint‐03‐API-documentation.md`, and this document, you get full coverage of current `backend/` controller APIs.
> 3. If this document conflicts with the Sprint 3 doc, **this document wins**. Main differences: `/booking/renew` and `/booking/modify-period` are **enabled again**; return endpoints move bookings to `AWAITING_PAYMENT`, and `/payment` must be called to complete payment.
> 4. **AI customer service (FaultReport Agent)** is specified in **§10** of `wiki/requirement-docu/sprint4_requirements.md` and documented below in **§10** of this file (session + chat + confirm APIs).

## 1. General

### 1.1 Authentication

By default, include:

```http
Authorization: <JWT>
```

The following endpoints **do not** require JWT:

| Path | Method | Description |
| ------------------ | -------- | ------------ |
| `/` | `GET` | Health check |
| `/healthz` | `GET` | Health check |
| `/user/register` | `POST` | Register |
| `/user/login` | `POST` | Login |
| `/admin/login` | `POST` | Admin login |
| `/scooter/list` | `GET` | Map scooter list |
| `/store/list` | `GET` | Store list |
| `/store/{storeId}` | `GET` | Store detail |

All `/admin/**` routes require JWT **and** role `MANAGER`. Otherwise:

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```

### 1.2 Standard response shape

All endpoints return `Result<T>`:

| Field | Type | Required | Description |
| --------- | ------ | -------- | ------------------------------------ |
| `code` | number | Yes | `0` success, `1` failure |
| `message` | string | Yes | `Success` on success; error text on failure |
| `data` | any | No | Payload |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

### 1.3 Endpoint documentation format

Each endpoint is documented as:

1. Path, method, auth, description.
2. Parameter tables: `QueryString`, `PathVariable`, `application/json`.
3. Success response type and example.
4. Common failures and business rules.

### 1.4 Sprint 4 change list

| Type | API / item | Description |
| ---- | ------------------------------------------ | ------------------------------------------------ |
| New | `GET /wallet` | Wallet balance + bound card summary |
| New | `POST /wallet/cards` | Bind bank card; full PAN not stored server-side |
| New | `POST /wallet/recharge` | Top up wallet via bound card |
| Change | `POST /payment` | Supports `CARD` / `WALLET`; records discounts, original and paid amounts |
| Change | `POST /user/register` | Required `email`; optional `customerType` |
| New | `POST /admin/bookings/unregistered` | Staff books for unregistered customer |
| Change | `POST /booking/renew` | Re-enabled for in-store booking extension |
| Change | `POST /booking/modify-period` | Re-enabled to lengthen hire period |
| New | `POST /feedback/issues` | Submit fault/issue feedback |
| New | `GET /feedback/issues/my` | List own feedback |
| New | `GET /admin/feedback/issues` | Admin filter feedback |
| New | `GET /admin/feedback/issues/high-priority` | High-priority feedback |
| New | `PUT /admin/feedback/issues/{id}` | Admin triage / resolve |
| New | `GET /admin/revenue/daily` | Daily revenue, last 7 days |
| New | `bank_card_security_migration.sql` | Bank card security migration script |
| New | `POST /agent/sessions` | Start FaultReport Agent conversation session |
| New | `POST /agent/sessions/{sessionId}/messages` | User message → LLM assistant reply + optional draft |
| New | `POST /agent/sessions/{sessionId}/confirm-feedback` | User-confirmed fault → same rules as `POST /feedback/issues` |
| New | `POST /agent/sessions/{sessionId}/confirm-booking` | User-confirmed booking → same rules as `POST /booking` |
| New | `DELETE /agent/sessions/{sessionId}` | Abandon session (optional) |

## 2. Controller route index

Cross-check that all four sprint API docs together cover every route.

| Module | Method | Path | Status | Primary doc |
| -------------- | -------- | -------------------------------------- | ----------------------------- | ------------------- |
| Health | `GET` | `/` | Available | Sprint 4 |
| Health | `GET` | `/healthz` | Available | Sprint 4 |
| User | `POST` | `/user/register` | Available; Sprint 4 params | Sprint 1 / Sprint 4 |
| User | `POST` | `/user/login` | Available | Sprint 1 / Sprint 3 |
| User | `POST` | `/user/logout` | Available | Sprint 3 |
| User | `GET` | `/user/my-orders` | Available | Sprint 1 / Sprint 3 |
| Wallet | `GET` | `/wallet` | Available | Sprint 4 |
| Wallet | `POST` | `/wallet/cards` | Available | Sprint 4 |
| Wallet | `POST` | `/wallet/recharge` | Available | Sprint 4 |
| Scooter | `GET` | `/scooter/list` | Available | Sprint 2 / Sprint 3 |
| Scooter | `GET` | `/scooter/route` | Available | Sprint 3 |
| Store | `GET` | `/store/list` | Available | Sprint 3 |
| Store | `GET` | `/store/{storeId}` | Available | Sprint 3 |
| Booking | `GET` | `/booking` | Available | Sprint 1 / Sprint 3 |
| Booking | `POST` | `/booking` | Available | Sprint 3 |
| Booking | `POST` | `/booking/scan/start` | Available | Sprint 3 |
| Booking | `POST` | `/booking/{bookingId}/cancel` | Available | Sprint 3 |
| Booking | `GET` | `/booking/{bookingId}/pickup-scooters` | Available | Sprint 3 |
| Booking | `POST` | `/booking/{bookingId}/pickup` | Available | Sprint 3 |
| Booking | `POST` | `/booking/{bookingId}/lock` | Available | Sprint 3 |
| Booking | `POST` | `/booking/{bookingId}/unlock` | Available | Sprint 3 |
| Booking | `POST` | `/booking/{bookingId}/return` | Available; Sprint 4 payment flow | Sprint 3 / Sprint 4 |
| Booking | `POST` | `/booking/scan/{bookingId}/lock` | Available | Sprint 3 |
| Booking | `POST` | `/booking/scan/{bookingId}/unlock` | Available | Sprint 3 |
| Booking | `POST` | `/booking/scan/{bookingId}/return` | Available; Sprint 4 payment flow | Sprint 3 / Sprint 4 |
| Booking legacy | `POST` | `/booking/modify-period` | Available; restored Sprint 4 | Sprint 4 |
| Booking legacy | `POST` | `/booking/renew` | Available; restored Sprint 4 | Sprint 4 |
| Booking legacy | `POST` | `/booking/status` | Route kept; service disabled | Sprint 4 |
| Booking legacy | `POST` | `/booking/activate` | Route kept; service disabled | Sprint 4 |
| Booking legacy | `POST` | `/booking/cancel` | Route kept; service disabled | Sprint 4 |
| Booking legacy | `POST` | `/booking/finish` | Route kept; service disabled | Sprint 4 |
| Payment | `POST` | `/payment` | Available; Sprint 4 body | Sprint 1 / Sprint 4 |
| Feedback | `POST` | `/feedback/issues` | Available | Sprint 4 |
| Feedback | `GET` | `/feedback/issues/my` | Available | Sprint 4 |
| Agent | `POST` | `/agent/sessions` | Available | Sprint 4 (req §10) |
| Agent | `POST` | `/agent/sessions/{sessionId}/messages` | Available | Sprint 4 (req §10) |
| Agent | `POST` | `/agent/sessions/{sessionId}/confirm-feedback` | Available | Sprint 4 (req §10) |
| Agent | `POST` | `/agent/sessions/{sessionId}/confirm-booking` | Available | Sprint 4 (req §10) |
| Agent | `DELETE` | `/agent/sessions/{sessionId}` | Available | Sprint 4 (req §10) |
| Admin | `POST` | `/admin/login` | Available | Sprint 1 / Sprint 3 |
| Admin | `POST` | `/admin/logout` | Available | Sprint 3 |
| Admin | `GET` | `/admin/user/list` | Available | Sprint 1 / Sprint 3 |
| Admin Scooter | `GET` | `/admin/scooter/list` | Available | Sprint 1 / Sprint 3 |
| Admin Scooter | `GET` | `/admin/scooter/resolve-location` | Available | Sprint 2 / Sprint 3 |
| Admin Scooter | `POST` | `/admin/scooter/add` | Available | Sprint 1 / Sprint 3 |
| Admin Scooter | `POST` | `/admin/scooter/update` | Available | Sprint 1 / Sprint 3 |
| Admin Scooter | `DELETE` | `/admin/scooter/delete` | Available | Sprint 1 / Sprint 3 |
| Admin Store | `GET` | `/admin/stores` | Available | Sprint 3 |
| Admin Store | `GET` | `/admin/stores/{id}` | Available | Sprint 3 |
| Admin Store | `POST` | `/admin/stores` | Available | Sprint 3 |
| Admin Store | `PUT` | `/admin/stores/{id}` | Available | Sprint 3 |
| Admin Store | `DELETE` | `/admin/stores/{id}` | Available | Sprint 3 |
| Admin Pricing | `GET` | `/admin/pricing-plans` | Available | Sprint 2 / Sprint 3 |
| Admin Pricing | `GET` | `/admin/pricing-plans/{id}` | Available | Sprint 2 / Sprint 3 |
| Admin Pricing | `POST` | `/admin/pricing-plans` | Available | Sprint 2 / Sprint 3 |
| Admin Pricing | `PUT` | `/admin/pricing-plans/{id}` | Available | Sprint 2 / Sprint 3 |
| Admin Pricing | `DELETE` | `/admin/pricing-plans/{id}` | Available | Sprint 2 / Sprint 3 |
| Admin Revenue | `GET` | `/admin/revenue/weekly` | Available | Sprint 3 |
| Admin Revenue | `GET` | `/admin/revenue/daily` | Available | Sprint 4 |
| Admin Booking | `POST` | `/admin/bookings/unregistered` | Available | Sprint 4 |
| Admin Feedback | `GET` | `/admin/feedback/issues` | Available | Sprint 4 |
| Admin Feedback | `GET` | `/admin/feedback/issues/high-priority` | Available | Sprint 4 |
| Admin Feedback | `PUT` | `/admin/feedback/issues/{id}` | Available | Sprint 4 |

## 3. Enum updates

### 3.1 Booking status

| Value | Description |
| ------------------- | ------------------------------------ |
| `RESERVED` | Reserved; awaiting pickup |
| `IN_PROGRESS` | In progress |
| `OVERDUE` | Overdue; not returned |
| `AWAITING_PAYMENT` | Returned; awaiting payment |
| `COMPLETED` | Paid / completed |
| `CANCELLED` | Cancelled |
| `NO_SHOW_CANCELLED` | Auto-cancelled after pickup deadline |

### 3.2 Payment methods & discounts

| Enum | Value | Description |
| --------------- | --------------- | --------------------------------------------------- |
| `paymentMethod` | `CARD` | Mock pay with bound card |
| `paymentMethod` | `WALLET` | Pay from wallet balance |
| `customerType` | `REGULAR` | Regular customer |
| `customerType` | `STUDENT` | Student; 10% discount on payment |
| `customerType` | `SENIOR` | Senior; 10% discount on payment |
| `discountType` | `FREQUENT_USER` | ≥8 hours paid ride time in last 7 days; 10% off |
| `discountType` | `NONE` | No discount |

### 3.3 Feedback enums

| Field | Value | Description |
| ---------- | --------------- | ------------- |
| `category` | `SCOOTER_FAULT` | Scooter fault |
| `category` | `BOOKING` | Booking issue |
| `category` | `PAYMENT` | Payment issue |
| `category` | `OTHER` | Other |
| `priority` | `LOW` | Low |
| `priority` | `HIGH` | High |
| `status` | `OPEN` | Open |
| `status` | `IN_PROGRESS` | In progress |
| `status` | `RESOLVED` | Resolved |

### 3.4 FaultReport Agent (conversation)

| Field / type | Values | Description |
| ---------- | ------ | ------------- |
| `entryIntent` (request) | `FAULT_REPORT`, `BOOKING_ASSIST`, omit | Optional first-turn hint; same entry point for both flows (req 10.1). |
| `phase` (response) | `CHATTING`, `NEEDS_CLARIFICATION`, `READY_CONFIRM_FEEDBACK`, `READY_CONFIRM_BOOKING` | UI hint for whether to show a Confirm button. |
| `draft.type` | `FAULT_REPORT`, `BOOKING` | Structured preview **before** any write (req 10.4). |
| Fault draft fields | `bookingId?`, `category`, `content`, `priority?` | Maps to `FeedbackIssue` / `POST /feedback/issues`; `priority` may still be overridden by keyword rules (req 10.2, 9.4). |
| Booking draft fields | `storeId`, `appointmentStart`, `hiredPeriod`; optional `storeName` (display) | Maps to `POST /booking` body (req 10.3). |

## 4. User registration update

### 4.1 Register

> **Path:** `/user/register`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** Register user. From Sprint 4, `email` is required; `customerType` drives discount checks later.

Parameters: `QueryString` or `application/x-www-form-urlencoded`

| Name | Type | Required | Description |
| -------------- | ------ | -------- | ------------------------------------------------ |
| `username` | string | Yes | Username |
| `password` | string | Yes | Password; stored with BCrypt |
| `email` | string | Yes | Valid email; order confirmation |
| `customerType` | string | No | `REGULAR` / `STUDENT` / `SENIOR`; default `REGULAR` |

Example:

```shell
username=testuser&password=123456&email=testuser@example.com&customerType=STUDENT
```

Success: `Result<null>`

Common errors:

1. `Valid email is required`
2. `Username already exists`
3. `Invalid customer type`

## 5. Wallet & cards

### 5.1 Wallet summary

> **Path:** `/wallet`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** Wallet balance and bound card summaries.

Parameters: none

Success: `Result<WalletSummary>`

`WalletSummary`:

| Field | Type | Description |
| --------- | ------ | ---------------- |
| `balance` | number | Wallet balance |
| `cards` | array | Bound cards |

`cards[]`:

| Field | Type | Description |
| ------------------ | ------ | ---------------------------------- |
| `id` | number | Card ID |
| `bankName` | string | Bank name |
| `holderName` | string | Holder name |
| `maskedCardNumber` | string | e.g. `**** **** **** 1234` |
| `cardLastFour` | string | Last four |

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "balance": 80.00,
        "cards": [
            {
                "id": 3,
                "bankName": "ICBC",
                "holderName": "Alice",
                "maskedCardNumber": "**** **** **** 1234",
                "cardLastFour": "1234"
            }
        ]
    }
}
```

### 5.2 Bind card

> **Path:** `/wallet/cards`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Bind mock card. Server stores last four, fingerprint, BCrypt hash of card PIN — not full PAN.

Body: `application/json`

| Field | Type | Required | Description |
| -------------- | ------ | -------- | ----------------------------------- |
| `bankName` | string | Yes | Bank name |
| `holderName` | string | Yes | Holder name |
| `cardNumber` | string | Yes | 12–19 digits; spaces/dashes allowed |
| `cardPassword` | string | Yes | Mock card PIN |

Example:

```json
{
    "bankName": "ICBC",
    "holderName": "Alice",
    "cardNumber": "6222 0000 0000 1234",
    "cardPassword": "123456"
}
```

Success: `Result<BankCardSummary>`

Common errors:

1. `Bank card request is missing`
2. `Bank name, holder name, and card number are required`
3. `Card password is required`
4. `This bank card is already bound`
5. `Failed to bind bank card`

### 5.3 Recharge wallet

> **Path:** `/wallet/recharge`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Top up wallet after verifying bound card PIN.

Body: `application/json`

| Field | Type | Required | Description |
| -------------- | ------ | -------- | -------------------- |
| `cardId` | number | Yes | Bound card ID |
| `cardPassword` | string | Yes | Mock card PIN |
| `amount` | number | Yes | Amount > 0 |

Example:

```json
{
    "cardId": 3,
    "cardPassword": "123456",
    "amount": 50.00
}
```

Success: `Result<WalletSummary>`

Common errors:

1. `Card id and recharge amount are required`
2. `Recharge amount must be greater than zero`
3. `Bank card not found`
4. `Card password is incorrect`
5. `Failed to update wallet balance`

## 6. Payment & discounts

### 6.1 Pay booking

> **Path:** `/payment`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Mock pay for `AWAITING_PAYMENT` bookings via card or wallet; persists discount fields on payment.

Body: `application/json`

| Field | Type | Required | Description |
| --------------- | ------ | -------- | ----------------------------- |
| `bookingId` | number | Yes | Booking ID |
| `paymentMethod` | string | Yes | `CARD` or `WALLET` |
| `cardId` | number | Conditional | Required when `paymentMethod = CARD` |
| `cardPassword` | string | Conditional | Required when `paymentMethod = CARD` |

Card example:

```json
{
    "bookingId": 10,
    "paymentMethod": "CARD",
    "cardId": 3,
    "cardPassword": "123456"
}
```

Wallet example:

```json
{
    "bookingId": 10,
    "paymentMethod": "WALLET"
}
```

Success: `Result<Payment>`

`Payment` added/updated fields:

| Field | Type | Description |
| ---------------- | ------ | ----------------------------------------------- |
| `originalAmount` | number | Pre-discount amount |
| `discountType` | string | `NONE` / `STUDENT` / `SENIOR` / `FREQUENT_USER` |
| `discountRate` | number | e.g. `0.1000` |
| `discountAmount` | number | Discount amount |
| `amount` | number | Final paid amount |
| `paymentMethod` | string | `CARD` / `WALLET` |
| `cardLastFour` | string | Last four for card; `null` for wallet |
| `transactionId` | string | Mock transaction ID |
| `paymentTime` | string | Paid at |

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 7,
        "bookingId": 10,
        "userId": 5,
        "originalAmount": 100.00,
        "discountType": "STUDENT",
        "discountRate": 0.1000,
        "discountAmount": 10.00,
        "amount": 90.00,
        "status": "SUCCESS",
        "paymentMethod": "CARD",
        "cardLastFour": "1234",
        "transactionId": "TXN-1234567890ABCDEF",
        "paymentTime": "2026-05-07T16:20:00"
    }
}
```

Common errors:

1. `Booking id and payment method are required`
2. `Unauthorized`
3. `Booking not found`
4. `Not your booking`
5. `Return the scooter before payment`
6. `Booking is not awaiting payment`
7. `Already paid for this booking`
8. `Unsupported payment method`
9. `Insufficient wallet balance`
10. `Card id is required`
11. `Card password is incorrect`

### 6.2 Payment status after return

From Sprint 4, return endpoints **no longer** auto-create successful payments:

| Path | Method | Sprint 4 behavior |
| ---------------------------------- | -------- | ------------------------------------------------------------ |
| `/booking/{bookingId}/return` | `POST` | Computes store booking cost; sets `AWAITING_PAYMENT`; returns `BookingSettlementResult` with `payment = null` |
| `/booking/scan/{bookingId}/return` | `POST` | Computes scan cost; sets `AWAITING_PAYMENT`; returns `BookingSettlementResult` with `payment = null` |

After a successful return, call `/payment`.

## 7. Renew & modify period

### 7.1 Renew booking

> **Path:** `/booking/renew`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Append a hire period to the current user’s in-store pickup booking that is `IN_PROGRESS` or `OVERDUE`.

Parameters: `QueryString` or `application/x-www-form-urlencoded`

| Name | Type | Required | Description |
| ------------- | ------ | -------- | ------------------------------------------------------ |
| `bookingId` | number | Yes | Booking ID |
| `hiredPeriod` | string | Yes | Period to append, e.g. `HOUR_1`, `HOUR_4`, `DAY_1`, `WEEK_1` |

Example:

```shell
bookingId=10&hiredPeriod=HOUR_4
```

Success: `Result<Booking>`

Rules:

1. `STORE_PICKUP` only.
2. Status must be `IN_PROGRESS` or `OVERDUE`.
3. Must have picked `scooterId` and not returned.
4. New end must be after current end and after now.
5. Store enabled; inventory must cover extended window.
6. Renew **appends**: `newEnd = currentEnd + hiredPeriod`, `totalCost = currentBaseCost + selectedPrice`.
7. If status was `OVERDUE`, renew restores `IN_PROGRESS`.

Common errors:

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can be extended`
4. `Only active or overdue bookings can be extended`
5. `Booking has no picked scooter`
6. `Returned bookings cannot be extended`
7. `Pricing plan not found`
8. `New hire period must extend the booking`
9. `Store inventory is fully booked for the selected time`

### 7.2 Modify hire period

> **Path:** `/booking/modify-period`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Switch to a **longer** hire period for an in-store pickup booking; recomputes total from new period.

Parameters: `QueryString` or `application/x-www-form-urlencoded`

| Name | Type | Required | Description |
| ------------- | ------ | -------- | ---------------------------- |
| `bookingId` | number | Yes | Booking ID |
| `hiredPeriod` | string | Yes | New period, e.g. `DAY_1`, `WEEK_1` |

Example:

```shell
bookingId=10&hiredPeriod=DAY_1
```

Success: `Result<Booking>`

Rules:

1. Base validation same as `/booking/renew`.
2. Modify **re-bases** end: `newEnd = booking.startTime + hiredPeriod`.
3. New end must still be after prior end.
4. Price: `totalCost = selectedPrice` for new period.

## 8. Unregistered customer booking (staff)

### 8.1 Create unregistered store booking

> **Path:** `/admin/bookings/unregistered`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Staff creates store reservation for walk-in customer. Backend creates `guest_*` user; booking stores name, email, creator staff ID; sends confirmation email.

Body: `application/json`

| Field | Type | Required | Description |
| ------------------ | ------ | -------- | ----------------------- |
| `customerName` | string | Yes | Name, max 128 chars |
| `customerEmail` | string | Yes | Email for confirmation |
| `storeId` | number | Yes | Store ID |
| `appointmentStart` | string | Yes | ISO-8601 start |
| `hiredPeriod` | string | Yes | Hire period code |

Example:

```json
{
    "customerName": "Guest Customer",
    "customerEmail": "guest@example.com",
    "storeId": 1,
    "appointmentStart": "2026-05-08T10:00:00",
    "hiredPeriod": "DAY_1"
}
```

Success: `Result<Booking>`

Common errors:

1. `Forbidden: admin only`
2. `Booking request is missing`
3. `Customer name is required`
4. `Valid customer email is required`
5. `Store is required`
6. `Store inventory is fully booked for the selected time`
7. `Failed to create guest user`

## 9. Feedback

### 9.1 Submit feedback

> **Path:** `/feedback/issues`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Short feedback / fault report for user’s own booking.

Body: `application/json`

| Field | Type | Required | Description |
| ----------- | ------ | -------- | ------------------------------------------------- |
| `bookingId` | number | Yes | User’s booking ID |
| `category` | string | Yes | `SCOOTER_FAULT` / `BOOKING` / `PAYMENT` / `OTHER` |
| `content` | string | Yes | 5–500 characters |

Example:

```json
{
    "bookingId": 10,
    "category": "SCOOTER_FAULT",
    "content": "The brake feels unsafe and the lock is broken."
}
```

Success: `Result<FeedbackIssue>`

Priority rules:

1. If content matches safety/fault keywords, `priority = HIGH`, `status = OPEN`.
2. Otherwise default `priority = LOW`, `status = RESOLVED`.
3. Keywords include English: `brake`, `broken`, `crash`, `accident`, `danger`, `battery`, `lock`, etc., and Chinese: 刹车, 事故, 危险, 电池, 锁, 失控, etc.

Common errors:

1. `Feedback request is missing`
2. `Unauthorized`
3. `Booking id is required`
4. `Booking not found`
5. `Not your booking`
6. `Invalid feedback category`
7. `Feedback content must be 5 to 500 characters`

### 9.2 My feedback

> **Path:** `/feedback/issues/my`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** List current user’s feedback; optional filter by booking.

Query:

| Name | Type | Required | Description |
| ----------- | ------ | -------- | -------------------- |
| `bookingId` | number | No | Filter to one booking |

Success: `Result<List<FeedbackIssue>>`

### 9.3 Admin list feedback

> **Path:** `/admin/feedback/issues`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Filtered list by priority, status, keyword.

Query:

| Name | Type | Required | Description |
| ---------- | ------ | -------- | ------------------------------------------- |
| `priority` | string | No | `LOW` / `HIGH` |
| `status` | string | No | `OPEN` / `IN_PROGRESS` / `RESOLVED` |
| `keyword` | string | No | Matches `content` or `category`; max 100 chars |

Success: `Result<List<FeedbackIssue>>`

### 9.4 High-priority feedback

> **Path:** `/admin/feedback/issues/high-priority`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** All `priority = HIGH` issues.

Parameters: none

Success: `Result<List<FeedbackIssue>>`

### 9.5 Admin update feedback

> **Path:** `/admin/feedback/issues/{id}`
>
> **Method:** `PUT`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update priority, status, resolution note.

Path:

| Name | Type | Required | Description |
| -------- | ------ | -------- | ------- |
| `id` | number | Yes | Issue ID |

Body: `application/json`

| Field | Type | Required | Description |
| ---------------- | ------ | -------- | ----------------------------------- |
| `priority` | string | No | `LOW` / `HIGH` |
| `status` | string | No | `OPEN` / `IN_PROGRESS` / `RESOLVED` |
| `resolutionNote` | string | No | Note, max 500 chars |

Example:

```json
{
    "priority": "HIGH",
    "status": "IN_PROGRESS",
    "resolutionNote": "Assigned to maintenance staff."
}
```

Success: `Result<FeedbackIssue>`

Common errors:

1. `Feedback issue id is required`
2. `Feedback update request is missing`
3. `Feedback issue not found`
4. `Invalid feedback priority`
5. `Invalid feedback status`
6. `Resolution note must be 500 characters or fewer`

## 10. AI customer service (FaultReport Agent)

Aligned with **`wiki/requirement-docu/sprint4_requirements.md` §10**. The agent is integrated on the **user feedback page**, exposes a single conversational entry for:

1. **Intelligent fault reporting** — natural language → structured fields → confirm → persists like **`POST /feedback/issues`** (§9).
2. **Intelligent booking assistant** — natural language → store + time + hire period → confirm → persists like **`POST /booking`** (store pickup; Sprint 3 doc §4.2).

**Principles (req 10.4–10.5):**

- All `/agent/**` routes require **JWT**; they are **not** in the public list in §1.1.
- **LLM output is advisory.** Booking and feedback writes run only after **explicit confirm** endpoints; ambiguous or invalid drafts must not auto-submit (clarify in chat instead).
- Responses must **not** include JWTs, full card numbers, card passwords, or other payment secrets.
- On LLM/provider failure, return a clear error (e.g. `AI service temporarily unavailable`) so the client can keep **manual** feedback and booking flows.

### 10.1 `AgentSession`

| Field | Type | Description |
| ----- | ---- | ----------- |
| `sessionId` | string | Server-issued id (e.g. UUID). |
| `userId` | number | Owner; always the authenticated user. |
| `entryIntent` | string | `FAULT_REPORT` \| `BOOKING_ASSIST` \| omitted. |
| `createdAt` | string | Session created. |
| `updatedAt` | string | Last activity (optional). |

Sessions may use a server-side TTL (e.g. 30 minutes idle); expired id → `Agent session not found or expired`.

### 10.2 `AgentTurnResult`

| Field | Type | Description |
| ----- | ---- | ----------- |
| `assistantMessage` | string | Assistant text for the UI. |
| `phase` | string | One of §3.4 `phase` values. |
| `draft` | object \| null | Structured preview; see §3.4. |
| `requiresConfirmation` | boolean | When `true`, UI should offer **Confirm** to call §10.6 or §10.7. |

### 10.3 Start session

> **Path:** `/agent/sessions`  
> **Method:** `POST`  
> **Auth:** Yes  
> **Description:** Create a new FaultReport Agent conversation.

Body: `application/json` (all fields optional)

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `entryIntent` | string | No | `FAULT_REPORT` or `BOOKING_ASSIST`; omit for generic greeting. |

Success: `Result<AgentSession>`

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "entryIntent": "FAULT_REPORT",
        "createdAt": "2026-05-17T10:00:00"
    }
}
```

### 10.4 Send message (chat turn)

> **Path:** `/agent/sessions/{sessionId}/messages`  
> **Method:** `POST`  
> **Auth:** Yes  
> **Description:** Send a user message; backend builds LLM context (session + safe domain facts), returns assistant reply and optional `draft`.

Path:

| Field | Type | Required |
| ----- | ---- | -------- |
| `sessionId` | string | Yes |

Body:

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `content` | string | Yes | User text; max length implementation-defined (e.g. 2000). |

Success: `Result<AgentTurnResult>`

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "assistantMessage": "Thanks. Which booking ID does this relate to, or say \"none\" if it is not tied to an order.",
        "phase": "CHATTING",
        "draft": null,
        "requiresConfirmation": false
    }
}
```

Example when a fault draft is ready for confirmation:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "assistantMessage": "Please confirm submitting: category SCOOTER_FAULT for booking 10 — \"Brake feels loose\".",
        "phase": "READY_CONFIRM_FEEDBACK",
        "draft": {
            "type": "FAULT_REPORT",
            "bookingId": 10,
            "category": "SCOOTER_FAULT",
            "content": "Brake feels loose",
            "priority": "HIGH"
        },
        "requiresConfirmation": true
    }
}
```

Common errors:

1. `Unauthorized`
2. `Agent session not found or expired`
3. `Message content is required`
4. `AI service temporarily unavailable`

### 10.5 Confirm fault report

> **Path:** `/agent/sessions/{sessionId}/confirm-feedback`  
> **Method:** `POST`  
> **Auth:** Yes  
> **Description:** After user confirmation, create a feedback issue using the **same validation** as `POST /feedback/issues` (ownership, category, content 5–500 chars, keyword-based priority).

Body: `application/json` — optional field overrides. If omitted, server uses the last eligible `draft` with `draft.type = FAULT_REPORT`.

| Field | Type | Required |
| ----- | ---- | -------- |
| `bookingId` | number | No |
| `category` | string | No |
| `content` | string | No |

Success: `Result<FeedbackIssue>`

Common errors: same as §9.1, plus e.g. `No draft to submit`, `Confirm not allowed in current phase`, `Agent session not found or expired`.

### 10.6 Confirm store booking

> **Path:** `/agent/sessions/{sessionId}/confirm-booking`  
> **Method:** `POST`  
> **Auth:** Yes  
> **Description:** After user confirmation, create a store pickup booking with the **same rules** as `POST /booking` (unfinished booking, store status, time window, inventory, etc.).

Body: optional overrides — `storeId`, `appointmentStart`, `hiredPeriod` (`application/json`).

Success: `Result<Booking>`

Common errors: same as store `POST /booking` in Sprint 3 doc, plus session/draft errors as in §10.5.

### 10.7 Abandon session

> **Path:** `/agent/sessions/{sessionId}`  
> **Method:** `DELETE`  
> **Auth:** Yes  
> **Description:** Discard conversation state.

Success: `Result<null>`

**Implementation note:** The backend may reuse internal services for `POST /feedback/issues` and `POST /booking` inside confirm handlers so validation stays single-sourced (req 10.3–10.4).

## 11. Daily revenue

### 11.1 Last 7 calendar days

> **Path:** `/admin/revenue/daily`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Successful payments grouped by `DATE(payment_time)` for the last 7 calendar days — **not** grouped by `hire_period`.

Parameters: none

Success: `Result<AdminDailyRevenueSummary>`

`AdminDailyRevenueSummary`:

| Field | Type | Description |
| ------------------------ | ------ | --------------------------------------------- |
| `windowStartDate` | string | Start date (inclusive) |
| `windowEndDate` | string | End date (inclusive) |
| `buckets` | array | 7 buckets; zero when no revenue |
| `totalRevenue` | number | 7-day total |
| `mostPopularRevenueDate` | string | Date with most orders; `null` if none |

`buckets[]`:

| Field | Type | Description |
| -------------- | ------ | ------------------ |
| `revenueDate` | string | Date |
| `orderCount` | number | Successful payment count |
| `totalRevenue` | number | Day total |

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "windowStartDate": "2026-05-01",
        "windowEndDate": "2026-05-07",
        "totalRevenue": 230.00,
        "mostPopularRevenueDate": "2026-05-06",
        "buckets": [
            {
                "revenueDate": "2026-05-01",
                "orderCount": 0,
                "totalRevenue": 0
            },
            {
                "revenueDate": "2026-05-06",
                "orderCount": 5,
                "totalRevenue": 120.00
            }
        ]
    }
}
```

## 12. Health checks

### 12.1 Root

> **Path:** `/`
>
> **Method:** `GET`
>
> **Auth:** No

Response:

```json
{
    "status": "ok"
}
```

### 12.2 Healthz

> **Path:** `/healthz`
>
> **Method:** `GET`
>
> **Auth:** No

Response:

```json
{
    "status": "ok"
}
```

## 13. Legacy routes still disabled

These remain in `BookingController` but the service layer returns the legacy-disabled error — **do not** use in new UIs:

| Path | Method | Status | Use instead |
| ------------------- | -------- | -------- | ------------------------------------------------------------ |
| `/booking/status` | `POST` | Disabled | Store / scan flow endpoints |
| `/booking/activate` | `POST` | Disabled | `/booking/{bookingId}/pickup` or `/booking/scan/start` |
| `/booking/cancel` | `POST` | Disabled | `/booking/{bookingId}/cancel` |
| `/booking/finish` | `POST` | Disabled | `/booking/{bookingId}/return` or `/booking/scan/{bookingId}/return` |

Typical response:

```json
{
    "code": 1,
    "message": "Legacy direct scooter booking is no longer supported",
    "data": null
}
```

**Note:** `/booking/renew` and `/booking/modify-period` are **no longer** in this disabled list — restored in Sprint 4.

## 14. Database migrations

### 14.1 New database

For a greenfield DB, run the latest full script:

| Path | Description |
| ------------------------------------------ | ---------------------------------------- |
| `backend/src/main/resources/db/schema.sql` | Full schema, indexes, FKs, seed |

Windows PowerShell example:

```powershell
cd "C:\path\to\Green-go\backend"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\schema.sql"
```

Adjust database name, user, host (`-h`), port (`-P`) as needed.

### 14.2 Backup before upgrade

```powershell
cd "C:\path\to\Green-go\backend"
cmd /c "mysqldump -u root -p xjco2913 > xjco2913_backup_before_sprint4.sql"
```

### 14.3 Migration order (existing DB)

Incremental scripts are usually run **once**. Most `ALTER TABLE` statements are not fully idempotent — verify schema before re-running.

| Order | Path | When needed |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 | `backend/src/main/resources/db/scooter_location_migration.sql` | Very old DBs missing `scooter.longitude` / `scooter.latitude` |
| 2 | `backend/src/main/resources/db/store_rental_phase1_migration.sql` | Legacy direct rental → store pickup |
| 3 | `backend/src/main/resources/db/scan_ride_phase2_migration.sql` | Add scan ride, per-minute pricing, free-float data |
| 4 | `backend/src/main/resources/db/unregistered_booking_migration.sql` | Staff booking for unregistered customers |
| 5 | `backend/src/main/resources/db/feedback_issue_migration.sql` | Feedback / issue tables |
| 6 | `backend/src/main/resources/db/discount_phase_migration.sql` | User type + payment discount columns |
| 7 | `backend/src/main/resources/db/concurrency_hardening_migration.sql` | Concurrency indexes for booking/pay |
| 8 | `backend/src/main/resources/db/bank_card_security_migration.sql` | Card fingerprint, larger BCrypt fields, duplicate binding guard |

Optional:

| Path | Description |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `backend/src/main/resources/db/scooter_xipu_location_migration.sql` | Refresh demo scooter coords near Xipu; often unnecessary if `schema.sql` is current |

Example — run in order (adjust paths/credentials):

```powershell
cd "C:\path\to\Green-go\backend"

cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\scooter_location_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\store_rental_phase1_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\scan_ride_phase2_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\unregistered_booking_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\feedback_issue_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\discount_phase_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\concurrency_hardening_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\bank_card_security_migration.sql"
```

If your DB already reflects a later sprint, **don’t** rerun from step 1 blindly — inspect missing columns/tables and start at the right script.

### 14.4 Post-migration checks

```powershell
mysql -u root -p xjco2913 -e "DESC user;"
mysql -u root -p xjco2913 -e "DESC bank_card;"
mysql -u root -p xjco2913 -e "DESC payment;"
mysql -u root -p xjco2913 -e "DESC feedback_issue;"
```

Expect:

1. `user.password` ~`VARCHAR(128)` plus `customer_type`, `wallet_balance`.
2. `bank_card`: `card_last_four`, `card_fingerprint`, `password_hash`.
3. `payment`: `original_amount`, `discount_type`, `discount_rate`, `discount_amount`, `payment_method`.
4. Table `feedback_issue` exists.

### 14.5 Bank card security migration notes

`bank_card_security_migration.sql` upgrades **schema only**. Legacy rows are upgraded in two steps:

1. Script widens `password_hash` for BCrypt and adds `card_fingerprint`.
2. On next successful recharge/pay with old card PIN, the service upgrades MD5 PIN → BCrypt, converts stored full PAN to fingerprint + last four, then clears `card_number`.

After migration, some legacy rows may linger until users successfully verify card PIN.
