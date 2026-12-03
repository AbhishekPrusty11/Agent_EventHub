# Booking Management Test Scenarios

## Happy Path

### TC-001: Create a valid single-ticket booking
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: User is authenticated; the selected event has at least one available seat.  
**Steps**: 1. Open an event detail page. 2. Set quantity to 1. 3. Enter a valid name, email, and at least 10-digit phone. 4. Click **Confirm Booking**.  
**Expected Results**: Booking is confirmed, a unique confirmation card is displayed, and the booking reference is shown. Available seats decrease by 1.  
**Business Rule**: Quantity is 1–10; confirmed bookings reduce seat availability immediately.  
**Suggested Layer**: E2E

### TC-002: Create a valid multi-ticket booking
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: User is authenticated; selected event has enough seats.  
**Steps**: 1. Open an event detail page. 2. Select a quantity from 2–10. 3. Enter valid customer details. 4. Confirm the booking.  
**Expected Results**: Confirmation displays the selected quantity and total price; available seats decrease by the selected quantity.  
**Business Rule**: `totalPrice = event.price × quantity`; quantity may range from 1 to 10.  
**Suggested Layer**: E2E

### TC-003: View booking details after confirmation
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: The user has at least one confirmed booking.  
**Steps**: 1. Open **My Bookings**. 2. Click **View Details** for a booking.  
**Expected Results**: The `/bookings/:id` page shows booking reference, customer details, quantity, total price, status, and event details.  
**Business Rule**: A booking exposes both booking and event information.  
**Suggested Layer**: E2E

### TC-004: Navigate between confirmation and booking management
**Category**: Happy Path  
**Priority**: P1  
**Preconditions**: A booking was just confirmed.  
**Steps**: 1. On the confirmation card, use **View My Bookings**. 2. Open one listed booking.  
**Expected Results**: The user reaches the personal bookings list and can open the created booking.  
**Business Rule**: Confirmed bookings appear in the owning user's booking list.  
**Suggested Layer**: E2E

### TC-005: Cancel an individual booking
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: The user owns at least one booking.  
**Steps**: 1. Open the booking detail page. 2. Click the cancel/delete action.  
**Expected Results**: The booking is removed and the canceled quantity is restored to available seats.  
**Business Rule**: Booking deletion immediately frees seats.  
**Suggested Layer**: E2E

### TC-006: Clear all bookings
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: The user has at least two bookings.  
**Steps**: 1. Open **My Bookings**. 2. Click **Clear All Bookings** and accept any confirmation prompt.  
**Expected Results**: All personal bookings are removed and all reserved quantities are restored.  
**Business Rule**: Clear-all deletes every booking for the current user.  
**Suggested Layer**: E2E

## Business Rules

### TC-100: Verify booking reference format
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: An event has a known title and is available for booking.  
**Steps**: 1. Create a booking for that event. 2. Inspect the returned booking reference.  
**Expected Results**: Reference matches `[FIRST_LETTER]-[6_RANDOM_ALPHANUMERIC]`; the prefix equals the event title's first uppercase letter and suffix length is six.  
**Business Rule**: Booking reference uses the event title's first letter and is unique.  
**Suggested Layer**: API

### TC-101: Verify booking total price calculation
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: A numeric event price is known.  
**Steps**: 1. Book quantities 1, 4, and 10 on eligible events. 2. Compare displayed and API totals.  
**Expected Results**: Every `totalPrice` exactly equals event price multiplied by quantity.  
**Business Rule**: Price is per ticket and is calculated as `event.price × quantity`.  
**Suggested Layer**: API

### TC-102: Verify confirmed status
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: A valid booking exists.  
**Steps**: 1. Create a booking. 2. Inspect it in the UI and API.  
**Expected Results**: Booking status is always `confirmed`.  
**Business Rule**: The Booking model status has no other normal state.  
**Suggested Layer**: API

### TC-103: Refund eligibility for one ticket
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: A confirmed booking has quantity 1.  
**Steps**: 1. Open booking details. 2. Click **Check Refund Eligibility**. 3. Wait for the 4-second result.  
**Expected Results**: A spinner appears briefly, then "Single-ticket bookings qualify for a full refund" is displayed.  
**Business Rule**: Quantity 1 qualifies for a full refund in frontend logic.  
**Suggested Layer**: Component

