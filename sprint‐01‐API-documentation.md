# Scooter Rental System API Documentation - sprint-1.0

## 1. User APIs

### 1.1 Register

#### 1.1.1 Basic Info

> **Path:** /user/register
>
> **Method:** POST
>
> **Description:** Register a new user.



#### 1.1.2 Request Parameters

Content-Type: x-www-form-urlencoded

| Parameter | Description | Type   | Required | Remarks              |
| --------- | ----------- | ------ | -------- | -------------------- |
| username  | Username    | string | Yes      | 5–16 non-whitespace characters |
| password  | Password    | string | Yes      | 5–16 non-whitespace characters |

Request example:

```shell
username=zhangsan&password=123456
```



#### 1.1.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message | string | No       |         | Message                        |         |
| data    | object | No       |         | Response payload               |         |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example (username exists):

```json
{
    "code": 1,
    "message": "Username already exists",
    "data": null
}
```



### 1.2 Login

#### 1.2.1 Basic Info

> **Path:** /user/login
>
> **Method:** POST
>
> **Description:** User login; returns a JWT token.

#### 1.2.2 Request Parameters

Content-Type: x-www-form-urlencoded

| Parameter | Description | Type   | Required | Remarks              |
| --------- | ----------- | ------ | -------- | -------------------- |
| username  | Username    | string | Yes      | 5–16 non-whitespace characters |
| password  | Password    | string | Yes      | 5–16 non-whitespace characters |

Request example:

```shell
username=zhangsan&password=123456
```



#### 1.2.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure  |         |
| message | string | No       |         | Message                        |         |
| data    | string | Yes      |         | JWT token                      |         |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Failure example:

```json
{
    "code": 1,
    "message": "Invalid username or password",
    "data": null
}
```



#### 1.2.4 Notes

> After successful login, the client must send the JWT in the **Authorization** header for protected endpoints.
>
> If the user is not logged in or the token is invalid, the server may return 401 or a response with code 1.



### 1.3 Get Current User's Orders

#### 1.3.1 Basic Info

> **Path:** /user/my-orders
>
> **Method:** GET
>
> **Description:** Get the list of bookings/orders for the current user (JWT required).

#### 1.3.2 Request Parameters

None (user identity is taken from JWT).

#### 1.3.3 Response

Content-Type: application/json

| Name             | Type   | Required | Default | Description                    | Other   |
| ---------------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code             | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message          | string | No       |         | Message                        |         |
| data             | array  | No       |         | List of bookings               |         |
| \|-id            | number | No       |         | Booking ID                     |         |
| \|-userId        | number | No       |         | User ID                        |         |
| \|-scooterId     | number | No       |         | Scooter ID                     |         |
| \|-pricingPlanId | number | No       |         | Pricing plan ID                |         |
| \|-startTime     | string | No       |         | Start time                     |         |
| \|-endTime       | string | No       |         | End time                       |         |
| \|-totalCost     | number | No       |         | Total cost                     |         |
| \|-status        | string | No       |         | PENDING/ACTIVE/COMPLETED/CANCELLED |      |
| \|-createdAt     | string | No       |         | Created at                     |         |
| \|-updatedAt     | string | No       |         | Updated at                     |         |

