# Scooter Rental System API Documentation - sprint-3.0

> Notes:
>
> 1. This document describes the latest backend APIs actually available under `backend/`; **this document is authoritative**.
> 2. It covers both customer-facing and admin APIs; it is **not** limited to Sprint 3 deltas.
> 3. Endpoints whose routes still exist but are **disabled at the service layer** are omitted from the main body and documented separately at the end.

## 1. General

### 1.1 Authentication

1. The following endpoints are **JWT-exempt** by default:
   - `/user/register`
   - `/user/login`
   - `/admin/login`
   - `/scooter/list`
   - `/store/list`
   - `/store/{storeId}`
2. All other endpoints require the request header `Authorization: <JWT>` by default.
3. All `/admin/**` endpoints require JWT **and** the current user role `MANAGER`; otherwise the API returns:

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```

### 1.2 Standard response shape

All endpoints return `Result<T>`:

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| code | number | Yes | `0` success, `1` failure |
| message | string | Yes | `Success` by default on success; error text on failure |
| data | any | No | Business payload |

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

### 1.3 Business enums

#### 1.3.1 Booking rental type

| Value | Description |
| --- | --- |
| `STORE_PICKUP` | In-store scheduled pickup |
| `SCAN_RIDE` | Scan-to-ride on map free-floating scooters |

#### 1.3.2 Booking status

| Value | Description |
| --- | --- |
| `RESERVED` | Reserved; awaiting in-store pickup |
| `IN_PROGRESS` | In progress |
| `OVERDUE` | Overdue, scooter not yet returned |
| `COMPLETED` | Completed and paid |
| `CANCELLED` | Cancelled |
| `NO_SHOW_CANCELLED` | Auto-cancelled when pickup deadline passed without pickup |

#### 1.3.3 Scooter status

| Value | Description |
| --- | --- |
| `AVAILABLE` | Available |
| `IN_USE` | In use |
| `MAINTENANCE` | Under maintenance |
| `DISABLED` | Disabled |

#### 1.3.4 Scooter lock status

| Value | Description |
| --- | --- |
| `LOCKED` | Locked |
| `UNLOCKED` | Unlocked |

#### 1.3.5 Store status

| Value | Description |
| --- | --- |
| `ENABLED` | Enabled |
| `DISABLED` | Disabled |

### 1.4 Core object fields

#### 1.4.1 Scooter

| Field | Type | Description |
| ---- | ---- | ----------- |
| id | number | Primary key |
| scooterCode | string | Business code |
| status | string | Scooter status |
| storeId | number | Store ID; `null` for scan scooters |
| rentalMode | string | `STORE_PICKUP` / `SCAN_RIDE` |
| lockStatus | string | `LOCKED` / `UNLOCKED` |
| location | string | Current location / label |
| longitude | number | Longitude (GCJ-02) |
| latitude | number | Latitude (GCJ-02) |
| createdAt | string | Created at |
| updatedAt | string | Updated at |
| storeName | string | Store name (common in admin / store-pickup contexts) |
| storeAddress | string | Store address (common in admin / store-pickup contexts) |

Notes:

1. `/scooter/list` currently returns **only map free-floating scooters**: `rentalMode = SCAN_RIDE` and `status = AVAILABLE`.
2. `/admin/scooter/list` returns the **full fleet** including store and scan scooters.

#### 1.4.2 Store

| Field | Type | Description |
| ---- | ---- | ----------- |
| id | number | Store ID |
| name | string | Store name |
| address | string | Address |
| longitude | number | Longitude (GCJ-02) |
| latitude | number | Latitude (GCJ-02) |
| status | string | `ENABLED` / `DISABLED` |
| createdAt | string | Created at |
| updatedAt | string | Updated at |
| totalInventory | number | Total leasable inventory (query response only) |
| currentAvailableInventory | number | Immediately available count (query response only) |
| bookableInventory | number | Bookable inventory for the given appointment window (query response only) |
| appointmentStart | string | Appointment start (query response only) |
| appointmentEnd | string | Appointment end (query response only) |

#### 1.4.3 PricingPlan

| Field | Type | Description |
| ---- | ---- | ----------- |
| id | number | Plan ID |
| hirePeriod | string | Code, e.g. `MINUTE_1`, `HOUR_1`, `DAY_1` |
| price | number | Price |
| updatedAt | string | Updated at |

Notes:

1. Customer `GET /booking` returns **appointment** plans only; it does **not** return `MINUTE_*`.
2. Admin pricing endpoints return **all** plans, including `MINUTE_*` used for scan rides.

#### 1.4.4 Booking

| Field | Type | Description |
| ---- | ---- | ----------- |
| id | number | Booking ID |
| userId | number | User ID |
| scooterId | number | Scooter ID |
| pricingPlanId | number | Pricing plan ID |
| storeId | number | Store ID; `null` for scan rides |
| rentalType | string | `STORE_PICKUP` / `SCAN_RIDE` |
| startTime | string | Appointment start or scan start |
| endTime | string | Planned appointment end, or actual end for scan |
| pickupDeadline | string | In-store pickup cutoff; usually `null` for scan |
| pickupTime | string | Actual pickup / ride start |
| returnTime | string | Actual return |
| pickupLocation | string | Pickup location snapshot |
| pickupLongitude | number | Pickup longitude |
| pickupLatitude | number | Pickup latitude |
| returnLocation | string | Return location snapshot |
| returnLongitude | number | Return longitude |
| returnLatitude | number | Return latitude |
| totalCost | number | Final total cost |
| overdueCost | number | Overdue surcharge |
| status | string | Booking status |
| createdAt | string | Created at |
| updatedAt | string | Updated at |
| storeName | string | Store name |
| storeAddress | string | Store address |
| storeLongitude | number | Store longitude |
| storeLatitude | number | Store latitude |
| scooterCode | string | Scooter code |
| scooterStatus | string | Scooter status |
| lockStatus | string | Lock status |
| hirePeriod | string | Pricing plan hire period code |

#### 1.4.5 Payment

| Field | Type | Description |
| ---- | ---- | ----------- |
| id | number | Payment record ID |
| bookingId | number | Booking ID |
| userId | number | User ID |
| amount | number | Amount |
| status | string | `SUCCESS` / `FAILED` |
| cardLastFour | string | Mock last four; often `null` today |
| transactionId | string | Mock transaction ID |
| paymentTime | string | Payment time |

#### 1.4.6 BookingSettlementResult

| Field | Type | Description |
| ---- | ---- | ----------- |
| booking | Booking | Booking after settlement |
| payment | Payment | Payment created in the same step |

#### 1.4.7 ScooterWalkingRoute

| Field | Type | Description |
| ---- | ---- | ----------- |
| scooterId | number | Target scooter ID |
| scooterCode | string | Target scooter code |
| fromLongitude | number | User longitude |
| fromLatitude | number | User latitude |
| toLongitude | number | Scooter longitude |
| toLatitude | number | Scooter latitude |
| distanceMeters | number | Walking distance in meters |
| durationSeconds | number | Walking duration in seconds |
| routeMode | string | Currently fixed `WALKING` |
| points | array | Polyline points |

`points` element:

| Field | Type | Description |
| ---- | ---- | ----------- |
| latitude | number | Latitude |
| longitude | number | Longitude |

#### 1.4.8 AdminWeeklyRevenueSummary

| Field | Type | Description |
| ---- | ---- | ----------- |
| windowStart | string | Window start |
| windowEnd | string | Window end |
| buckets | array | Per-hire-period buckets |
| mostPopularHirePeriod | string | Most popular hire period in last 7 days |

`buckets` element:

| Field | Type | Description |
| ---- | ---- | ----------- |
| hirePeriod | string | Hire period code |
| orderCount | number | Order count |
| totalRevenue | number | Total revenue |

## 2. User & auth

### 2.1 Register

> **Path:** `/user/register`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** Register a regular user.

Parameters: `QueryString` or `application/x-www-form-urlencoded`

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| username | string | Yes | Username |
| password | string | Yes | Password |

Example:

```shell
username=testuser&password=123456
```

Success: `Result<null>`

Common errors:

1. `Username already exists`

### 2.2 Login

> **Path:** `/user/login`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** Login; returns JWT.

Parameters: `QueryString` or `application/x-www-form-urlencoded`

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| username | string | Yes | Username |
| password | string | Yes | Password |

Success: `Result<String>` — `data` is the JWT.

Example:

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

### 2.3 Logout

> **Path:** `/user/logout`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Log out current session.

Parameters: none

Success: `Result<null>`

Common errors:

1. `Unauthorized`

### 2.4 My orders

> **Path:** `/user/my-orders`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** List current user bookings (store pickup + scan), newest first.

Parameters: none

Success: `Result<List<Booking>>`

## 3. Map & stores

### 3.1 Map scooter list

> **Path:** `/scooter/list`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** List map free-floating scooters available to scan.

Parameters: none

Success: `Result<List<Scooter>>`

Notes:

1. Only `SCAN_RIDE` + `AVAILABLE` scooters.
2. Use `longitude` / `latitude` for map pins.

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
            "latitude": 30.767320,
            "createdAt": "2026-04-15T10:00:00",
            "updatedAt": "2026-04-15T10:00:00"
        }
    ]
}
```

