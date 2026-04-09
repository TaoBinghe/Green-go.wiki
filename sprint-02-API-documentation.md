# Scooter Rental System API Documentation - sprint-2.0

> Notes:
>
> 1. This document only covers APIs that were added or expanded in Sprint 2 and that currently exist in the backend code.
> 2. For Sprint 1 APIs, continue to refer to `sprint‐01‐后端接口文档.md` and `sprint‐01‐API-documentation.md`.
> 3. Except for `/scooter/list`, `/user/register`, `/user/login`, and `/admin/login`, endpoints require a JWT in the `Authorization` header.
> 4. All `/admin/**` endpoints additionally require the current user's role to be `MANAGER`, otherwise the server returns `"Forbidden: admin only"`.

## 1. Scooter APIs

### 1.1 List Scooters

#### 1.1.1 Basic Info

> **Path:** `/scooter/list`
>
> **Method:** `GET`
>
> **Description:** Get the list of scooters, including status, location name, and coordinates.

#### 1.1.2 Request Parameters

None

#### 1.1.3 Response

Content-Type: `application/json`

| Name            | Type   | Required | Description |
| --------------- | ------ | -------- | ----------- |
| code            | number | Yes      | Status: 0 success, 1 failure |
| message         | string | No       | Message |
| data            | array  | No       | Scooter list |
| \|-id           | number | No       | Scooter ID |
| \|-scooterCode  | string | No       | Scooter code |
| \|-status       | string | No       | `AVAILABLE` / `UNAVAILABLE` |
| \|-location     | string | No       | Location name |
| \|-longitude    | number | No       | Longitude |
| \|-latitude     | number | No       | Latitude |
| \|-createdAt    | string | No       | Created at |
| \|-updatedAt    | string | No       | Updated at |

Response example:

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "scooterCode": "SC001",
            "status": "AVAILABLE",
            "location": "Campus North Gate",
            "longitude": 113.323912,
            "latitude": 23.097891,
            "createdAt": "2025-03-01T09:00:00",
            "updatedAt": "2025-03-01T09:00:00"
        }
    ]
}
```

## 2. Booking APIs

### 2.1 Modify Hire Period of a Pending Booking

#### 2.1.1 Basic Info

> **Path:** `/booking/modify-period`
>
> **Method:** `POST`
>
> **Description:** Modify the hire period of the current user's `PENDING` booking. The backend updates the end time, pricing plan, and total cost.

#### 2.1.2 Request Parameters

Content-Type: query string

| Parameter   | Description | Type   | Required | Remarks |
| ----------- | ----------- | ------ | -------- | ------- |
| bookingId   | Booking ID  | number | Yes      |         |
| hiredPeriod | Hire period | string | Yes      | `HOUR_1` / `HOUR_4` / `DAY_1` / `WEEK_1` |

Request example:

```shell
bookingId=1&hiredPeriod=DAY_1
```

#### 2.1.3 Response

Content-Type: `application/json`

| Name             | Type   | Required | Description |
| ---------------- | ------ | -------- | ----------- |
| code             | number | Yes      | Status: 0 success, 1 failure |
| message          | string | No       | Message |
| data             | object | No       | Updated booking |
| \|-id            | number | No       | Booking ID |
| \|-userId        | number | No       | User ID |
| \|-scooterId     | number | No       | Scooter ID |
| \|-pricingPlanId | number | No       | Pricing plan ID |
| \|-startTime     | string | No       | Start time |
| \|-endTime       | string | No       | End time |
| \|-totalCost     | number | No       | Total cost |
| \|-status        | string | No       | Booking status |
| \|-createdAt     | string | No       | Created at |
| \|-updatedAt     | string | No       | Updated at |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 1,
        "userId": 5,
        "scooterId": 2,
        "pricingPlanId": 3,
        "startTime": "2025-03-01T10:00:00",
        "endTime": "2025-03-02T10:00:00",
        "totalCost": 30.00,
        "status": "PENDING",
        "createdAt": "2025-03-01T10:00:00",
        "updatedAt": "2025-03-01T10:05:00"
    }
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Only pending bookings can change hire period",
    "data": null
}
```

