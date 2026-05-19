# Green Go API Documentation - Merged Sprint 1-4

> Notes:
>
> 1. This document merges the Sprint 1, Sprint 2, Sprint 3, and Sprint 4 API documents into one current API reference.
> 2. The latest backend behavior wins when older sprint documents conflict with newer ones.
> 3. This document was cross-checked against the current `backend/` controller routes.
> 4. Current LLM customer service is exposed by `POST /fault-report/chat`. The current backend does not expose `/agent/**` routes.

## 1. General

### 1.1 Authentication

Protected APIs require:

```http
Authorization: <JWT>
```

or:

```http
Authorization: Bearer <JWT>
```

The JWT is returned by `/user/login` or `/admin/login`.

The following endpoints do not require JWT:

| Path | Method | Description |
| ---- | ------ | ----------- |
| `/` | `GET` | Health check |
| `/healthz` | `GET` | Health check |
| `/user/register` | `POST` | Register |
| `/user/login` | `POST` | User login |
| `/admin/login` | `POST` | Admin login |
| `/scooter/list` | `GET` | Public map scooter list |
| `/store/list` | `GET` | Public store list |
| `/store/{storeId}` | `GET` | Public store detail |

All `/admin/**` endpoints require the current user role to be `MANAGER`. Otherwise:

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```

### 1.2 Standard Response Shape

Most business APIs return `Result<T>`:

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `code` | number | Yes | `0` success, `1` failure |
| `message` | string | Yes | `Success` on success; error text on failure |
| `data` | any | No | Response payload |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Health checks return a plain object instead of `Result<T>`.

### 1.3 Main Enums

#### 1.3.1 Rental Type

| Value | Description |
| ----- | ----------- |
| `STORE_PICKUP` | Scheduled pickup at a store |
| `SCAN_RIDE` | Free-floating scan-to-ride scooter |

#### 1.3.2 Booking Status

| Value | Description |
| ----- | ----------- |
| `RESERVED` | Reserved; awaiting pickup |
| `IN_PROGRESS` | In progress |
| `OVERDUE` | Overdue and not returned |
| `AWAITING_PAYMENT` | Returned and awaiting payment |
| `COMPLETED` | Paid and completed |
| `CANCELLED` | Cancelled |
| `NO_SHOW_CANCELLED` | Auto-cancelled after pickup deadline |

#### 1.3.3 Scooter Status

| Value | Description |
| ----- | ----------- |
| `AVAILABLE` | Available |
| `IN_USE` | In use |
| `MAINTENANCE` | Under maintenance |
| `DISABLED` | Disabled |

#### 1.3.4 Other Enums

| Field | Values |
| ----- | ------ |
| `lockStatus` | `LOCKED`, `UNLOCKED` |
| `store.status` | `ENABLED`, `DISABLED` |
| `paymentMethod` | `CARD`, `WALLET` |
| `customerType` | `REGULAR`, `STUDENT`, `SENIOR` |
| `discountType` | `NONE`, `STUDENT`, `SENIOR`, `FREQUENT_USER` |
| `feedback.category` | `SCOOTER_FAULT`, `BOOKING`, `PAYMENT`, `OTHER` |
| `feedback.priority` | `LOW`, `HIGH` |
| `feedback.status` | `OPEN`, `IN_PROGRESS`, `RESOLVED` |

### 1.4 Common Object Fields

#### 1.4.1 Scooter

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | number | Scooter ID |
| `scooterCode` | string | Business code, e.g. `SC001` |
| `status` | string | Scooter status |
| `storeId` | number | Store ID; `null` for scan scooters |
| `rentalMode` | string | `STORE_PICKUP` or `SCAN_RIDE` |
| `lockStatus` | string | `LOCKED` or `UNLOCKED` |
| `location` | string | Location label |
| `longitude` | number | GCJ-02 longitude |
| `latitude` | number | GCJ-02 latitude |
| `createdAt` | string | Created time |
| `updatedAt` | string | Updated time |
| `storeName` | string | Store name, when joined |
| `storeAddress` | string | Store address, when joined |

#### 1.4.2 Store

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | number | Store ID |
| `name` | string | Store name |
| `address` | string | Address |
| `longitude` | number | Longitude |
| `latitude` | number | Latitude |
| `status` | string | `ENABLED` or `DISABLED` |
| `totalInventory` | number | Total inventory |
| `currentAvailableInventory` | number | Currently available inventory |
| `bookableInventory` | number | Bookable inventory for selected appointment window |
| `appointmentStart` | string | Query appointment start, when applicable |
| `appointmentEnd` | string | Query appointment end, when applicable |

#### 1.4.3 Booking

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | number | Booking ID |
| `userId` | number | User ID |
| `customerName` | string | Guest customer name for staff-created bookings |
| `customerEmail` | string | Guest customer email for staff-created bookings |
| `createdByStaffUserId` | number | Staff user ID for guest booking |
| `scooterId` | number | Scooter ID |
| `pricingPlanId` | number | Pricing plan ID |
| `storeId` | number | Store ID; `null` for scan rides |
| `rentalType` | string | `STORE_PICKUP` or `SCAN_RIDE` |
| `startTime` | string | Appointment start or scan start |
| `endTime` | string | Planned end or actual end |
| `pickupDeadline` | string | Store pickup deadline |
| `pickupTime` | string | Actual pickup or ride start |
| `returnTime` | string | Actual return time |
| `pickupLocation` | string | Pickup location snapshot |
| `returnLocation` | string | Return location snapshot |
| `totalCost` | number | Final cost |
| `overdueCost` | number | Overdue surcharge |
| `status` | string | Booking status |
| `storeName` | string | Store name, when joined |
| `scooterCode` | string | Scooter code, when joined |
| `hirePeriod` | string | Pricing plan period code, when joined |

#### 1.4.4 Payment

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | number | Payment ID |
| `bookingId` | number | Booking ID |
| `userId` | number | User ID |
| `originalAmount` | number | Amount before discount |
| `discountType` | string | `NONE`, `STUDENT`, `SENIOR`, `FREQUENT_USER` |
| `discountRate` | number | Discount rate, e.g. `0.1000` |
| `discountAmount` | number | Discount amount |
| `amount` | number | Final paid amount |
| `status` | string | `SUCCESS` |
| `paymentMethod` | string | `CARD` or `WALLET` |
| `cardLastFour` | string | Card last four; `null` for wallet |
| `transactionId` | string | Mock transaction ID |
| `paymentTime` | string | Payment time |

## 2. Route Index

| Module | Method | Path | Status |
| ------ | ------ | ---- | ------ |
| Health | `GET` | `/` | Available |
| Health | `GET` | `/healthz` | Available |
| User | `POST` | `/user/register` | Available |
| User | `POST` | `/user/login` | Available |
| User | `POST` | `/user/logout` | Available |
| User | `GET` | `/user/my-orders` | Available |
| Wallet | `GET` | `/wallet` | Available |
| Wallet | `POST` | `/wallet/cards` | Available |
| Wallet | `POST` | `/wallet/recharge` | Available |
| Scooter | `GET` | `/scooter/list` | Available |
| Scooter | `GET` | `/scooter/route` | Available |
| Store | `GET` | `/store/list` | Available |
| Store | `GET` | `/store/{storeId}` | Available |
| Booking | `GET` | `/booking` | Available |
| Booking | `POST` | `/booking` | Available |
| Booking | `POST` | `/booking/{bookingId}/cancel` | Available |
| Booking | `GET` | `/booking/{bookingId}/pickup-scooters` | Available |
| Booking | `POST` | `/booking/{bookingId}/pickup` | Available |
| Booking | `POST` | `/booking/{bookingId}/lock` | Available |
| Booking | `POST` | `/booking/{bookingId}/unlock` | Available |
| Booking | `POST` | `/booking/{bookingId}/return` | Available |
| Booking | `POST` | `/booking/scan/start` | Available |
| Booking | `POST` | `/booking/scan/{bookingId}/lock` | Available |
| Booking | `POST` | `/booking/scan/{bookingId}/unlock` | Available |
| Booking | `POST` | `/booking/scan/{bookingId}/return` | Available |
| Booking | `POST` | `/booking/renew` | Available |
| Booking | `POST` | `/booking/modify-period` | Available |
| Booking legacy | `POST` | `/booking/status` | Disabled at service layer |
| Booking legacy | `POST` | `/booking/activate` | Disabled at service layer |
| Booking legacy | `POST` | `/booking/cancel` | Disabled at service layer |
| Booking legacy | `POST` | `/booking/finish` | Disabled at service layer |
| Payment | `POST` | `/payment` | Available |
| Feedback | `POST` | `/feedback/issues` | Available |
| Feedback | `GET` | `/feedback/issues/my` | Available |
| LLM customer service | `POST` | `/fault-report/chat` | Available |
| Admin auth | `POST` | `/admin/login` | Available |
| Admin auth | `POST` | `/admin/logout` | Available |
| Admin user | `GET` | `/admin/user/list` | Available |
| Admin scooter | `GET` | `/admin/scooter/list` | Available |
| Admin scooter | `GET` | `/admin/scooter/resolve-location` | Available |
| Admin scooter | `POST` | `/admin/scooter/add` | Available |
| Admin scooter | `POST` | `/admin/scooter/update` | Available |
| Admin scooter | `DELETE` | `/admin/scooter/delete` | Available |
| Admin store | `GET` | `/admin/stores` | Available |
| Admin store | `GET` | `/admin/stores/{id}` | Available |
| Admin store | `POST` | `/admin/stores` | Available |
| Admin store | `PUT` | `/admin/stores/{id}` | Available |
| Admin store | `DELETE` | `/admin/stores/{id}` | Available |
| Admin pricing | `GET` | `/admin/pricing-plans` | Available |
| Admin pricing | `GET` | `/admin/pricing-plans/{id}` | Available |
| Admin pricing | `POST` | `/admin/pricing-plans` | Available |
| Admin pricing | `PUT` | `/admin/pricing-plans/{id}` | Available |
| Admin pricing | `DELETE` | `/admin/pricing-plans/{id}` | Available |
| Admin booking | `POST` | `/admin/bookings/unregistered` | Available |
| Admin feedback | `GET` | `/admin/feedback/issues` | Available |
| Admin feedback | `GET` | `/admin/feedback/issues/high-priority` | Available |
| Admin feedback | `PUT` | `/admin/feedback/issues/{id}` | Available |
| Admin revenue | `GET` | `/admin/revenue/weekly` | Available |
| Admin revenue | `GET` | `/admin/revenue/daily` | Available |

## 3. Health APIs

### 3.1 Root Health Check

> **Path:** `/`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** Basic health check.

Response:

```json
{
    "status": "ok"
}
```

### 3.2 Healthz

> **Path:** `/healthz`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** Basic health check.

Response:

```json
{
    "status": "ok"
}
```

## 4. User APIs

### 4.1 Register

#### 4.1.1 Basic Info

> **Path:** `/user/register`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** Register a customer. Sprint 4 requires `email` and supports `customerType`.

#### 4.1.2 Request Parameters

Content-Type: query string or `application/x-www-form-urlencoded`

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `username` | string | Yes | Username, 5 to 16 non-whitespace characters |
| `password` | string | Yes | Password, 5 to 16 non-whitespace characters |
| `email` | string | Yes | Valid email address |
| `customerType` | string | No | `REGULAR`, `STUDENT`, or `SENIOR`; default `REGULAR` |

Request example:

```shell
username=testuser&password=123456&email=testuser@example.com&customerType=STUDENT
```

#### 4.1.3 Response

Success: `Result<null>`

Common errors:

1. `Valid email is required`
2. `Username already exists`
3. `Invalid customer type`

### 4.2 Login

#### 4.2.1 Basic Info

> **Path:** `/user/login`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** User login; returns a JWT.

#### 4.2.2 Request Parameters

Content-Type: query string or `application/x-www-form-urlencoded`

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `username` | string | Yes | Username |
| `password` | string | Yes | Password |

Request example:

```shell
username=testuser&password=123456
```

#### 4.2.3 Response

Success: `Result<String>`, where `data` is the JWT.

```json
{
    "code": 0,
    "message": "Success",
    "data": "eyJhbGciOiJIUzI1NiJ9..."
}
```

Common errors:

1. `Invalid username or password`
2. `User is disabled`

### 4.3 Logout

> **Path:** `/user/logout`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Invalidate the current user session.

Parameters: none

Success: `Result<null>`

Common errors:

1. `Unauthorized`

### 4.4 My Orders

> **Path:** `/user/my-orders`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** List the current user's bookings.

Parameters: none

Success: `Result<List<Booking>>`

Common errors:

1. `Unauthorized`

## 5. Map, Scooter, and Store APIs

### 5.1 Map Scooter List

> **Path:** `/scooter/list`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** List available free-floating scan ride scooters for the map.

Parameters: none

Success: `Result<List<Scooter>>`

Notes:

1. Returns only scooters where `rentalMode = SCAN_RIDE` and `status = AVAILABLE`.
2. Use `longitude` and `latitude` for map pins.

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 11,
            "scooterCode": "SC201",
            "status": "AVAILABLE",
            "rentalMode": "SCAN_RIDE",
            "lockStatus": "LOCKED",
            "location": "Xipu East Roadside",
            "longitude": 103.982120,
            "latitude": 30.767320
        }
    ]
}
```

