# Sprint 3 Requirements

## 1. Sprint Goal

The backend goal of Sprint 3 is to replace the legacy direct scooter rental flow with a richer rental model that supports store pickup reservations, scan-to-ride scooters, scooter lock control, route guidance, store inventory management, and upgraded administrator operations.

This document defines the backend scope of Sprint 3 only.

## 2. General Backend Contract

### 2.1 Authentication

- The following public endpoints shall not require JWT authentication:
  - `/user/register`
  - `/user/login`
  - `/admin/login`
  - `/scooter/list`
  - `/store/list`
  - `/store/{storeId}`
- All other endpoints shall require a valid JWT in the `Authorization` header.
- All `/admin/**` endpoints shall additionally require the current user role to be `MANAGER`.
- When a non-admin accesses an admin endpoint, the backend shall return `"Forbidden: admin only"`.

### 2.2 Standard Response Shape

- All endpoints shall return the common `Result<T>` structure.
- The response shall include:
  - `code`
  - `message`
  - `data`
- `code = 0` shall mean success.
- `code = 1` shall mean business failure.

### 2.3 Core Business Enums

The backend shall support two rental types:

- `STORE_PICKUP`
- `SCAN_RIDE`

The backend shall support the following booking statuses:

- `RESERVED`
- `IN_PROGRESS`
- `OVERDUE`
- `COMPLETED`
- `CANCELLED`
- `NO_SHOW_CANCELLED`

The backend shall support the following scooter statuses:

- `AVAILABLE`
- `IN_USE`
- `MAINTENANCE`
- `DISABLED`

The backend shall support the following scooter lock statuses:

- `LOCKED`
- `UNLOCKED`

## 3. User and Session Management

### 3.1 User Registration and Login

- The system shall continue to support regular user registration.
- A user shall be able to log in and receive a JWT token.
- Login shall reject invalid credentials and disabled users.

### 3.2 Logout

- A logged-in user shall be able to log out of the current session.
- Logout shall require authentication.

### 3.3 User Booking List

- A user shall be able to query their own booking list.
- The list shall include both store pickup bookings and scan ride bookings.
- Bookings shall be returned in descending order of creation time.

## 4. Map and Store Discovery

### 4.1 Map Scooter List

- The system shall provide a public scooter list for map display.
- The map scooter list shall include only scooters that satisfy:
  - `rentalMode = SCAN_RIDE`
  - `status = AVAILABLE`
- Each scooter record shall include map coordinates and lock status.

### 4.2 Walking Route to Scooter

- A logged-in user shall be able to request a walking route from the user's current location to a selected scan ride scooter.
- Route calculation shall require:
  - scooter ID
  - user longitude
  - user latitude
- The route result shall include distance, duration, route mode, and polyline points.
- The backend shall reject route requests for unavailable scooters or non-scan-ride scooters.
- If the map route service is not configured, the backend shall return a clear business error.

### 4.3 Store List

- The system shall provide a public list of enabled stores.
- Store list responses shall include inventory information.
- If `appointmentStart` and `hiredPeriod` are provided, the backend shall calculate bookable inventory for the requested appointment window.
- `appointmentStart` and `hiredPeriod` shall be provided together or omitted together.
- Appointment start time shall be in the future and no more than 30 days ahead.

### 4.4 Store Detail

- The system shall provide public store detail by store ID.
- Store detail shall include store information and inventory data.
- If the store does not exist, the backend shall return a clear error message.

## 5. Store Pickup Booking

### 5.1 Appointment Pricing Plans

- A logged-in user shall be able to query pricing plans for scheduled store pickup booking.
- Customer-facing appointment plans shall exclude `MINUTE_*` scan ride plans.
- Typical appointment plans shall include:
  - `HOUR_1`
  - `HOUR_4`
  - `DAY_1`
  - `WEEK_1`

### 5.2 Create Store Booking

- A logged-in user shall be able to create an in-store pickup reservation.
- Store booking creation shall require:
  - store ID
  - appointment start time
  - hire period
- The system shall reject booking creation when:
  - the store is missing or unavailable
  - the appointment start is invalid
  - the pricing plan is missing
  - the user already has an unfinished booking
  - store inventory is not available for the selected time
- A successful reservation shall create a `STORE_PICKUP` booking.

### 5.3 Cancel Reservation

- A user shall be able to cancel their own store pickup reservation before pickup.
- Only `STORE_PICKUP` bookings in `RESERVED` status shall be cancelable.
- The backend shall reject cancellation for other users' bookings or invalid statuses.

### 5.4 Pickup Scooter List

- After a reservation is active, the user shall be able to list scooters available for pickup at the booked store.
- Only the owner of the booking shall be able to list pickup scooters.
- Only `STORE_PICKUP` bookings in `RESERVED` status shall support pickup-scooter listing.

### 5.5 Pickup at Store

- A user shall be able to bind a store scooter to a reservation and start the ride.
- Pickup shall require a selected scooter ID.
- The selected scooter shall belong to the booking store.
- The selected scooter shall be available for pickup.
- Pickup shall be allowed only within the valid pickup window.
- After pickup, the booking shall move into the in-progress riding flow.

### 5.6 Lock and Unlock Store Booking

- A user shall be able to lock or unlock the scooter of their own in-progress store booking.
- Lock control shall be allowed only for active or overdue bookings.
- A booking without a picked scooter shall not support lock control.

### 5.7 Return and Settlement for Store Booking