### 2.2 Cancel a Pending Booking

#### 2.2.1 Basic Info

> **Path:** `/booking/cancel`
>
> **Method:** `POST`
>
> **Description:** Cancel the current user's `PENDING` booking and release the associated scooter.

#### 2.2.2 Request Parameters

Content-Type: query string

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| bookingId | Booking ID  | number | Yes      |         |

Request example:

```shell
bookingId=1
```

#### 2.2.3 Response

Content-Type: `application/json`

The response structure is the same as Section 2.1, with `data` being the cancelled booking.

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 1,
        "userId": 5,
        "scooterId": 2,
        "pricingPlanId": 1,
        "startTime": "2025-03-01T10:00:00",
        "endTime": "2025-03-01T11:00:00",
        "totalCost": 15.00,
        "status": "CANCELLED",
        "createdAt": "2025-03-01T10:00:00",
        "updatedAt": "2025-03-01T10:08:00"
    }
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Only pending bookings can be cancelled",
    "data": null
}
```

### 2.3 Renew an Active Booking

#### 2.3.1 Basic Info

> **Path:** `/booking/renew`
>
> **Method:** `POST`
>
> **Description:** Renew the current user's `ACTIVE` booking. The backend validates extended-period availability and updates the end time and total cost.

#### 2.3.2 Request Parameters

Content-Type: query string

| Parameter   | Description         | Type   | Required | Remarks |
| ----------- | ------------------- | ------ | -------- | ------- |
| bookingId   | Booking ID          | number | Yes      |         |
| hiredPeriod | Renewal hire period | string | Yes      | `HOUR_1` / `HOUR_4` / `DAY_1` / `WEEK_1` |

Request example:

```shell
bookingId=1&hiredPeriod=HOUR_4
```

#### 2.3.3 Response

Content-Type: `application/json`

The response structure is the same as Section 2.1, with `data` being the renewed booking.

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 1,
        "userId": 5,
        "scooterId": 2,
        "pricingPlanId": 2,
        "startTime": "2025-03-01T10:00:00",
        "endTime": "2025-03-01T18:00:00",
        "totalCost": 60.00,
        "status": "ACTIVE",
        "createdAt": "2025-03-01T10:00:00",
        "updatedAt": "2025-03-01T14:00:00"
    }
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Scooter is not available for the extended period",
    "data": null
}
```

### 2.4 Finish a Booking

#### 2.4.1 Basic Info

> **Path:** `/booking/finish`
>
> **Method:** `POST`
>
> **Description:** Finish the current user's `ACTIVE` booking. The backend processes payment and returns both the updated booking and the payment record.

#### 2.4.2 Request Parameters

Content-Type: query string

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| bookingId | Booking ID  | number | Yes      |         |

Request example:

```shell
bookingId=1
```

#### 2.4.3 Response

Content-Type: `application/json`