### 5.2 Walking Route to Scooter

> **Path:** `/scooter/route`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** Get walking route from user coordinates to a target scooter.

Query parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `scooterId` | number | Yes | Scooter ID |
| `fromLongitude` | number | Yes | User longitude |
| `fromLatitude` | number | Yes | User latitude |

Success: `Result<ScooterWalkingRoute>`

Common errors:

1. `Scooter not found`
2. `Scooter is not available`
3. `Walking route is only available for scan ride scooters`
4. `Current location is invalid`
5. `AMap route service is not configured`
6. `Failed to plan walking route`

### 5.3 Store List

> **Path:** `/store/list`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** List enabled stores and inventory.

Query parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `appointmentStart` | string | No | ISO-8601 local date-time, e.g. `2026-05-20T10:00:00` |
| `hiredPeriod` | string | No | Example: `HOUR_4`, `DAY_1` |

Success: `Result<List<Store>>`

Notes:

1. `appointmentStart` and `hiredPeriod` must be provided together or omitted together.
2. Without a time window, `bookableInventory = currentAvailableInventory`.
3. With a time window, `bookableInventory` is inventory available for that slot.

Common errors:

1. `appointmentStart and hiredPeriod must be provided together`
2. `Appointment start must be in the future`
3. `Appointment start cannot be more than 30 days ahead`