### TC-104: Refund eligibility for multiple tickets
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: A confirmed booking has quantity greater than 1.  
**Steps**: 1. Open booking details. 2. Click **Check Refund Eligibility**. 3. Observe the 4-second transition.  
**Expected Results**: A spinner appears and the result says group bookings are non-refundable, including the actual ticket count.  
**Business Rule**: Quantity greater than 1 is a non-refundable group booking.  
**Suggested Layer**: Component

### TC-105: Static event availability remains fixed
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: A static seeded event is available.  
**Steps**: 1. Record its available seats. 2. Create a booking for the static event. 3. Re-read event and booking data.  
**Expected Results**: The static event's fixed availability field and server booking behavior follow static-event rules; no cross-user seat assignment is inferred.  
**Business Rule**: Static event availability is a fixed database field shared across users.  
**Suggested Layer**: API

### TC-106: Dynamic event availability is per user
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: Two authenticated users exist; a dynamic event belongs to one user and is visible to both as a static-like shared event.  
**Steps**: 1. User A creates a booking quantity. 2. Inspect User A's dynamic event availability. 3. Repeat with User B.  
**Expected Results**: Dynamic availability is computed as `totalSeats − sum(current user's booking quantities)`.  
**Business Rule**: Dynamic event seat availability is isolated by the current user's bookings.  
**Suggested Layer**: API

### TC-107: Repeated booking on the same dynamic event
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: The user has already booked a dynamic event and has sufficient remaining seats.  
**Steps**: 1. Return to the event. 2. Create a second booking for the same event.  
**Expected Results**: A second booking is allowed and availability decreases by the new quantity.  
**Business Rule**: Per-user availability allows repeated bookings on the same event for testing.  
**Suggested Layer**: E2E

### TC-108: Canceling restores exact seat quantity
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: A booking with quantity 7 exists.  
**Steps**: 1. Record available seats. 2. Cancel the booking. 3. Recheck available seats.  
**Expected Results**: Exactly 7 seats are restored.  
**Business Rule**: Cancellation immediately frees the booking quantity.  
**Suggested Layer**: API

### TC-109: Clear-all restores every seat quantity
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: The user owns multiple bookings with different quantities.  
**Steps**: 1. Record relevant seat counts. 2. Clear all bookings. 3. Recheck seat counts.  
**Expected Results**: Each canceled quantity is restored to its event's availability.  
**Business Rule**: Clear-all removes every personal booking and releases its seats.  
**Suggested Layer**: API

## Security

### TC-200: Unauthenticated booking list access is rejected
**Category**: Security  
**Priority**: P0  
**Preconditions**: No bearer token is present.  
**Steps**: 1. Call `GET /api/bookings`. 2. Navigate to `/bookings` without authentication.  
**Expected Results**: API returns 401 Unauthorized; UI redirects or shows authentication-required behavior.  
**Business Rule**: Booking endpoints require bearer authentication.  
**Suggested Layer**: API

### TC-201: Unauthenticated booking detail access is rejected
**Category**: Security  
**Priority**: P0  
**Preconditions**: A valid booking ID is known and no token is supplied.  
**Steps**: 1. Call `GET /api/bookings/:id`. 2. Navigate directly to `/bookings/:id`.  
**Expected Results**: API returns 401 Unauthorized; UI denies access.  
**Business Rule**: Booking detail access requires authentication.  
**Suggested Layer**: API

### TC-202: Unauthenticated booking creation is rejected
**Category**: Security  
**Priority**: P0  
**Preconditions**: Valid booking payload and no auth token.  
**Steps**: Call `POST /api/bookings` without a bearer token.  
**Expected Results**: API returns 401 Unauthorized and creates no booking or consumes seats.  
**Business Rule**: Booking creation requires authentication.  
**Suggested Layer**: API

### TC-203: Cross-user booking detail access is denied
**Category**: Security  
**Priority**: P0  
**Preconditions**: User A owns a booking; User B is authenticated.  
**Steps**: 1. Capture User A's booking ID. 2. Sign in as User B. 3. Call or open `/api/bookings/:id` and `/bookings/:id`.  
**Expected Results**: API returns 403 with "Access Denied"; UI does not expose booking or customer data.  
**Business Rule**: Cross-user access to bookings is forbidden.  
**Suggested Layer**: E2E