### 3.2 Walking route to scooter

> **Path:** `/scooter/route`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** Walking route from user location to target scooter.

Parameters: `QueryString`

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| scooterId | number | Yes | Scooter ID |
| fromLongitude | number | Yes | User longitude |
| fromLatitude | number | Yes | User latitude |

Success: `Result<ScooterWalkingRoute>`

Notes:

1. Only `SCAN_RIDE` + `AVAILABLE` scooters.
2. If AMap walking routing is not configured, a business error is returned.

Common errors:

1. `Scooter not found`
2. `Scooter is not available`
3. `Walking route is only available for scan ride scooters`
4. `Current location is invalid`
5. `AMap route service is not configured`

### 3.3 Store list

> **Path:** `/store/list`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** Enabled stores with inventory info.

Parameters: `QueryString`

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| appointmentStart | string | No | ISO-8601, e.g. `2026-04-20T10:00:00` |
| hiredPeriod | string | No | e.g. `HOUR_4`, `DAY_1` |

Notes:

1. `appointmentStart` and `hiredPeriod` must be provided **together** or **omitted together**.
2. Without a window, `bookableInventory = currentAvailableInventory`.
3. With a window, `bookableInventory` is bookable stock for that slot.

Success: `Result<List<Store>>`

Common errors:

1. `appointmentStart and hiredPeriod must be provided together`
2. `Appointment start must be in the future`
3. `Appointment start cannot be more than 30 days ahead`