### 5.4 Store Detail

> **Path:** `/store/{storeId}`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** Get one enabled store and inventory.

Path parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `storeId` | number | Yes | Store ID |

Query parameters: same as `/store/list`.

Success: `Result<Store>`

Common errors:

1. `Store not found`
2. `appointmentStart and hiredPeriod must be provided together`

## 6. Booking APIs

### 6.1 Appointment Pricing Plans

> **Path:** `/booking`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** List pricing plans available for scheduled store pickup.

Parameters: none

Success: `Result<List<PricingPlan>>`

Notes:

1. Customer booking plans exclude scan ride `MINUTE_*` plans.
2. Typical codes: `HOUR_1`, `HOUR_4`, `DAY_1`, `WEEK_1`.

### 6.2 Create Store Pickup Booking

> **Path:** `/booking`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Create a store pickup reservation.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `storeId` | number | Yes | Store ID |
| `appointmentStart` | string | Yes | ISO-8601 local date-time |
| `hiredPeriod` | string | Yes | Store pickup period code |

Example:

```json
{
    "storeId": 1,
    "appointmentStart": "2026-05-20T10:00:00",
    "hiredPeriod": "DAY_1"
}
```

Success: `Result<Booking>`

Common errors:

1. `Booking request is missing`
2. `Store is required`
3. `Appointment start is required`
4. `Appointment start must be in the future`
5. `Appointment start cannot be more than 30 days ahead`
6. `Pricing plan not found`
7. `You already have an unfinished booking`
8. `Store is not available`
9. `Store has no available inventory`
10. `Store inventory is fully booked for the selected time`