### TC-204: Cross-user booking cannot be canceled
**Category**: Security  
**Priority**: P0  
**Preconditions**: User A owns a booking; User B is authenticated.  
**Steps**: Attempt `DELETE /api/bookings/:userA_bookingId` as User B.  
**Expected Results**: API returns 403 and the booking remains active.  
**Business Rule**: A user may only manage bookings in their own sandbox.  
**Suggested Layer**: API

### TC-205: Booking lookup by reference remains isolated
**Category**: Security  
**Priority**: P1  
**Preconditions**: User A owns a known booking reference; User B is authenticated.  
**Steps**: Call `GET /api/bookings/ref/:ref` as User B.  
**Expected Results**: Booking data is denied or no data is returned in accordance with owner isolation.  
**Business Rule**: Each user sees only their own bookings.  
**Suggested Layer**: API

### TC-206: Tampered booking quantity cannot bypass limits
**Category**: Security  
**Priority**: P0  
**Preconditions**: API client can alter request payload.  
**Steps**: Submit bookings with negative, zero, 11, or non-numeric quantities.  
**Expected Results**: Invalid quantity requests are rejected and no seats or bookings change.  
**Business Rule**: Quantity must be an integer from 1 through 10.  
**Suggested Layer**: API

### TC-207: Clear-all cannot delete another user's bookings
**Category**: Security  
**Priority**: P0  
**Preconditions**: Both users have bookings.  
**Steps**: User B calls `DELETE /api/bookings`.  
**Expected Results**: Only User B's bookings are deleted; User A's bookings remain unchanged.  
**Business Rule**: Clear-all operates within the current authenticated user's sandbox.  
**Suggested Layer**: API

## Negative and Error Paths

### TC-300: Booking with insufficient seats
**Category**: Negative  
**Priority**: P0  
**Preconditions**: Event has fewer seats than the requested quantity.  
**Steps**: Submit a booking request for more seats than are currently available.  
**Expected Results**: API returns 400 "Insufficient seats available"; no booking or seat change occurs.  
**Business Rule**: A booking cannot exceed available seats.  
**Suggested Layer**: API

### TC-301: Booking quantity below minimum
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Booking form or API is available.  
**Steps**: Submit quantity 0 or a negative quantity.  
**Expected Results**: Request is rejected or UI prevents submission; no booking is created.  
**Business Rule**: Quantity minimum is 1.  
**Suggested Layer**: API

### TC-302: Booking quantity above maximum
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Booking form or API is available.  
**Steps**: Attempt quantity 11 or more.  
**Expected Results**: Request is rejected or UI prevents selection beyond 10.  
**Business Rule**: Quantity maximum is 10.  
**Suggested Layer**: API

### TC-303: Missing customer name
**Category**: Negative  
**Priority**: P0  
**Preconditions**: Booking form is open.  
**Steps**: Leave name blank or submit whitespace.  
**Expected Results**: Validation prevents submission and identifies the name field.  
**Business Rule**: Customer name is required and must contain at least 2 characters.  
**Suggested Layer**: Component

### TC-304: Customer name below minimum length
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Booking form is open.  
**Steps**: Enter a one-character name and submit.  
**Expected Results**: Validation rejects the name and creates no booking.  
**Business Rule**: Customer name minimum is 2 characters.  
**Suggested Layer**: Component

### TC-305: Invalid customer email
**Category**: Negative  
**Priority**: P0  
**Preconditions**: Booking form is open.  
**Steps**: Enter malformed values such as `name`, `name@`, or `@domain.com`, then submit.  
**Expected Results**: Validation identifies invalid email and no booking is created.  
**Business Rule**: Customer email must be a valid email format.  
**Suggested Layer**: Component

### TC-306: Customer phone below minimum length
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Booking form is open.  
**Steps**: Enter fewer than 10 digits and submit.  
**Expected Results**: Validation rejects the phone and no booking is created.  
**Business Rule**: Customer phone must contain at least 10 digits.  
**Suggested Layer**: Component

### TC-307: Missing required booking fields
**Category**: Negative  
**Priority**: P0  
**Preconditions**: API caller omits event or customer fields.  
**Steps**: Submit payloads omitting eventId, name, email, phone, or quantity.  
**Expected Results**: API returns 400 validation details and creates no booking.  
**Business Rule**: Required booking fields must be supplied and valid.  
**Suggested Layer**: API