### 3.4 Store detail

> **Path:** `/store/{storeId}`
>
> **Method:** `GET`
>
> **Auth:** No
>
> **Description:** Single store detail and inventory.

Path params:

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| storeId | number | Yes | Store ID |

Query params: same as `/store/list`

Success: `Result<Store>`

Common errors:

1. `Store not found`
2. `appointmentStart and hiredPeriod must be provided together`

## 4. Store pickup booking

### 4.1 Appointment pricing plans

> **Path:** `/booking`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** Pricing plans available for scheduled pickup booking.

Parameters: none

Success: `Result<List<PricingPlan>>`

Notes:

1. Appointment plans only; no `MINUTE_*`.
2. Typical codes: `HOUR_1`, `HOUR_4`, `DAY_1`, `WEEK_1`.

### 4.2 Create store booking

> **Path:** `/booking`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Create in-store pickup reservation.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| storeId | number | Yes | Store ID |
| appointmentStart | string | Yes | Start time |
| hiredPeriod | string | Yes | Hire period code (appointment-capable only) |

Example:

```json
{
    "storeId": 1,
    "appointmentStart": "2026-04-20T10:00:00",
    "hiredPeriod": "DAY_1"
}
```

Success: `Result<Booking>`

Common errors:

1. `Store is required`
2. `Appointment start is required`
3. `Appointment start must be in the future`
4. `Appointment start cannot be more than 30 days ahead`
5. `Pricing plan not found`
6. `You already have an unfinished booking`
7. `Store is not available`
8. `Store has no available inventory`
9. `Store inventory is fully booked for the selected time`

### 4.3 Cancel reservation

> **Path:** `/booking/{bookingId}/cancel`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Cancel a reservation before pickup.

Path:

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| bookingId | number | Yes | Booking ID |

Success: `Result<Booking>`