### 6.3 Cancel Store Reservation

> **Path:** `/booking/{bookingId}/cancel`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Cancel the current user's reserved store pickup booking.

Path parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `bookingId` | number | Yes | Booking ID |

Success: `Result<Booking>`

Common errors:

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can be cancelled`
4. `Only reserved bookings can be cancelled`

### 6.4 Pickup Scooter List

> **Path:** `/booking/{bookingId}/pickup-scooters`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** List scooters available for pickup at the booking store.

Path parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `bookingId` | number | Yes | Booking ID |

Success: `Result<List<Scooter>>`

Common errors:

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can list pickup scooters`
4. `Only reserved bookings can list pickup scooters`

### 6.5 Pickup at Store

> **Path:** `/booking/{bookingId}/pickup`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Bind a store scooter to a reservation and start the ride.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `scooterId` | number | Yes | Scooter ID to pick up |

Example:

```json
{
    "scooterId": 3
}
```

Success: `Result<Booking>`

Common errors:

1. `Pickup scooter is required`
2. `Only store pickup bookings can be picked up`
3. `Only reserved bookings can be picked up`
4. `Pickup is not open yet`
5. `Pickup window has expired`
6. `Scooter does not belong to the booking store`
7. `Scooter is not available for pickup`

### 6.6 Lock Store Booking Scooter

> **Path:** `/booking/{bookingId}/lock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Lock the scooter for an active or overdue store pickup booking.

Success: `Result<Booking>`

Common errors:

1. `Booking has no picked scooter`
2. `Only active or overdue bookings can change scooter lock status`
3. `Scooter not found`

### 6.7 Unlock Store Booking Scooter

> **Path:** `/booking/{bookingId}/unlock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Unlock the scooter for an active or overdue store pickup booking.

Success: `Result<Booking>`

Common errors: same as lock.

### 6.8 Return Store Booking

> **Path:** `/booking/{bookingId}/return`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Return the store pickup scooter and compute settlement.

Parameters: none

Success: `Result<BookingSettlementResult>`

Sprint 4 behavior:

1. The booking moves to `AWAITING_PAYMENT`.
2. `payment` in `BookingSettlementResult` is usually `null`.
3. After return, call `POST /payment`.

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "booking": {
            "id": 10,
            "rentalType": "STORE_PICKUP",
            "status": "AWAITING_PAYMENT",
            "storeId": 1,
            "scooterId": 3,
            "pickupTime": "2026-05-20T10:03:00",
            "returnTime": "2026-05-20T14:12:00",
            "totalCost": 15.00,
            "overdueCost": 0.00
        },
        "payment": null
    }
}
```

Common errors:

1. `This booking must be returned through the store pickup flow`
2. `Booking has no picked scooter`
3. `Only active or overdue bookings can be returned`
4. `Scooter not found`
5. `Store not found`
6. `Pricing plan HOUR_1 is required for overdue settlement`

### 6.9 Start Scan Ride

> **Path:** `/booking/scan/start`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Start a scan ride using a scooter code from QR.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `scooterCode` | string | Yes | Scooter code |

Example:

```json
{
    "scooterCode": "SC201"
}
```

Success: `Result<Booking>`

Notes:

1. Booking becomes `IN_PROGRESS` immediately.
2. Billing uses `MINUTE_1`.
3. A user can have only one unfinished booking at a time.

Common errors:

1. `Scooter code is required`
2. `You already have an unfinished booking`
3. `Scooter not found`
4. `Scooter is not configured for scan ride`
5. `Scooter is not available`
6. `Pricing plan MINUTE_1 is required for scan ride`

### 6.10 Lock Scan Ride

> **Path:** `/booking/scan/{bookingId}/lock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Lock scooter during scan ride.