Response example:

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "userId": 5,
            "scooterId": 2,
            "pricingPlanId": 1,
            "startTime": "2025-02-27T10:00:00",
            "endTime": "2025-02-27T11:00:00",
            "totalCost": 15.00,
            "status": "PENDING",
            "createdAt": "2025-02-27T09:30:00",
            "updatedAt": "2025-02-27T09:30:00"
        }
    ]
}
```



## 2. Booking APIs

### 2.1 List Pricing Plans

#### 2.1.1 Basic Info

> **Path:** /booking
>
> **Method:** GET
>
> **Description:** Get all available pricing plans (hire period and price).



#### 2.1.2 Request Parameters

None

#### 2.1.3 Response

Content-Type: application/json

| Name          | Type   | Required | Default | Description                    | Other   |
| ------------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code          | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message       | string | No       |         | Message                        |         |
| data          | array  | No       |         | List of pricing plans          |         |
| \|-id         | number | No       |         | Plan ID                        |         |
| \|-hirePeriod | string | No       |         | HOUR_1 / HOUR_4 / DAY_1 / WEEK_1 |       |
| \|-price      | number | No       |         | Price                          |         |
| \|-updatedAt   | string | No       |         | Updated at                     |         |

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
            "updatedAt": "2025-02-01T00:00:00"
        },
        {
            "id": 2,
            "hirePeriod": "HOUR_4",
            "price": 45.00,
            "updatedAt": "2025-02-01T00:00:00"
        }
    ]
}
```



### 2.2 Create Booking

#### 2.2.1 Basic Info

> **Path:** /booking
>
> **Method:** POST
>
> **Description:** Create a booking for a scooter and hire period (login required; send JWT).

#### 2.2.2 Request Parameters

Content-Type: query string

| Parameter   | Description   | Type   | Required | Remarks                          |
| ----------- | -------------- | ------ | -------- | -------------------------------- |
| scooterId   | Scooter ID     | number | Yes      |                                  |
| hiredPeriod | Hire period    | string | Yes      | HOUR_1 / HOUR_4 / DAY_1 / WEEK_1 |

Request example:

```shell
scooterId=1&hiredPeriod=HOUR_1
```



#### 2.2.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message | string | No       |         | Message                        |         |
| data    | object | No       |         | Response payload               |         |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example (scooter not available):

```json
{
    "code": 1,
    "message": "Scooter is not available for the requested period",
    "data": null
}
```



### 2.3 Activate Booking

#### 2.3.1 Basic Info

> **Path:** /booking/activate
>
> **Method:** POST
>
> **Description:** Activate a booking after user confirmation so the order becomes active.

#### 2.3.2 Request Parameters

Content-Type: query string

| Parameter  | Description | Type   | Required | Remarks |
| ---------- | ----------- | ------ | -------- | ------- |
| bookingId  | Booking ID  | number | Yes      |         |

Request example:

```shell
bookingId=1
```



#### 2.3.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure  |         |
| message | string | No       |         | Message                        |         |
| data    | object | No       |         | Response payload               |         |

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
    "message": "Cannot activate this booking",
    "data": null
}
```



## 3. Payment APIs

### 3.1 Pay (Simulated)

#### 3.1.1 Basic Info

> **Path:** /payment
>
> **Method:** POST
>
> **Description:** Simulate payment for a booking (login required; send JWT).

#### 3.1.2 Request Parameters

Content-Type: query string

| Parameter  | Description | Type   | Required | Remarks |
| ---------- | ----------- | ------ | -------- | ------- |
| bookingId  | Booking ID  | number | Yes      |         |

Request example:

```shell
bookingId=1
```



#### 3.1.3 Response

Content-Type: application/json

| Name             | Type   | Required | Default | Description                    | Other   |
| ---------------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code             | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message          | string | No       |         | Message                        |         |
| data             | object | No       |         | Payment record                 |         |
| \|-id            | number | No       |         | Payment ID                     |         |
| \|-bookingId     | number | No       |         | Booking ID                     |         |
| \|-userId        | number | No       |         | User ID                        |         |
| \|-amount        | number | No       |         | Amount                         |         |
| \|-status        | string | No       |         | SUCCESS / FAILED               |         |
| \|-cardLastFour   | string | No       |         | Last 4 digits (simulated)      |         |
| \|-transactionId | string | No       |         | Transaction ID (simulated)    |         |
| \|-paymentTime   | string | No       |         | Payment time                   |         |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 1,
        "bookingId": 1,
        "userId": 5,
        "amount": 15.00,
        "status": "SUCCESS",
        "cardLastFour": "1234",
        "transactionId": "TXN20250227001",
        "paymentTime": "2025-02-27T10:05:00"
    }
}
```



