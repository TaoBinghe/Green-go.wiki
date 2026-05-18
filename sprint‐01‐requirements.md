# Sprint 1 Requirements

## 1. Sprint Goal

The backend goal of Sprint 1 is to establish the initial scooter rental system baseline, including user registration and login, user booking queries, pricing-plan listing, booking creation, booking activation, simulated payment, and basic administrator-side scooter management.

This document defines the backend scope of Sprint 1 only.

## 2. User Authentication

### 2.1 User Registration

- A visitor shall be able to register as a normal user.
- Registration shall require:
  - `username`
  - `password`
- The username and password shall follow the baseline validation rule of 5 to 16 non-whitespace characters.
- The system shall reject duplicate usernames and return a clear error message.

### 2.2 User Login

- A registered user shall be able to log in with username and password.
- On successful login, the backend shall return a JWT token.
- Protected user endpoints shall require the client to send the JWT in the `Authorization` header.
- Invalid username or password shall be rejected with a clear error message.

### 2.3 Authentication Failure Handling

- If a protected endpoint is called without a valid login token, the backend shall reject the request.
- The system may return either an unauthorized HTTP response or a standard business failure response.

## 3. User Booking Query

### 3.1 Current User Orders

- A logged-in user shall be able to query their own booking or order list.
- User identity shall be taken from the JWT rather than from request parameters.
- The response shall include booking records related to the current user only.

### 3.2 Booking Data Returned to User

Each booking record shall include at least:

- booking ID
- user ID
- scooter ID
- pricing plan ID
- start time
- end time
- total cost
- booking status
- created time
- updated time

### 3.3 Booking Status Values

The baseline booking model shall support the following status values:

- `PENDING`
- `ACTIVE`
- `COMPLETED`
- `CANCELLED`

## 4. Pricing Plan and Booking Creation

### 4.1 Pricing Plan List

- The backend shall provide an endpoint for users to query available pricing plans.
- Each pricing plan shall include:
  - plan ID
  - hire period
  - price
  - updated time

### 4.2 Supported Hire Periods

The baseline hire periods shall include:

- `HOUR_1`
- `HOUR_4`
- `DAY_1`
- `WEEK_1`

### 4.3 Create Booking

- A logged-in user shall be able to create a booking for a selected scooter and hire period.
- Booking creation shall require:
  - `scooterId`
  - `hiredPeriod`
- The backend shall calculate the booking period and total cost based on the selected pricing plan.
- If the selected scooter is not available for the requested period, booking creation shall be rejected.

## 5. Booking Activation

### 5.1 Activate Booking

- A user shall be able to activate a booking after user confirmation.
- Activation shall require a valid `bookingId`.
- After successful activation, the booking shall become active in the backend business flow.

### 5.2 Activation Validation

- The backend shall validate whether the booking can be activated.
- Invalid activation requests shall be rejected with a clear error message.

## 6. Payment

### 6.1 Simulated Payment

- A logged-in user shall be able to make a simulated payment for a booking.
- Payment shall require a valid `bookingId`.
- On successful payment, the backend shall create and return a payment record.

### 6.2 Payment Record

Each payment record shall include at least:

- payment ID
- booking ID
- user ID
- amount
- payment status
- simulated card last four digits
- simulated transaction ID
- payment time

### 6.3 Payment Status

The baseline payment status values shall include:

- `SUCCESS`
- `FAILED`

## 7. Admin Authentication

### 7.1 Admin Login

- A manager shall be able to log in through the admin login endpoint.
- Admin login shall validate:
  - username
  - password
  - user role
  - enabled status
- On successful admin login, the backend shall return a JWT token.

### 7.2 Admin Authorization

- Admin scooter-management endpoints shall require an admin JWT.
- The current user role shall be `MANAGER`.
- If a non-admin user calls an admin endpoint, the system shall reject the request with a clear forbidden message.

## 8. Admin Scooter Management

### 8.1 Add Scooter

- The admin side shall support adding a new scooter.
- Adding a scooter shall support:
  - scooter code
  - status
  - location
- The scooter code shall be business-unique.
- If the scooter code already exists, the operation shall fail with a clear error message.

### 8.2 Update Scooter

- The admin side shall support updating an existing scooter by ID.
- Updating a scooter shall support changes to:
  - scooter code
  - status
  - location
- If the scooter does not exist or the scooter code is duplicated, the operation shall fail.

### 8.3 Delete Scooter

- The admin side shall support deleting a scooter by ID.
- If the scooter record does not exist, deletion shall fail with a clear error message.

### 8.4 Scooter State Model

The baseline scooter state model shall support:

- `AVAILABLE`
- `UNAVAILABLE`

## 9. Standard Response Model

### 9.1 Response Shape

Backend APIs shall use a common response shape containing:

- `code`
- `message`
- `data`

### 9.2 Response Code Rule

- `code = 0` shall indicate success.
- `code = 1` shall indicate business failure.
- The `message` field shall describe the result or failure reason.

## 10. Testing Requirements

Sprint 1 backend work shall include automated or baseline verification covering at least:

- user registration
- duplicate username rejection
- user login and JWT return
- current-user booking query
- pricing-plan listing
- booking creation
- booking activation
- simulated payment creation
- admin login
- admin scooter add, update, and delete
- admin-only authorization checks

## 11. Sprint 1 Backend Delivery Outcome

The Sprint 1 backend delivery shall satisfy the following:

- the system provides a working user registration and login baseline
- the system protects user-specific and admin-specific endpoints with JWT authentication
- the system supports initial pricing-plan query and booking creation
- the system supports baseline booking activation and simulated payment
- the admin side supports basic scooter management
- all APIs return consistent success and failure response structures