| Name                  | Type   | Required | Description |
| --------------------- | ------ | -------- | ----------- |
| code                  | number | Yes      | Status: 0 success, 1 failure |
| message               | string | No       | Message |
| data                  | object | No       | Finish result |
| \|-booking            | object | No       | Updated booking |
| \|-payment            | object | No       | Payment record |
| \|-\|-id              | number | No       | Primary ID |
| \|-\|-bookingId       | number | No       | Booking ID |
| \|-\|-userId          | number | No       | User ID |
| \|-\|-amount          | number | No       | Paid amount |
| \|-\|-status          | string | No       | Payment status |
| \|-\|-cardLastFour    | string | No       | Simulated last four digits; currently may be `null` |
| \|-\|-transactionId   | string | No       | Transaction ID |
| \|-\|-paymentTime     | string | No       | Payment time |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "booking": {
            "id": 1,
            "userId": 5,
            "scooterId": 2,
            "pricingPlanId": 2,
            "startTime": "2025-03-01T10:00:00",
            "endTime": "2025-03-01T16:35:10",
            "totalCost": 45.00,
            "status": "COMPLETED",
            "createdAt": "2025-03-01T10:00:00",
            "updatedAt": "2025-03-01T16:35:10"
        },
        "payment": {
            "id": 8,
            "bookingId": 1,
            "userId": 5,
            "amount": 45.00,
            "status": "SUCCESS",
            "cardLastFour": null,
            "transactionId": "TXN-1234567890ABCDEF",
            "paymentTime": "2025-03-01T16:35:10"
        }
    }
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Booking status must be ACTIVE",
    "data": null
}
```

### 2.5 Legacy: Switch Booking Status

#### 2.5.1 Basic Info

> **Path:** `/booking/status`
>
> **Method:** `POST`
>
> **Description:** Legacy compatibility endpoint used by the existing order-detail page. It switches a booking between `PENDING` and `ACTIVE`. The frontend value `ACTIVATED` is normalized to `ACTIVE` by the backend.

#### 2.5.2 Request Parameters

Content-Type: query string

| Parameter | Description   | Type   | Required | Remarks |
| --------- | ------------- | ------ | -------- | ------- |
| bookingId | Booking ID    | number | Yes      |         |
| status    | Target status | string | Yes      | `PENDING` / `ACTIVATED` / `ACTIVE` |

Request example:

```shell
bookingId=1&status=ACTIVATED
```

#### 2.5.3 Response

Content-Type: `application/json`

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Only active bookings can be switched back to pending",
    "data": null
}
```

## 3. Admin Scooter Support API

### 3.1 Resolve Location from Coordinates

#### 3.1.1 Basic Info

> **Path:** `/admin/scooter/resolve-location`
>
> **Method:** `GET`
>
> **Description:** Resolve a location name from longitude and latitude. Admin only.

#### 3.1.2 Request Parameters

Content-Type: query string

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| longitude | Longitude   | number | Yes      | `BigDecimal` |
| latitude  | Latitude    | number | Yes      | `BigDecimal` |

Request example:

```shell
longitude=113.323912&latitude=23.097891
```

#### 3.1.3 Response

Content-Type: `application/json`

| Name    | Type   | Required | Description |
| ------- | ------ | -------- | ----------- |
| code    | number | Yes      | Status: 0 success, 1 failure |
| message | string | No       | Message |
| data    | string | No       | Resolved location string |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": "Campus North Gate"
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Failed to resolve address from coordinates",
    "data": null
}
```

## 4. Admin Pricing Plan APIs

### 4.1 List Pricing Plans

#### 4.1.1 Basic Info

> **Path:** `/admin/pricing-plans`
>
> **Method:** `GET`
>
> **Description:** Get all pricing plans. Admin only.

#### 4.1.2 Request Parameters

None

#### 4.1.3 Response

Content-Type: `application/json`

| Name          | Type   | Required | Description |
| ------------- | ------ | -------- | ----------- |
| code          | number | Yes      | Status: 0 success, 1 failure |
| message       | string | No       | Message |
| data          | array  | No       | Pricing plan list |
| \|-id         | number | No       | Plan ID |
| \|-hirePeriod | string | No       | `HOUR_1` / `HOUR_4` / `DAY_1` / `WEEK_1` |
| \|-price      | number | No       | Price |
| \|-updatedAt  | string | No       | Updated at |

Response example:

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "hirePeriod": "HOUR_1",
            "price": 15.00,
            "updatedAt": "2025-03-01T00:00:00"
        }
    ]
}
```

### 4.2 Get a Pricing Plan by ID

#### 4.2.1 Basic Info

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `GET`
>
> **Description:** Get a pricing plan by ID. Admin only.

#### 4.2.2 Request Parameters

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| id        | Plan ID     | number | Yes      | Path variable |