- A user shall be able to return the scooter for a store pickup booking.
- Return shall be allowed only for active or overdue store pickup bookings.
- The backend shall calculate the final cost and overdue surcharge if applicable.
- Overdue surcharge shall be charged hourly using the `HOUR_1` pricing plan and rounded up.
- The backend shall return both the settled booking and the generated payment record.

## 6. Scan Ride

### 6.1 Start Scan Ride

- A logged-in user shall be able to start a scan ride using a scooter code from a QR code.
- The backend shall create a `SCAN_RIDE` booking and move it to `IN_PROGRESS` immediately.
- Scan rides shall use per-minute billing with the `MINUTE_1` pricing plan.
- A user shall have at most one unfinished booking at a time.
- The backend shall reject scan start when the scooter does not exist, is not configured for scan ride, is unavailable, or the `MINUTE_1` plan is missing.

### 6.2 Lock and Unlock Scan Ride

- A user shall be able to temporarily lock or unlock the scooter during a scan ride.
- Dedicated scan ride lock and unlock endpoints shall be provided.
- Lock control shall follow the same ownership and status validation as the store booking flow.

### 6.3 Return and Settlement for Scan Ride

- A user shall be able to return a scan ride scooter anywhere on the map.
- Scan return shall require valid return coordinates.
- The backend shall calculate per-minute billing, rounded up by minute.
- The backend shall update the scooter location to the return coordinates.
- The backend shall return both the settled booking and the generated payment record.

## 7. Standalone Payment

### 7.1 Pay Booking

- The backend shall keep a standalone payment endpoint for bookings that have been returned but not yet paid.
- Payment shall require a valid booking ID.
- The backend shall reject payment when:
  - the booking does not exist
  - the booking does not belong to the current user
  - the booking has not been returned
  - the booking has already been paid

### 7.2 Main Settlement Rule

- In the Sprint 3 main flows, store return and scan return shall already trigger payment creation.
- The standalone payment endpoint shall remain available for compatibility and fallback cases.

## 8. Admin Capabilities

### 8.1 Admin Session

- The admin side shall support admin login and logout.
- Admin endpoints shall require role `MANAGER`.

### 8.2 User Management

- The admin side shall support querying the user list.
- User list responses shall not expose password values.

### 8.3 Scooter Fleet Management

- The admin side shall support listing the full scooter fleet.
- The admin side shall support adding, updating, and deleting scooters.
- Scooters may be configured as either:
  - `STORE_PICKUP`
  - `SCAN_RIDE`
- Store pickup scooters shall be bound to a valid store.
- Scan ride scooters shall require valid coordinates.
- The backend shall prevent unsafe updates while a scooter has an active ride.
- The backend shall prevent deletion of in-use scooters or scooters with unfinished bookings.

### 8.4 Store Management

- The admin side shall support store CRUD:
  - list stores
  - get one store
  - create store
  - update store
  - delete store
- Store creation and update shall support name, address, coordinates, and status.
- If address is omitted, the backend may resolve the store address from coordinates.
- Updating a store shall refresh location snapshots for related store scooters.
- Stores with scooters or unfinished bookings shall not be deleted.

### 8.5 Pricing Plan Management

- The admin side shall support pricing-plan CRUD.
- Pricing plans shall support period codes such as:
  - `MINUTE_*`
  - `HOUR_*`
  - `DAY_*`
  - `WEEK_*`
  - `MONTH_*`
- A pricing plan price shall be greater than 0.
- Hire period codes shall be unique and follow the expected unit-number format.
- Pricing plans already referenced by bookings shall not be deleted.

### 8.6 Weekly Revenue Statistics

- The admin side shall support weekly revenue statistics for the last 7 days.
- Statistics shall be grouped by hire period.
- The response shall include:
  - window start
  - window end
  - per-period buckets
  - most popular hire period

## 9. Database Scripts and Legacy Compatibility

### 9.1 Database Setup

- The backend shall provide a latest full schema script for new databases.
- The backend shall provide migration scripts for existing databases.
- Migration scripts shall support moving from the legacy direct rental model to the store pickup and scan ride model.

### 9.2 Disabled Legacy Endpoints

The following legacy direct-rental endpoints shall remain routed but disabled at the service layer:

- `/booking/status`
- `/booking/activate`
- `/booking/modify-period`
- `/booking/cancel`
- `/booking/renew`
- `/booking/finish`

When these endpoints are called, the backend shall return a clear message indicating that legacy direct scooter booking is no longer supported.

## 10. Testing Requirements

Sprint 3 backend work shall include automated tests or baseline verification covering at least:

- public map scooter listing
- walking route validation
- store list and store inventory calculation
- store pickup booking creation
- reservation cancellation
- pickup scooter listing
- store pickup and return settlement
- scan ride start, lock, unlock, and return
- per-minute scan ride billing
- standalone payment validation
- admin scooter management for store and scan scooters
- admin store management
- pricing-plan validation for `MINUTE_*` and appointment plans
- weekly revenue aggregation
- disabled legacy endpoint responses

## 11. Sprint 3 Backend Delivery Outcome

The Sprint 3 backend delivery shall satisfy the following:

- the system supports both store pickup and scan ride rental models
- the system provides public map scooter and store discovery capabilities
- the system supports pickup, lock, unlock, return, and settlement flows
- the admin side can manage stores, scooters, pricing plans, users, and revenue statistics
- the legacy direct rental endpoints are clearly disabled
- database scripts support both new setup and migration from older schemas