Success: `Result<Booking>`

### 6.11 Unlock Scan Ride

> **Path:** `/booking/scan/{bookingId}/unlock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Unlock scooter during scan ride.

Success: `Result<Booking>`

### 6.12 Return Scan Ride

> **Path:** `/booking/scan/{bookingId}/return`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Return a scan ride scooter anywhere on the map and compute settlement.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `longitude` | number | Yes | Return longitude |
| `latitude` | number | Yes | Return latitude |

Example:

```json
{
    "longitude": 103.985000,
    "latitude": 30.769000
}
```

Success: `Result<BookingSettlementResult>`

Sprint 4 behavior:

1. The booking moves to `AWAITING_PAYMENT`.
2. Per-minute billing is rounded up.
3. After return, call `POST /payment`.

Common errors:

1. `Only scan ride bookings can use scan return`
2. `Booking has no scooter`
3. `Only active or overdue bookings can be returned`
4. `Return coordinates are required`
5. `Return coordinates are invalid`
6. `Pricing plan MINUTE_1 is required for scan ride settlement`

### 6.13 Renew Booking

> **Path:** `/booking/renew`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Append a hire period to an in-progress or overdue store pickup booking.

Parameters: query string or `application/x-www-form-urlencoded`

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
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
3. Booking must have a picked scooter and must not be returned.
4. `newEnd = currentEnd + hiredPeriod`.
5. `totalCost = currentBaseCost + selectedPrice`.
6. If status was `OVERDUE`, renew restores `IN_PROGRESS`.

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

### 6.14 Modify Hire Period

> **Path:** `/booking/modify-period`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Switch an in-progress or overdue store pickup booking to a longer hire period.

Parameters: query string or `application/x-www-form-urlencoded`

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `bookingId` | number | Yes | Booking ID |
| `hiredPeriod` | string | Yes | New period, e.g. `DAY_1`, `WEEK_1` |

Example:

```shell
bookingId=10&hiredPeriod=DAY_1
```

Success: `Result<Booking>`

Rules:

1. Base validation is the same as `/booking/renew`.
2. `newEnd = booking.startTime + hiredPeriod`.
3. New end must be after the previous end.
4. `totalCost = selectedPrice`.

### 6.15 Disabled Legacy Booking Routes

These controller routes still exist, but the service layer returns:

```json
{
    "code": 1,
    "message": "Legacy direct scooter booking is no longer supported",
    "data": null
}
```

| Path | Method | Use Instead |
| ---- | ------ | ----------- |
| `/booking/status` | `POST` | Store or scan booking flow endpoints |
| `/booking/activate` | `POST` | `/booking/{bookingId}/pickup` or `/booking/scan/start` |
| `/booking/cancel` | `POST` | `/booking/{bookingId}/cancel` |
| `/booking/finish` | `POST` | `/booking/{bookingId}/return` or `/booking/scan/{bookingId}/return` |

## 7. Wallet and Payment APIs

### 7.1 Wallet Summary

> **Path:** `/wallet`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** Get wallet balance and bound card summaries.

Parameters: none

Success: `Result<WalletSummary>`

`WalletSummary`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `balance` | number | Wallet balance |
| `cards` | array | Bound card summaries |

`cards[]`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | number | Card ID |
| `bankName` | string | Bank name |
| `holderName` | string | Holder name |
| `maskedCardNumber` | string | Example: `**** **** **** 1234` |
| `cardLastFour` | string | Last four digits |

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

### 7.2 Bind Card

> **Path:** `/wallet/cards`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Bind a mock bank card. The server stores fingerprint, last four, and hashed PIN instead of the full PAN.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `bankName` | string | Yes | Bank name |
| `holderName` | string | Yes | Holder name |
| `cardNumber` | string | Yes | Card number; spaces and dashes allowed |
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

### 7.3 Recharge Wallet

> **Path:** `/wallet/recharge`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Recharge wallet after verifying a bound card PIN.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `cardId` | number | Yes | Bound card ID |
| `cardPassword` | string | Yes | Mock card PIN |
| `amount` | number | Yes | Recharge amount greater than zero |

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

### 7.4 Pay Booking

> **Path:** `/payment`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Pay an `AWAITING_PAYMENT` booking by card or wallet. Payment records discount fields.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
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

## 8. Feedback APIs

### 8.1 Submit Feedback Issue

> **Path:** `/feedback/issues`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Submit feedback or a fault report for the current user's booking.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `bookingId` | number | Yes | Current user's booking ID |
| `category` | string | Yes | `SCOOTER_FAULT`, `BOOKING`, `PAYMENT`, or `OTHER` |
| `content` | string | Yes | 5 to 500 characters |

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

1. Safety or fault keywords make `priority = HIGH` and `status = OPEN`.
2. Other issues default to `priority = LOW` and `status = RESOLVED`.

Common errors:

1. `Feedback request is missing`
2. `Unauthorized`
3. `Booking id is required`
4. `Booking not found`
5. `Not your booking`
6. `Invalid feedback category`
7. `Feedback content must be 5 to 500 characters`

### 8.2 My Feedback

> **Path:** `/feedback/issues/my`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** List current user's feedback issues, optionally filtered by booking.

Query parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `bookingId` | number | No | Filter to one booking |

Success: `Result<List<FeedbackIssue>>`

## 9. LLM Customer Service API

### 9.1 AI Support Chat

#### 9.1.1 Basic Info

> **Path:** `/fault-report/chat`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Single LLM customer service entry for general support, scooter fault reporting, and store booking assistance.

#### 9.1.2 Request Parameters

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `message` | string | Yes | Current user message |
| `history` | array | No | Recent conversation messages |

`history[]`:

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `role` | string | Yes | Usually `user` or `assistant` |
| `content` | string | Yes | Message content |

Request example:

```json
{
    "message": "I need to report scooter SC201. My booking ID is 10 and the brake feels loose.",
    "history": [
        {
            "role": "assistant",
            "content": "Hi, I can help with store reservations and scooter fault reports."
        }
    ]
}
```

#### 9.1.3 Response

Success: `Result<FaultReportChatResponse>`

`FaultReportChatResponse`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `reply` | string | Assistant text for the UI |
| `issue` | object | Present when a fault report has been submitted |
| `booking` | object | Present when a store booking has been created |

`issue`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `issueId` | number | Created feedback issue ID |
| `scooterCode` | string | Scooter code |
| `bookingId` | number | Related booking ID |
| `faultDescription` | string | Fault description |

`booking`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `bookingId` | number | Created booking ID |
| `storeName` | string | Pickup store name |
| `appointmentStart` | string | Start time in `yyyy-MM-dd HH:mm` |
| `hiredPeriod` | string | Hire period code |

General reply example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "reply": "I can help with store reservations and scooter fault reports. What would you like to do?",
        "issue": null,
        "booking": null
    }
}
```

