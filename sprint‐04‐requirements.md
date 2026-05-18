# Sprint 4 Requirements

## 1. Sprint Goal

The backend goal of Sprint 4 is to complete the rental business flow around payment, wallet, discounts, customer service feedback, AI customer-service assistance, staff-created guest bookings, daily revenue statistics, and production-oriented health and migration support.

This document defines the backend scope of Sprint 4 only.

## 2. General Backend Requirements

### 2.1 Authentication

- Protected endpoints shall require `Authorization: <JWT>`.
- The following endpoints shall be available without JWT:
  - `/`
  - `/healthz`
  - `/user/register`
  - `/user/login`
  - `/admin/login`
  - `/scooter/list`
  - `/store/list`
  - `/store/{storeId}`
- All `/admin/**` endpoints shall require the current user role to be `MANAGER`.
- Non-admin access to admin endpoints shall return `"Forbidden: admin only"`.

### 2.2 Standard Response Shape

- Backend APIs shall continue to return the standard `Result<T>` structure.
- The response shall include:
  - `code`
  - `message`
  - `data`
- `code = 0` shall indicate success.
- `code = 1` shall indicate business failure.

### 2.3 Health Checks

- The backend shall provide a root health endpoint.
- The backend shall provide a `/healthz` health endpoint.
- Health endpoints shall be public and return a simple healthy status.

## 3. User Registration and Customer Types

### 3.1 Registration Fields

- User registration shall require:
  - `username`
  - `password`
  - `email`
- Registration shall optionally accept `customerType`.
- If `customerType` is omitted, the backend shall default it to `REGULAR`.

### 3.2 Email Validation

- The backend shall require a valid email address for registration.
- Invalid or missing email shall be rejected with a clear error message.
- The email shall support later order confirmation and customer communication features.

### 3.3 Customer Type

The backend shall support the following customer types:

- `REGULAR`
- `STUDENT`
- `SENIOR`

Invalid customer types shall be rejected.

## 4. Wallet and Bank Cards

### 4.1 Wallet Summary

- A logged-in user shall be able to query their wallet summary.
- The wallet summary shall include:
  - wallet balance
  - bound bank card summaries

### 4.2 Bank Card Summary

Each bound card summary shall include at least:

- card ID
- bank name
- holder name
- masked card number
- card last four digits

The backend shall not expose the full bank card number.

### 4.3 Bind Bank Card

- A logged-in user shall be able to bind a mock bank card.
- Binding a card shall require:
  - bank name
  - holder name
  - card number
  - card password
- Card numbers shall support 12 to 19 digits, with spaces or dashes allowed in input.
- The backend shall store the last four digits, a card fingerprint, and a BCrypt hash of the card PIN.
- The backend shall not store the full card number as plaintext.
- Duplicate card binding shall be rejected.

### 4.4 Recharge Wallet

- A logged-in user shall be able to recharge their wallet through a bound card.
- Recharge shall require:
  - card ID
  - card password
  - amount
- Recharge amount shall be greater than 0.
- The backend shall verify the bound card password before updating the wallet balance.
- If the card does not exist or the password is incorrect, recharge shall be rejected.

## 5. Payment and Discounts

### 5.1 Payment Method

- A logged-in user shall be able to pay an `AWAITING_PAYMENT` booking.
- Payment shall support:
  - `CARD`
  - `WALLET`
- Card payment shall require a bound card ID and card password.
- Wallet payment shall require sufficient wallet balance.

### 5.2 Payment Request Validation

- Payment shall require:
  - booking ID
  - payment method
- The backend shall reject payment when:
  - the user is not authenticated
  - the booking does not exist
  - the booking does not belong to the current user
  - the booking has not been returned
  - the booking is not awaiting payment
  - the booking has already been paid
  - the payment method is unsupported

### 5.3 Payment Record Fields

Payment records shall include the existing payment fields and the following Sprint 4 fields:

- original amount
- discount type
- discount rate
- discount amount
- final paid amount
- payment method
- card last four digits when paying by card
- transaction ID
- payment time

### 5.4 Discount Rules

The backend shall support the following discount types:

- `STUDENT`
- `SENIOR`
- `FREQUENT_USER`
- `NONE`

The payment system shall apply a discount when the current user or riding history satisfies the corresponding rule.

The following discount rules shall apply:

- `STUDENT` customers receive a 10% discount.
- `SENIOR` customers receive a 10% discount.
- Frequent users with at least 8 hours of paid ride time in the last 7 days receive a 10% discount.
- If no discount applies, `discountType` shall be `NONE`.

## 6. Payment Status After Return

### 6.1 Return Endpoint Behavior