Common errors:

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can be cancelled`
4. `Only reserved bookings can be cancelled`

### 4.4 Pickup-scooter list

> **Path:** `/booking/{bookingId}/pickup-scooters`
>
> **Method:** `GET`
>
> **Auth:** Yes
>
> **Description:** After reservation is active, list scooters available for pickup at the store.

Path:

| Name | Type | Required | Description |
| -------- | -------- | -------- | ---- |
| bookingId | number | Yes | Booking ID |

Success: `Result<List<Scooter>>`

Common errors:

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can list pickup scooters`
4. `Only reserved bookings can list pickup scooters`

### 4.5 Pickup at store

> **Path:** `/booking/{bookingId}/pickup`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Bind a store scooter to the booking and start the ride.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| scooterId | number | Yes | Scooter to take |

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

### 4.6 Lock (store booking)

> **Path:** `/booking/{bookingId}/lock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Lock scooter for in-progress store booking.

Success: `Result<Booking>`

Common errors:

1. `Booking has no picked scooter`
2. `Only active or overdue bookings can change scooter lock status`
3. `Scooter not found`

### 4.7 Unlock (store booking)

> **Path:** `/booking/{bookingId}/unlock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Unlock scooter for in-progress store booking.

Success: `Result<Booking>`

Same errors as lock.

### 4.8 Return & settle (store booking)

> **Path:** `/booking/{bookingId}/return`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Return store booking scooter; backend creates payment in the same call.

Parameters: none

Success: `Result<BookingSettlementResult>`

Notes:

1. Internally triggers payment service.
2. Overdue: charged hourly with `HOUR_1`, rounded up.

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "booking": {
            "id": 10,
            "rentalType": "STORE_PICKUP",
            "status": "COMPLETED",
            "storeId": 1,
            "scooterId": 3,
            "pickupTime": "2026-04-20T10:03:00",
            "returnTime": "2026-04-20T14:12:00",
            "returnLocation": "Xipu Campus Library North Plaza",
            "totalCost": 15.00,
            "overdueCost": 0.00
        },
        "payment": {
            "id": 8,
            "bookingId": 10,
            "userId": 5,
            "amount": 15.00,
            "status": "SUCCESS",
            "transactionId": "TXN-1234567890ABCDEF",
            "paymentTime": "2026-04-20T14:12:00"
        }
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

## 5. Scan ride

### 5.1 Start scan ride

> **Path:** `/booking/scan/start`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Start scan ride from `scooterCode` in QR.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| scooterCode | string | Yes | Scooter code |

Example:

```json
{
    "scooterCode": "SC201"
}
```

Success: `Result<Booking>`

Notes:

1. Booking becomes `IN_PROGRESS` immediately.
2. Per-minute billing; plan `MINUTE_1`.
3. One unfinished booking per user at a time.

Common errors:

1. `Scooter code is required`
2. `You already have an unfinished booking`
3. `Scooter not found`
4. `Scooter is not configured for scan ride`
5. `Scooter is not available`
6. `Pricing plan MINUTE_1 is required for scan ride`

### 5.2 Lock (scan)