Fault report submitted example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "reply": "Fault report submitted successfully. Issue ID: #5.",
        "issue": {
            "issueId": 5,
            "scooterCode": "SC201",
            "bookingId": 10,
            "faultDescription": "Brake feels loose"
        },
        "booking": null
    }
}
```

Booking created example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "reply": "Booking created successfully! Your booking ID is #18. Store: Xipu South Hub, Start: 2026-05-21 14:00, Duration: HOUR_4.",
        "issue": null,
        "booking": {
            "bookingId": 18,
            "storeName": "Xipu South Hub",
            "appointmentStart": "2026-05-21 14:00",
            "hiredPeriod": "HOUR_4"
        }
    }
}
```

#### 9.1.4 Behavior Rules

1. The endpoint is protected by JWT and works as the current logged-in user.
2. It can answer general customer service questions.
3. For fault reporting, it collects `scooterCode`, `bookingId`, and `faultDescription`, validates scooter and booking ownership, then creates a feedback issue through backend services.
4. For booking assistance, it collects natural-language start time, hire period, and store, validates store and inventory, then creates a store pickup booking through backend services.
5. If deterministic parsing cannot finish the task, the service calls the configured DashScope-compatible LLM.
6. If AI configuration is missing or times out, the endpoint returns a normal success response with a fallback `reply`; the client can continue with manual booking or feedback.
7. Responses must not expose JWTs, full card numbers, card passwords, or other payment secrets.

Common errors:

1. Missing or invalid JWT returns HTTP `401`.
2. `Message is required` when the request body itself is missing.
3. Blank `message` returns a helpful `reply` asking the user to type a message.

## 10. Admin APIs

### 10.1 Admin Login

> **Path:** `/admin/login`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** Login as a `MANAGER`; returns a JWT.

Parameters: query string or `application/x-www-form-urlencoded`

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `username` | string | Yes | Admin username |
| `password` | string | Yes | Password |

Success: `Result<String>`

Common errors:

1. `Invalid username or password`
2. `Not an admin user`
3. `User is disabled`

### 10.2 Admin Logout

> **Path:** `/admin/logout`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Invalidate current admin session.

Success: `Result<null>`

### 10.3 User List

> **Path:** `/admin/user/list`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** List users. Passwords are cleared to `null` in the response.

Success: `Result<List<User>>`

### 10.4 Admin Scooter List

> **Path:** `/admin/scooter/list`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** List the full scooter fleet, including store pickup and scan ride scooters.

Success: `Result<List<Scooter>>`

### 10.5 Resolve Scooter Location

> **Path:** `/admin/scooter/resolve-location`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Reverse geocode longitude and latitude to an address.

Query parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `longitude` | number | Yes | Longitude |
| `latitude` | number | Yes | Latitude |

Success: `Result<String>`

Common errors:

1. `Failed to resolve address from coordinates`

### 10.6 Add Scooter