From Sprint 4, return endpoints shall no longer create successful payments automatically.

The following return endpoints shall compute cost and set the booking to `AWAITING_PAYMENT`:

- `/booking/{bookingId}/return`
- `/booking/scan/{bookingId}/return`

### 6.2 Settlement Response

- Return endpoints shall continue to return a settlement result.
- The settlement result shall include the updated booking.
- The settlement result shall include `payment = null` until the user calls `/payment`.

### 6.3 Booking Status

The Sprint 4 booking status model shall include:

- `RESERVED`
- `IN_PROGRESS`
- `OVERDUE`
- `AWAITING_PAYMENT`
- `COMPLETED`
- `CANCELLED`
- `NO_SHOW_CANCELLED`

## 7. Renew and Modify Period

### 7.1 Renew Booking

- The backend shall re-enable booking renewal for in-store pickup bookings.
- Renewal shall apply only to `STORE_PICKUP` bookings.
- Renewal shall be allowed only when the booking status is `IN_PROGRESS` or `OVERDUE`.
- Renewal shall require:
  - booking ID
  - hire period to append
- The booking shall have a picked scooter and shall not already be returned.
- Renewal shall append the selected hire period to the current end time.
- Renewal shall add the selected period price to the current base cost.
- If the booking was `OVERDUE`, successful renewal shall restore the status to `IN_PROGRESS`.
- The backend shall verify store availability and inventory for the extended window.

### 7.2 Modify Hire Period

- The backend shall re-enable hire-period modification for in-store pickup bookings.
- Modification shall switch the booking to a longer hire period.
- Modification shall re-base the end time from the booking start time.
- The new end time shall be after the previous end time.
- The total cost shall be recalculated from the selected new period.
- The same ownership, status, scooter, and inventory validations used by renewal shall apply.

### 7.3 Disabled Legacy Routes

The following legacy direct rental routes shall remain disabled:

- `/booking/status`
- `/booking/activate`
- `/booking/cancel`
- `/booking/finish`

The following routes shall no longer be treated as disabled in Sprint 4:

- `/booking/renew`
- `/booking/modify-period`

## 8. Unregistered Customer Booking

### 8.1 Staff Booking for Walk-in Customer

- An administrator shall be able to create a store reservation for an unregistered customer.
- This capability shall be available through an admin-only endpoint.
- The request shall require:
  - customer name
  - customer email
  - store ID
  - appointment start time
  - hire period

### 8.2 Guest User Creation

- When staff create a booking for an unregistered customer, the backend shall create a guest user.
- Guest usernames shall be generated by the backend.
- The booking shall store customer name, customer email, and creator staff ID.

### 8.3 Confirmation Email

- The backend shall send a confirmation email for the unregistered customer booking.
- Invalid customer email shall be rejected.

### 8.4 Booking Validation

- The same store availability and inventory checks used by normal store pickup bookings shall apply.
- If store inventory is fully booked for the selected time, the request shall be rejected.

## 9. Feedback and Issue Reporting

### 9.1 Submit Feedback

- A logged-in user shall be able to submit feedback or issue reports for their own booking.
- Feedback submission shall require:
  - booking ID
  - category
  - content
- Feedback content shall be between 5 and 500 characters.
- The backend shall reject feedback for bookings not owned by the current user.

### 9.2 Feedback Categories

The backend shall support the following feedback categories:

- `SCOOTER_FAULT`
- `BOOKING`
- `PAYMENT`
- `OTHER`

Invalid categories shall be rejected.

### 9.3 Feedback Priority and Status

The backend shall support feedback priorities:

- `LOW`
- `HIGH`

The backend shall support feedback statuses:

- `OPEN`
- `IN_PROGRESS`
- `RESOLVED`

### 9.4 Automatic Priority Rules

- If feedback content matches safety or fault keywords, the backend shall set `priority = HIGH` and `status = OPEN`.
- Otherwise, feedback shall default to `priority = LOW` and `status = RESOLVED`.
- Keyword detection shall support both English and Chinese safety or fault terms.

### 9.5 My Feedback

- A logged-in user shall be able to list their own feedback.
- The list may be filtered by booking ID.

### 9.6 Admin Feedback Management

- The admin side shall support listing feedback issues with optional filters:
  - priority
  - status
  - keyword
- The admin side shall support listing all high-priority feedback.
- The admin side shall support updating feedback priority, status, and resolution note.
- Resolution note length shall not exceed 500 characters.

## 10. AI Customer Service Agent

### 10.1 Module Positioning

- The system shall provide an AI customer-service module integrated into the user-facing feedback page.
- The module shall be based on a large language model and exposed as the `FaultReport Agent`.
- The agent shall guide users through service workflows by natural-language conversation.
- The agent shall support both fault-reporting and store-booking assistance within the same customer-service entry point.