> **Path:** `/booking/scan/{bookingId}/lock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Temporary lock during scan ride.

Success: `Result<Booking>`

Same logic as `/booking/{bookingId}/lock`; dedicated route for scan.

### 5.3 Unlock (scan)

> **Path:** `/booking/scan/{bookingId}/unlock`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Unlock scan ride.

Success: `Result<Booking>`

### 5.4 Return & settle (scan)

> **Path:** `/booking/scan/{bookingId}/return`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Return anywhere on map; per-minute billing; payment created in same call.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| longitude | number | Yes | Return longitude |
| latitude | number | Yes | Return latitude |

Example:

```json
{
    "longitude": 103.985000,
    "latitude": 30.769000
}
```

Success: `Result<BookingSettlementResult>`

Notes:

1. No geofence; valid coordinates required.
2. Per-minute rounded up (61 seconds = 2 minutes).
3. Creates payment and moves scooter to return coords.

Common errors:

1. `Only scan ride bookings can use scan return`
2. `Booking has no scooter`
3. `Only active or overdue bookings can be returned`
4. `Return coordinates are required`
5. `Return coordinates are invalid`
6. `Pricing plan MINUTE_1 is required for scan ride settlement`

## 6. Standalone payment

### 6.1 Pay booking

> **Path:** `/payment`
>
> **Method:** `POST`
>
> **Auth:** Yes
>
> **Description:** Pay a booking that has been returned but not yet paid.

Parameters: `QueryString`

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| bookingId | number | Yes | Booking ID |

Notes:

1. Main flows: `/booking/{bookingId}/return` and `/booking/scan/{bookingId}/return` already auto-trigger payment (Sprint 3).
2. This endpoint remains as a standalone pay entry.

Success: `Result<Payment>`

Common errors:

1. `Booking not found`
2. `Not your booking`
3. `Booking must be returned before payment`
4. `Return the scooter before payment`
5. `Already paid for this booking`

## 7. Admin

### 7.1 Admin login

> **Path:** `/admin/login`
>
> **Method:** `POST`
>
> **Auth:** No
>
> **Description:** Admin login; returns JWT.

Parameters: `QueryString` or `application/x-www-form-urlencoded`

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| username | string | Yes | Admin username |
| password | string | Yes | Password |

Success: `Result<String>`

Common errors:

1. `Invalid username or password`
2. `Not an admin user`
3. `User is disabled`

### 7.2 Admin logout

> **Path:** `/admin/logout`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Log out admin session.

Success: `Result<null>`

### 7.3 User list

> **Path:** `/admin/user/list`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Admin user list.

Success: `Result<List<User>>`

Notes:

1. `password` is cleared to `null` for each user.

### 7.4 Admin scooter list

> **Path:** `/admin/scooter/list`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Full scooter fleet.

Success: `Result<List<Scooter>>`

### 7.5 Resolve location

> **Path:** `/admin/scooter/resolve-location`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Reverse geocode coordinates to address (admin scan-scooter entry).

Query:

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| longitude | number | Yes | Longitude |
| latitude | number | Yes | Latitude |

Success: `Result<String>`

Common errors:

1. `Failed to resolve address from coordinates`

### 7.6 Add scooter

> **Path:** `/admin/scooter/add`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Add store or scan scooter.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| scooterCode | string | Yes | Unique code |
| rentalMode | string | No | Default `STORE_PICKUP` |
| storeId | number | Conditional | Required for `STORE_PICKUP` |
| status | string | No | Default `AVAILABLE` |
| lockStatus | string | No | Default `LOCKED` |
| location | string | No | For `SCAN_RIDE` |
| longitude | number | Conditional | Required for `SCAN_RIDE` |
| latitude | number | Conditional | Required for `SCAN_RIDE` |

Notes:

1. `STORE_PICKUP` must bind to store; coords/location snap from store.
2. `SCAN_RIDE` needs no store but needs valid coordinates.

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

### 7.7 Update scooter

> **Path:** `/admin/scooter/update`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update scooter.

Body: `application/json`

Notes:

1. `id` required.
2. Cannot change store, rental mode, or coordinates while ride is active.
3. Switching to `STORE_PICKUP` requires a valid store.
4. Switching to `SCAN_RIDE` requires valid coordinates.

Success: `Result<null>`

Common errors:

1. `Failed to update scooter, record not found, code duplicated, or rental mode, store, coordinates, or status is invalid`

### 7.8 Delete scooter

> **Path:** `/admin/scooter/delete`
>
> **Method:** `DELETE`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Delete scooter.

Query:

| Name | Type | Required | Description |
| -------- | ---- | -------- | ---- |
| id | number | Yes | Scooter ID |

Notes:

1. Cannot delete in-use scooters.
2. Cannot delete scooters with unfinished bookings.

### 7.9 Store list (admin)

> **Path:** `/admin/stores`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Admin store list.

Success: `Result<List<Store>>`

### 7.10 Store detail (admin)

> **Path:** `/admin/stores/{id}`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Single store.

Success: `Result<Store>`

Common errors:

1. `Store not found`

### 7.11 Create store

> **Path:** `/admin/stores`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Create store.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| name | string | Yes | Name |
| address | string | No | Optional; may be reverse-geocoded if omitted |
| longitude | number | Yes | Longitude |
| latitude | number | Yes | Latitude |
| status | string | No | Default `ENABLED` |

Success: `Result<null>`

Common errors:

1. `Failed to resolve store address from coordinates`
2. `Failed to create store`

### 7.12 Update store

> **Path:** `/admin/stores/{id}`
>
> **Method:** `PUT`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update store; refreshes location snapshots for all store scooters.

Body: `application/json`

Success: `Result<null>`

Common errors:

1. `Failed to resolve store address from coordinates`
2. `Failed to update store`

### 7.13 Delete store

> **Path:** `/admin/stores/{id}`
>
> **Method:** `DELETE`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Delete store.

Notes:

1. Cannot delete if store still has scooters.
2. Cannot delete if store has unfinished bookings.

Success: `Result<null>`

Common errors:

1. `Failed to delete store`

### 7.14 Pricing plan list

> **Path:** `/admin/pricing-plans`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** All pricing plans.

Success: `Result<List<PricingPlan>>`

### 7.15 Pricing plan detail

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Single plan.

Success: `Result<PricingPlan>`

Common errors:

1. `Pricing plan not found`

### 7.16 Create pricing plan

> **Path:** `/admin/pricing-plans`
>
> **Method:** `POST`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Create plan.

Body: `application/json`

| Field | Type | Required | Description |
| ---- | ---- | -------- | ---- |
| hirePeriod | string | Yes | `MINUTE_*`, `HOUR_*`, `DAY_*`, `WEEK_*`, `MONTH_*` |
| price | number | Yes | Must be > 0 |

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

### 7.17 Update pricing plan

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `PUT`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Update plan.

Body: `application/json`

Success: `Result<null>`

Common errors:

1. `Pricing plan not found`
2. `Price must be greater than 0`
3. `Update failed; hire period may duplicate another pricing plan`

### 7.18 Delete pricing plan

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `DELETE`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Delete plan.

Notes:

1. Plans referenced by bookings cannot be deleted.

Success: `Result<null>`

Common errors:

1. `Pricing plan not found`
2. `Pricing plan is used by existing bookings and cannot be deleted`
3. `Delete failed`

### 7.19 Weekly revenue (7 days)

> **Path:** `/admin/revenue/weekly`
>
> **Method:** `GET`
>
> **Auth:** Yes, `MANAGER`
>
> **Description:** Last 7 days revenue aggregated by hire period.

Success: `Result<AdminWeeklyRevenueSummary>`

Example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "windowStart": "2026-04-08T15:00:00",
        "windowEnd": "2026-04-15T15:00:00",
        "mostPopularHirePeriod": "MINUTE_1",
        "buckets": [
            {
                "hirePeriod": "MINUTE_1",
                "orderCount": 24,
                "totalRevenue": 86.00
            },
            {
                "hirePeriod": "DAY_1",
                "orderCount": 6,
                "totalRevenue": 180.00
            }
        ]
    }
}
```