> **Path:** `/admin/scooter/add`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Add a store pickup or scan ride scooter.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `scooterCode` | string | Yes | Unique scooter code |
| `rentalMode` | string | No | Default `STORE_PICKUP` |
| `storeId` | number | Conditional | Required for `STORE_PICKUP` |
| `status` | string | No | Default `AVAILABLE` |
| `lockStatus` | string | No | Default `LOCKED` |
| `location` | string | No | Location for `SCAN_RIDE` |
| `longitude` | number | Conditional | Required for `SCAN_RIDE` |
| `latitude` | number | Conditional | Required for `SCAN_RIDE` |

Store example:

```json
{
    "scooterCode": "SC301",
    "rentalMode": "STORE_PICKUP",
    "storeId": 1,
    "status": "AVAILABLE",
    "lockStatus": "LOCKED"
}
```

Scan example:

```json
{
    "scooterCode": "SC401",
    "rentalMode": "SCAN_RIDE",
    "status": "AVAILABLE",
    "lockStatus": "LOCKED",
    "location": "Xipu East Roadside",
    "longitude": 103.982120,
    "latitude": 30.767320
}
```

Success: `Result<null>`

Common errors:

1. `Failed to add scooter, code may already exist or rental mode, store, coordinates, or status is invalid`

### 10.7 Update Scooter

> **Path:** `/admin/scooter/update`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update a scooter by ID.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `id` | number | Yes | Scooter ID |
| `scooterCode` | string | No | Unique scooter code |
| `rentalMode` | string | No | `STORE_PICKUP` or `SCAN_RIDE` |
| `storeId` | number | Conditional | Store ID for `STORE_PICKUP` |
| `status` | string | No | Scooter status |
| `lockStatus` | string | No | Lock status |
| `location` | string | No | Location label |
| `longitude` | number | Conditional | Required for `SCAN_RIDE` |
| `latitude` | number | Conditional | Required for `SCAN_RIDE` |

Success: `Result<null>`

Common errors:

1. `Failed to update scooter, record not found, code duplicated, or rental mode, store, coordinates, or status is invalid`

### 10.8 Delete Scooter

> **Path:** `/admin/scooter/delete`
>
> **Method:** `DELETE`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Delete a scooter by ID.

Query parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `id` | number | Yes | Scooter ID |

Success: `Result<null>`

Common errors:

1. `Failed to delete scooter, record not found`

### 10.9 Admin Store APIs

#### 10.9.1 Store List

> **Path:** `/admin/stores`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** List all stores.

Success: `Result<List<Store>>`

#### 10.9.2 Store Detail

> **Path:** `/admin/stores/{id}`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Get one store by ID.

Success: `Result<Store>`

Common errors:

1. `Store not found`

#### 10.9.3 Create Store

> **Path:** `/admin/stores`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Create a store.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `name` | string | Yes | Store name |
| `address` | string | No | Optional address; may be reverse-geocoded |
| `longitude` | number | Yes | Longitude |
| `latitude` | number | Yes | Latitude |
| `status` | string | No | Default `ENABLED` |

Success: `Result<null>`

Common errors:

1. `Failed to resolve store address from coordinates`
2. `Failed to create store`

#### 10.9.4 Update Store

> **Path:** `/admin/stores/{id}`
>
> **Method:** `PUT`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update a store. Store scooter location snapshots are refreshed.

Body: `application/json`

Success: `Result<null>`

Common errors:

1. `Failed to resolve store address from coordinates`
2. `Failed to update store`

#### 10.9.5 Delete Store

> **Path:** `/admin/stores/{id}`
>
> **Method:** `DELETE`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Delete a store.

Success: `Result<null>`

Common errors:

1. `Failed to delete store`

### 10.10 Admin Pricing Plan APIs

#### 10.10.1 List Pricing Plans

> **Path:** `/admin/pricing-plans`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** List all pricing plans, including scan ride `MINUTE_*` plans.

Success: `Result<List<PricingPlan>>`

#### 10.10.2 Pricing Plan Detail

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Get one pricing plan by ID.

Success: `Result<PricingPlan>`

Common errors:

1. `Pricing plan not found`

#### 10.10.3 Create Pricing Plan

> **Path:** `/admin/pricing-plans`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Create a pricing plan.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `hirePeriod` | string | Yes | `MINUTE_*`, `HOUR_*`, `DAY_*`, `WEEK_*`, or `MONTH_*` |
| `price` | number | Yes | Must be greater than zero |

Example:

```json
{
    "hirePeriod": "MINUTE_1",
    "price": 1.00
}
```

Success: `Result<null>`

Common errors:

1. `Hire period cannot be blank`
2. `Hire period must use UNIT_NUMBER format like MINUTE_1, HOUR_2, DAY_3, WEEK_2, or MONTH_1`
3. `Price must be greater than 0`
4. `Hire period already exists; use a different hire period code`

#### 10.10.4 Update Pricing Plan

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `PUT`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update a pricing plan.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `hirePeriod` | string | No | New period code |
| `price` | number | No | Must be greater than zero |

Success: `Result<null>`

Common errors:

1. `Pricing plan not found`
2. `Price must be greater than 0`
3. `Update failed; hire period may duplicate another pricing plan`

#### 10.10.5 Delete Pricing Plan

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `DELETE`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Delete a pricing plan. Plans referenced by bookings cannot be deleted.