### 10.2 Intelligent Fault Report

- A logged-in user shall be able to describe scooter faults or service issues in natural language.
- The agent shall ask follow-up questions when required information is missing.
- The agent shall guide the user to produce a structured fault report.
- The structured report shall include at least:
  - related booking ID when available
  - feedback category
  - issue description
  - detected priority
- The agent shall reuse the existing feedback issue model where possible.
- Safety-related or scooter-fault content shall still follow the high-priority detection rules defined in the feedback module.

### 10.3 Intelligent Booking Assistant

- A logged-in user shall be able to request store pickup booking help through natural-language conversation.
- The agent shall guide the user to provide required booking information:
  - store
  - appointment start time
  - hire period
- The agent shall help users understand available store pickup options and required constraints.
- Before creating a booking, the backend shall validate store availability, appointment time, hire period, and inventory using the same rules as normal store pickup booking.
- The agent shall not bypass existing booking ownership, unfinished-booking, or inventory validation rules.

### 10.4 Conversation and Confirmation Rules

- The agent shall not submit a fault report or create a booking until the user has confirmed the final structured information.
- If the LLM output is ambiguous, incomplete, or invalid, the backend shall ask the user to clarify instead of performing a business operation.
- The backend shall return clear success or failure messages after agent-triggered actions.
- Agent-triggered actions shall be traceable to the current authenticated user.

### 10.5 LLM Safety and Fallback

- The system shall treat LLM output as advisory and validate all business data through backend rules.
- The agent shall not expose sensitive user data, payment credentials, JWT tokens, or bank card information.
- If the LLM service is unavailable, the feedback page shall still allow users to use the normal manual feedback and booking flows.

## 11. Daily Revenue Statistics

### 11.1 Statistical Scope

- The admin side shall support daily revenue statistics.
- Statistics shall cover the last 7 calendar days.
- Only successful payments shall be counted.
- Statistics shall be grouped by payment date, not by hire period.

### 11.2 Statistical Dimensions

The daily revenue summary shall include:

- window start date
- window end date
- seven daily buckets
- total revenue
- most popular revenue date

Each daily bucket shall include:

- revenue date
- order count
- total revenue

### 11.3 Empty-Data Handling

- The response shall include buckets for all 7 calendar days.
- Days without revenue shall be returned with zero values.
- If there is no revenue, the most popular revenue date may be `null`.

## 12. Database Migrations

### 12.1 Full Schema

- The backend shall provide a latest full schema script for new database setup.
- The full schema shall include current tables, indexes, foreign keys, and seed data.

### 12.2 Incremental Migration Order

- The backend shall provide incremental migration scripts for existing databases.
- Sprint 4 migrations shall include support for:
  - unregistered customer bookings
  - feedback issue tables
  - user customer type and payment discount columns
  - concurrency hardening for booking and payment
  - bank card security upgrades

### 12.3 Bank Card Security Migration

- The bank card security migration shall widen password hash fields for BCrypt.
- The migration shall add card fingerprint support.
- Legacy card data may be upgraded when the user next successfully verifies the card password.
- After upgrade, the backend shall clear legacy full card number storage.

## 13. Testing Requirements

Sprint 4 backend work shall include automated tests or baseline verification covering at least:

- registration with email and customer type
- wallet summary query
- bank card binding without storing full card number
- duplicate card binding rejection
- wallet recharge with card password verification
- payment by card
- payment by wallet
- insufficient wallet balance handling
- student and senior discount calculation
- frequent-user discount calculation
- return endpoints moving bookings to `AWAITING_PAYMENT`
- restored booking renewal
- restored hire-period modification
- staff-created unregistered customer bookings
- feedback submission and priority detection
- admin feedback filtering and update
- AI-guided fault report collection
- AI-guided store booking assistance
- agent confirmation before submitting business actions
- fallback behavior when the LLM service is unavailable
- daily revenue aggregation
- health check endpoints
- migration scripts for Sprint 4 schema changes

## 14. Sprint 4 Backend Delivery Outcome

The Sprint 4 backend delivery shall satisfy the following:

- the system supports secure wallet and bound-card operations
- the system separates return settlement from final payment
- the payment system supports card, wallet, and discount-aware payment records
- the booking flow supports restored renewal and hire-period modification for store pickup rentals
- staff can create reservations for unregistered customers
- users can submit feedback and admins can triage issues
- users can use an AI customer-service agent to complete guided fault reporting and store booking preparation
- admins can view daily revenue statistics for the last 7 calendar days
- health endpoints and migration scripts support deployment and upgrade workflows