### TC-308: Invalid event in booking payload
**Category**: Negative  
**Priority**: P0  
**Preconditions**: API caller is authenticated.  
**Steps**: Submit a booking for a nonexistent or deleted event ID.  
**Expected Results**: Request is rejected and no seat or booking change occurs.  
**Business Rule**: A booking must reference an existing event.  
**Suggested Layer**: API

### TC-309: Booking detail ID does not exist
**Category**: Negative  
**Priority**: P1  
**Preconditions**: User is authenticated.  
**Steps**: Navigate to `/bookings/999999` and call `GET /api/bookings/999999`.  
**Expected Results**: UI shows not-found behavior and API returns an appropriate 404/error response.  
**Business Rule**: Only real booking IDs can be retrieved.  
**Suggested Layer**: E2E

### TC-310: Booking reference lookup with unknown reference
**Category**: Negative  
**Priority**: P1  
**Preconditions**: User is authenticated.  
**Steps**: Call `GET /api/bookings/ref/UNKNOWN-000000`.  
**Expected Results**: API returns no booking or an appropriate not-found response.  
**Business Rule**: Booking references must identify existing bookings.  
**Suggested Layer**: API

### TC-311: Concurrent bookings for the final seat
**Category**: Negative  
**Priority**: P0  
**Preconditions**: An event has exactly one remaining seat.  
**Steps**: Send two valid booking requests concurrently.  
**Expected Results**: Exactly one succeeds and the second receives insufficient-seats or equivalent rejection.  
**Business Rule**: Available seats must not become negative.  
**Suggested Layer**: API

## Edge Cases

### TC-400: Minimum allowed quantity
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: Event has at least one seat.  
**Steps**: Create a booking with quantity 1.  
**Expected Results**: Booking succeeds and refund eligibility is positive.  
**Business Rule**: Quantity lower boundary is 1.  
**Suggested Layer**: API

### TC-401: Maximum allowed quantity
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: Event has at least 10 seats.  
**Steps**: Create a booking with quantity 10.  
**Expected Results**: Booking succeeds, total price is ten times the unit price, and 10 seats are consumed.  
**Business Rule**: Quantity upper boundary is 10.  
**Suggested Layer**: API

### TC-402: Booking exactly the remaining seat count
**Category**: Edge Case  
**Priority**: P0  
**Preconditions**: Event has an exact remaining quantity of 5.  
**Steps**: Create a booking for quantity 5.  
**Expected Results**: Booking succeeds and available seats become zero.  
**Business Rule**: A booking may consume all currently available seats.  
**Suggested Layer**: API

### TC-403: Cannot book a sold-out event
**Category**: Edge Case  
**Priority**: P0  
**Preconditions**: Event available seats equal zero.  
**Steps**: Attempt quantity 1 booking through UI and API.  
**Expected Results**: Submission is prevented or rejected with insufficient-seats behavior.  
**Business Rule**: Available seats must be at least the requested quantity.  
**Suggested Layer**: E2E

### TC-404: Booking limit FIFO pruning
**Category**: Edge Case  
**Priority**: P0  
**Preconditions**: User has fewer than 9 bookings.  
**Steps**: Create bookings until 10 personal bookings exist.  
**Expected Results**: The oldest booking is automatically deleted and exactly 9 bookings remain.  
**Business Rule**: Maximum 9 bookings per user; oldest booking is pruned first.  
**Suggested Layer**: API

### TC-405: FIFO pruned booking frees its seats
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: User is at 9 bookings and creates another booking.  
**Steps**: Record the oldest booking quantity and event availability. 2. Trigger the tenth booking. 3. Recheck the oldest event.  
**Expected Results**: The oldest booking is removed and its reserved quantity is released before or as the limit is enforced.  
**Business Rule**: FIFO pruning removes the oldest booking, freeing seats.  
**Suggested Layer**: API

### TC-406: Ninth booking does not trigger pruning
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: User has 8 bookings.  
**Steps**: Create the ninth booking.  
**Expected Results**: All 9 bookings remain and no booking is deleted.  
**Business Rule**: 9 is the inclusive maximum booking count.  
**Suggested Layer**: API

