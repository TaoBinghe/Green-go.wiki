# Sprint 2 Requirements

## 1. Sprint Goal

The backend goal of Sprint 2 is to extend the Sprint 1 baseline of registration, login, booking creation, and simulated payment by adding booking lifecycle closure, scooter availability linkage, scooter location data support, and basic admin-side operational capabilities.

This document defines the backend scope of Sprint 2 only.

## 2. Booking Lifecycle Management

### 2.1 Booking States

The system shall support the following booking states:

- `PENDING`
- `ACTIVE`
- `COMPLETED`
- `CANCELLED`

Booking state shall be persisted in the backend and used for booking queries, validation, and business flow transitions.

### 2.2 Activate Booking

- A user shall be able to activate their own `PENDING` booking.
- After activation, the booking state shall become `ACTIVE`.
- If the user already has another open booking, the system shall reject activation and return a clear error message.

### 2.3 Cancel Booking

- A user shall be able to cancel their own `PENDING` booking.
- After cancellation, the booking state shall become `CANCELLED`.
- A booking in `ACTIVE` state shall not be cancelable directly.

### 2.4 Finish Booking

- A user shall be able to finish their own `ACTIVE` booking.
- Finishing a booking shall trigger simulated payment.
- After successful payment, the booking state shall become `COMPLETED`.
- The system shall record the actual finish time.
- The system shall return both the updated booking and the related payment record.

### 2.5 User Booking Query

- A user shall be able to query their own booking list.
- The list shall include both current and historical bookings.
- Bookings shall be returned in descending order of creation time.

### 2.6 Compatibility Status-Switch Endpoint

To support the existing client flow, the system shall provide a booking status-switch endpoint:

- It shall support switching between `PENDING` and `ACTIVE`
- The frontend value `ACTIVATED` shall be treated as `ACTIVE` by the backend
- Invalid status transitions shall be rejected

## 3. Modify Period and Renewal

### 3.1 Modify Hire Period for Pending Bookings

- A user shall be able to modify the hire period of their own `PENDING` booking.
- When the hire period is modified, the system shall recalculate:
  - `pricingPlanId`
  - `endTime`
  - `totalCost`
- Bookings not in `PENDING` state shall not be allowed to modify hire period.

### 3.2 Renew Active Bookings

- A user shall be able to renew their own `ACTIVE` booking.
- Renewal options shall continue to use the existing fixed hire periods:
  - `HOUR_1`
  - `HOUR_4`
  - `DAY_1`
  - `WEEK_1`
- On successful renewal, the system shall extend `endTime` from the original end time.
- On successful renewal, the system shall add the renewal charge to `totalCost`.

### 3.3 Renewal Availability Check

- Before confirming renewal, the system shall check whether the scooter remains available for the additional extension window.
- If another open booking for the same scooter conflicts with the extension period, the system shall reject the renewal and return a clear error message.

### 3.4 Payment Rule

- The Sprint 2 backend payment rule shall be “pay when finishing the booking”.
- Each booking shall have only one payment record.
- Renewal shall not create a second payment record, and the final amount shall be settled when the booking is finished.

## 4. Scooter State and Availability Linkage

### 4.1 Scooter State Model

The system shall use the following scooter states:

- `AVAILABLE`
- `UNAVAILABLE`

### 4.2 Booking-to-Scooter State Linkage

- Before creating a booking, the system must recheck whether the scooter is currently available.
- After booking creation, the scooter state shall become `UNAVAILABLE`.
- After cancelling a `PENDING` booking, the scooter state shall return to `AVAILABLE`.
- After finishing an `ACTIVE` booking and paying, the scooter state shall return to `AVAILABLE`.

### 4.3 Availability Validation

- If the scooter does not exist, booking creation shall be rejected.
- If the scooter is currently unavailable, booking creation shall be rejected.
- If the scooter is already occupied by another open booking, booking creation shall be rejected.

## 5. Scooter List and Location Data

### 5.1 Scooter List

The system shall provide scooter-list capability and return at least:

- scooter ID
- scooter code
- current status
- location name
- longitude
- latitude

### 5.2 Location Data Support

- The backend shall store both location names and coordinate data.
- The scooter list response shall be usable for both list presentation and map-style pages.

### 5.3 Admin Coordinate Resolution

- The admin side shall support resolving a location name from longitude and latitude.
- If coordinates cannot be resolved into a valid address, the system shall return a failure response.

## 6. Admin Capabilities

### 6.1 Admin Authentication

- The system shall support administrator login.
- Admin endpoints shall require the current user role to be `MANAGER`.
- When a non-admin accesses an admin endpoint, the system shall return `"Forbidden: admin only"`.

### 6.2 Scooter Management

The admin side shall support:

- listing scooters
- adding scooters
- updating scooters
- deleting scooters

The following constraints shall apply:

- scooter code must be unique
- coordinates must be valid
- add and update operations shall validate whether the coordinates can be resolved to a usable address

### 6.3 Pricing Plan Management

The admin side shall support pricing-plan CRUD:

- list all pricing plans
- get one pricing plan
- create a pricing plan
- update a pricing plan
- delete a pricing plan

The following constraints shall apply:

- hire period cannot be blank
- price must be greater than 0
- hire period must be unique
- a pricing plan already used by bookings cannot be deleted

## 7. Admin Weekly Revenue Statistics

### 7.1 Statistical Scope

The admin side shall support weekly revenue statistics.

The statistical rules shall be:

- only successful payment records are counted
- the last 7 days shall be calculated by payment time
- statistics shall be grouped by the fixed hire periods:
  - `HOUR_1`
  - `HOUR_4`
  - `DAY_1`
  - `WEEK_1`

### 7.2 Statistical Dimensions

Each hire-period bucket shall return at least:

- order count
- total revenue

The response shall also include:

- `windowStart`
- `windowEnd`
- `mostPopularHirePeriod`

### 7.3 Empty-Data Handling

- Even when a hire-period bucket has no data in the time window, the system shall still return that bucket with zero values.

## 8. Testing Requirements

Sprint 2 backend work shall include automated tests covering at least:

- booking activation
- booking cancellation
- hire-period modification
- booking renewal
- renewal conflict checking
- booking completion and payment linkage
- scooter coordinate and address handling
- weekly revenue aggregation logic

## 9. Sprint 2 Backend Delivery Outcome

The Sprint 2 backend delivery shall satisfy the following:

- the system provides a complete booking state flow
- the system supports pending-booking period modification and active-booking renewal
- the system supports scooter availability validation and scooter-state linkage
- the system provides scooter location data output
- the admin side provides scooter management, pricing-plan management, and weekly revenue statistics
- core backend flows are backed by baseline automated tests