## 4. Admin APIs

### 4.1 Admin Login

#### 4.1.1 Basic Info

> **Path:** /admin/login
>
> **Method:** POST
>
> **Description:** Manager (MANAGER) login; validates role and enabled status; returns JWT.

#### 4.1.2 Request Parameters

Content-Type: x-www-form-urlencoded

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| username  | Username    | string | Yes      |         |
| password  | Password    | string | Yes      |         |

Request example:

```shell
username=admin&password=123456
```



#### 4.1.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message | string | No       |         | Message                        |         |
| data    | string | No       |         | JWT token                      |         |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Failure examples: "Invalid username or password", "Not an admin user", "User is disabled".

#### 4.1.4 Notes

> For scooter add/update/delete, the **Authorization** header must contain the admin JWT with role MANAGER; otherwise the server returns "Forbidden: admin only".



### 4.2 Add Scooter

#### 4.2.1 Basic Info

> **Path:** /admin/scooter/add
>
> **Method:** POST
>
> **Description:** Add a new scooter (admin only; send admin JWT).

#### 4.2.2 Request Parameters

Content-Type: application/json

| Parameter    | Description   | Type   | Required | Remarks                   |
| ------------ | ------------- | ------ | -------- | ------------------------- |
| scooterCode  | Scooter code  | string | Yes      | Business-unique, e.g. SC001 |
| status       | Status        | string | No       | AVAILABLE / UNAVAILABLE   |
| location     | Location      | string | No       | For map display           |

Request example:

```json
{
    "scooterCode": "SC001",
    "status": "AVAILABLE",
    "location": "Parking Lot A"
}
```



#### 4.2.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message | string | No       |         | Message                        |         |
| data    | object | No       |         | Response payload               |         |

Success example:

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

Failure example (code exists):

```json
{
    "code": 1,
    "message": "Failed to add scooter, code may already exist",
    "data": null
}
```



### 4.3 Update Scooter

#### 4.3.1 Basic Info

> **Path:** /admin/scooter/update
>
> **Method:** POST
>
> **Description:** Update a scooter by ID (admin only).

#### 4.3.2 Request Parameters

Content-Type: application/json

| Parameter    | Description   | Type   | Required | Remarks                   |
| ------------ | ------------- | ------ | -------- | ------------------------- |
| id           | Scooter ID    | number | Yes      |                           |
| scooterCode  | Scooter code  | string | No       | Business-unique           |
| status       | Status        | string | No       | AVAILABLE / UNAVAILABLE   |
| location     | Location      | string | No       |                           |

Request example:

```json
{
    "id": 1,
    "scooterCode": "SC001",
    "status": "UNAVAILABLE",
    "location": "Maintenance B"
}
```



#### 4.3.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message | string | No       |         | Message                        |         |
| data    | object | No       |         | Response payload               |         |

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
    "message": "Failed to update scooter, record not found or code duplicated",
    "data": null
}
```



### 4.4 Delete Scooter

#### 4.4.1 Basic Info

> **Path:** /admin/scooter/delete
>
> **Method:** DELETE
>
> **Description:** Delete a scooter by ID (admin only).

#### 4.4.2 Request Parameters

Content-Type: query string

| Parameter | Description | Type   | Required | Remarks |
| --------- | ----------- | ------ | -------- | ------- |
| id        | Scooter ID  | number | Yes      |         |

Request example:

```shell
id=1
```



#### 4.4.3 Response

Content-Type: application/json

| Name    | Type   | Required | Default | Description                    | Other   |
| ------- | ------ | -------- | ------- | ------------------------------ | ------- |
| code    | number | Yes      |         | Status: 0 success, 1 failure   |         |
| message | string | No       |         | Message                        |         |
| data    | object | No       |         | Response payload               |         |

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
    "message": "Failed to delete scooter, record not found",
    "data": null
}
```

Or "Forbidden: admin only" when called by a non-admin.