### TC-407: Bookings page pagination at 9 items
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: User has 9 or more bookings.  
**Steps**: Open `/bookings` and inspect pagination and item count.  
**Expected Results**: The page shows no more than 9 bookings and pagination is consistent with available records.  
**Business Rule**: Bookings page shows up to 9 bookings at a time.  
**Suggested Layer**: E2E

### TC-408: Minimum customer name length
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Booking form is open.  
**Steps**: Enter exactly 2 characters for customer name and valid other fields.  
**Expected Results**: Booking succeeds.  
**Business Rule**: Customer name minimum is exactly 2 characters.  
**Suggested Layer**: Component

### TC-409: Minimum customer phone length
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Booking form is open.  
**Steps**: Enter exactly 10 digits for phone and valid other fields.  
**Expected Results**: Booking succeeds.  
**Business Rule**: Customer phone minimum is exactly 10 digits.  
**Suggested Layer**: Component

### TC-410: Booking reference suffix uniqueness
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: Multiple bookings are created for the same event title.  
**Steps**: Create at least 20 bookings and collect references.  
**Expected Results**: All references follow the format and every reference remains unique through collision retries.  
**Business Rule**: References use a prefix plus six random alphanumeric characters and must be unique.  
**Suggested Layer**: API

## UI State

### TC-500: Empty bookings list
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Authenticated user has no bookings.  
**Steps**: Navigate to `/bookings`.  
**Expected Results**: An empty state is shown and there is no list of stale or other-user bookings.  
**Business Rule**: Users operate in isolated sandboxes.  
**Suggested Layer**: E2E

### TC-501: Low booking count hides sandbox banner
**Category**: UI State  
**Priority**: P2  
**Preconditions**: User has fewer than 5 bookings.  
**Steps**: Open `/bookings`.  
**Expected Results**: The high/near-limit sandbox warning is not displayed.  
**Business Rule**: Booking-page warning appears only at close-to-limit or higher counts.  
**Suggested Layer**: Component

### TC-502: Near-limit booking warning appears
**Category**: UI State  
**Priority**: P1  
**Preconditions**: User has close to 9 bookings.  
**Steps**: Open `/bookings` with 7–9 bookings.  
**Expected Results**: Booking sandbox warning is visible and communicates the 9-booking limit/heads-up.  
**Business Rule**: Conditional banner warns users about booking sandbox limits.  
**Suggested Layer**: Component

### TC-503: Refund check loading state
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Booking detail has loaded.  
**Steps**: Click **Check Refund Eligibility** and observe immediately and after 4 seconds.  
**Expected Results**: A 4-second spinner/loading animation is visible, then replaced by the eligibility result.  
**Business Rule**: Refund eligibility uses a 4-second client-side spinner.  
**Suggested Layer**: Component

### TC-504: Booking confirmation state
**Category**: UI State  
**Priority**: P0  
**Preconditions**: A valid booking is submitted.  
**Steps**: Submit the booking and observe the response transition.  
**Expected Results**: A confirmation card replaces the booking form with reference and navigation options; duplicate submissions are not accepted.  
**Business Rule**: Successful confirmation creates one booking and one reference.  
**Suggested Layer**: E2E

### TC-505: Double submission does not create duplicate bookings
**Category**: UI State  
**Priority**: P0  
**Preconditions**: Booking form is open and event has sufficient seats.  
**Steps**: Double-click or rapidly repeat **Confirm Booking**.  
**Expected Results**: Only one booking is created and one confirmation is shown.  
**Business Rule**: A single submit action should consume only one quantity and create one booking.
**Suggested Layer**: E2E

### TC-506: Cancel action updates list immediately
**Category**: UI State  
**Priority**: P1  
**Preconditions**: User has at least one booking.  
**Steps**: Cancel a booking and return to the bookings list.  
**Expected Results**: Canceled booking disappears without stale cache data and available seat state is refreshed.  
**Business Rule**: Deletion is immediate and booking view reflects current data.  
**Suggested Layer**: E2E

### TC-507: Clear-all list transition
**Category**: UI State  
**Priority**: P1  
**Preconditions**: User has multiple bookings.  
**Steps**: Trigger **Clear All Bookings** and observe the list.  
**Expected Results**: The list changes to the empty state and no canceled cards remain visible.  
**Business Rule**: Clear-all removes all personal bookings.  
**Suggested Layer**: E2E