#### 4.2.3 Response

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 2,
        "hirePeriod": "HOUR_4",
        "price": 45.00,
        "updatedAt": "2025-03-01T00:00:00"
    }
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Pricing plan not found",
    "data": null
}
```

### 4.3 Create a Pricing Plan

#### 4.3.1 Basic Info

> **Path:** `/admin/pricing-plans`
>
> **Method:** `POST`
>
> **Description:** Create a new pricing plan. Admin only.

#### 4.3.2 Request Parameters

Content-Type: `application/json`

| Parameter  | Description | Type   | Required | Remarks |
| ---------- | ----------- | ------ | -------- | ------- |
| hirePeriod | Hire period | string | Yes      | `HOUR_1` / `HOUR_4` / `DAY_1` / `WEEK_1` |
| price      | Price       | number | Yes      | Must be greater than 0 |

Request example:

```json
{
    "hirePeriod": "DAY_1",
    "price": 30.00
}
```

#### 4.3.3 Response

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Hire period already exists; use a different hire period code",
    "data": null
}
```

### 4.4 Update a Pricing Plan

#### 4.4.1 Basic Info

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `PUT`
>
> **Description:** Update the specified pricing plan. Admin only.

#### 4.4.2 Request Parameters

Content-Type: `application/json`

Path variable:

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| id        | Plan ID     | number | Yes      |         |

Body parameters:

| Parameter  | Description | Type   | Required | Remarks |
| ---------- | ----------- | ------ | -------- | ------- |
| hirePeriod | Hire period | string | No       | If present, uniqueness is checked |
| price      | Price       | number | No       | If present, must be greater than 0 |

Request example:

```json
{
    "hirePeriod": "WEEK_1",
    "price": 120.00
}
```

#### 4.4.3 Response

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Update failed; hire period may duplicate another pricing plan",
    "data": null
}
```

### 4.5 Delete a Pricing Plan

#### 4.5.1 Basic Info

> **Path:** `/admin/pricing-plans/{id}`
>
> **Method:** `DELETE`
>
> **Description:** Delete the specified pricing plan. Admin only. If the plan has already been used by a booking, deletion is rejected.

#### 4.5.2 Request Parameters

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| id        | Plan ID     | number | Yes      | Path variable |

#### 4.5.3 Response

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Pricing plan is used by existing bookings and cannot be deleted",
    "data": null
}
```

## 5. Admin Revenue API

### 5.1 Weekly Revenue Summary

#### 5.1.1 Basic Info

> **Path:** `/admin/revenue/weekly`
>
> **Method:** `GET`
>
> **Description:** Get weekly revenue statistics. Admin only. The result is grouped by hire period and includes the most popular hire period.

#### 5.1.2 Request Parameters

None

#### 5.1.3 Response

Content-Type: `application/json`

| Name                     | Type   | Required | Description |
| ------------------------ | ------ | -------- | ----------- |
| code                     | number | Yes      | Status: 0 success, 1 failure |
| message                  | string | No       | Message |
| data                     | object | No       | Weekly revenue summary |
| \|-windowStart           | string | No       | Window start time |
| \|-windowEnd             | string | No       | Window end time |
| \|-mostPopularHirePeriod | string | No       | Most popular hire period; may be `null` when no data exists |
| \|-buckets               | array  | No       | Per-period summary list |
| \|-\|-hirePeriod         | string | No       | `HOUR_1` / `HOUR_4` / `DAY_1` / `WEEK_1` |
| \|-\|-orderCount         | number | No       | Order count |
| \|-\|-totalRevenue       | number | No       | Total revenue |

Response example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "windowStart": "2025-03-01T12:00:00",
        "windowEnd": "2025-03-08T12:00:00",
        "mostPopularHirePeriod": "HOUR_4",
        "buckets": [
            {
                "hirePeriod": "HOUR_1",
                "orderCount": 2,
                "totalRevenue": 30.00
            },
            {
                "hirePeriod": "HOUR_4",
                "orderCount": 3,
                "totalRevenue": 135.00
            },
            {
                "hirePeriod": "DAY_1",
                "orderCount": 1,
                "totalRevenue": 30.00
            },
            {
                "hirePeriod": "WEEK_1",
                "orderCount": 0,
                "totalRevenue": 0.00
            }
        ]
    }
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```