## 8. Database scripts & upgrades

### 8.1 New database

For a **new** database, run:

| Path | Description |
| -------- | ---- |
| `backend/src/main/resources/db/schema.sql` | Latest full schema + seed |

### 8.2 Upgrading existing DB

| Path | Description |
| -------- | ---- |
| `backend/src/main/resources/db/store_rental_phase1_migration.sql` | Migrate legacy “direct rental” to store pickup model |
| `backend/src/main/resources/db/scan_ride_phase2_migration.sql` | Add scan ride + per-minute billing on top of store model |
| `backend/src/main/resources/db/scooter_location_migration.sql` | Backfill scooter lat/lng columns on older DBs |
| `backend/src/main/resources/db/scooter_xipu_location_migration.sql` | Move demo scooters near Xipu campus |

Recommendations:

1. If DB is already on latest structure, maintain seed data via `schema.sql` only.
2. If store pickup exists but scan ride fields/data are missing, run `scan_ride_phase2_migration.sql`.
3. If still on legacy direct rental, run `store_rental_phase1_migration.sql` first, then `scan_ride_phase2_migration.sql` as needed.

## 9. Disabled legacy endpoints

These routes still exist in controllers but are **disabled at the service layer**; do **not** wire new frontends to them:

| Path | Method | Status | Description |
| -------- | -------- | -------- | ---- |
| `/booking/status` | `POST` | Disabled | Legacy direct-rental status |
| `/booking/activate` | `POST` | Disabled | Legacy activate |
| `/booking/modify-period` | `POST` | Disabled | Legacy modify period |
| `/booking/cancel` | `POST` | Disabled | Legacy cancel |
| `/booking/renew` | `POST` | Disabled | Legacy renew |
| `/booking/finish` | `POST` | Disabled | Legacy finish |

Typical response:

```json
{
    "code": 1,
    "message": "Legacy direct scooter booking is no longer supported",
    "data": null
}
```