Success: `Result<null>`

Common errors:

1. `Pricing plan not found`
2. `Pricing plan is used by existing bookings and cannot be deleted`
3. `Delete failed`

### 10.11 Create Unregistered Customer Booking

> **Path:** `/admin/bookings/unregistered`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Staff creates a store reservation for a walk-in customer. Backend creates a guest user and sends confirmation email when mail is configured.

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `customerName` | string | Yes | Customer name |
| `customerEmail` | string | Yes | Confirmation email |
| `storeId` | number | Yes | Store ID |
| `appointmentStart` | string | Yes | ISO-8601 local date-time |
| `hiredPeriod` | string | Yes | Hire period code |

Example:

```json
{
    "customerName": "Guest Customer",
    "customerEmail": "guest@example.com",
    "storeId": 1,
    "appointmentStart": "2026-05-20T10:00:00",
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

### 10.12 Admin Feedback APIs

#### 10.12.1 List Feedback

> **Path:** `/admin/feedback/issues`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Filter feedback issues by priority, status, or keyword.

Query parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `priority` | string | No | `LOW` or `HIGH` |
| `status` | string | No | `OPEN`, `IN_PROGRESS`, or `RESOLVED` |
| `keyword` | string | No | Matches content or category |

Success: `Result<List<FeedbackIssue>>`

#### 10.12.2 High-Priority Feedback

> **Path:** `/admin/feedback/issues/high-priority`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** List all high-priority feedback issues.

Success: `Result<List<FeedbackIssue>>`

#### 10.12.3 Update Feedback

> **Path:** `/admin/feedback/issues/{id}`
>
> **Method:** `PUT`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update priority, status, or resolution note.

Path parameters:

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `id` | number | Yes | Feedback issue ID |

Body: `application/json`

| Field | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| `priority` | string | No | `LOW` or `HIGH` |
| `status` | string | No | `OPEN`, `IN_PROGRESS`, or `RESOLVED` |
| `resolutionNote` | string | No | Max 500 characters |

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

### 10.13 Admin Revenue APIs

#### 10.13.1 Weekly Revenue

> **Path:** `/admin/revenue/weekly`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Last 7 days revenue grouped by hire period.

Success: `Result<AdminWeeklyRevenueSummary>`

`AdminWeeklyRevenueSummary`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `windowStart` | string | Window start |
| `windowEnd` | string | Window end |
| `mostPopularHirePeriod` | string | Most popular hire period |
| `buckets` | array | Per-hire-period buckets |

`buckets[]`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `hirePeriod` | string | Hire period |
| `orderCount` | number | Order count |
| `totalRevenue` | number | Total revenue |

#### 10.13.2 Daily Revenue

> **Path:** `/admin/revenue/daily`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Successful payments grouped by calendar date for the last 7 days.

Success: `Result<AdminDailyRevenueSummary>`

`AdminDailyRevenueSummary`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `windowStartDate` | string | Start date, inclusive |
| `windowEndDate` | string | End date, inclusive |
| `buckets` | array | 7 daily buckets |
| `totalRevenue` | number | 7-day total revenue |
| `mostPopularRevenueDate` | string | Date with most orders; `null` if no orders |

`buckets[]`:

| Field | Type | Description |
| ----- | ---- | ----------- |
| `revenueDate` | string | Date |
| `orderCount` | number | Successful payment count |
| `totalRevenue` | number | Day total |

## 11. Database Scripts

### 11.1 New Database

For a new database, run:

| Path | Description |
| ---- | ----------- |
| `backend/src/main/resources/db/schema.sql` | Latest full schema, indexes, foreign keys, and seed data |

### 11.2 Migration Order for Existing Databases

Run incremental scripts only when the existing database is missing the related schema. Most `ALTER TABLE` statements should not be rerun blindly.

| Order | Path | Purpose |
| ----- | ---- | ------- |
| 1 | `backend/src/main/resources/db/scooter_location_migration.sql` | Add scooter longitude and latitude for old databases |
| 2 | `backend/src/main/resources/db/store_rental_phase1_migration.sql` | Migrate legacy direct rental to store pickup |
| 3 | `backend/src/main/resources/db/scan_ride_phase2_migration.sql` | Add scan ride and per-minute pricing |
| 4 | `backend/src/main/resources/db/unregistered_booking_migration.sql` | Add staff booking for unregistered customers |
| 5 | `backend/src/main/resources/db/feedback_issue_migration.sql` | Add feedback issue tables |
| 6 | `backend/src/main/resources/db/discount_phase_migration.sql` | Add customer type and payment discount columns |
| 7 | `backend/src/main/resources/db/concurrency_hardening_migration.sql` | Add concurrency indexes for booking and payment |
| 8 | `backend/src/main/resources/db/bank_card_security_migration.sql` | Add card fingerprint, larger hash fields, and duplicate binding guard |

Optional:

| Path | Description |
| ---- | ----------- |
| `backend/src/main/resources/db/scooter_xipu_location_migration.sql` | Refresh demo scooter coordinates near Xipu |
