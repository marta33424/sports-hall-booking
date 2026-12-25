# Lab 3 — Behavior

## Sequence diagram: UC2 Book Hall

```mermaid
sequenceDiagram
    actor Player
    participant Web as Web App
    participant API
    participant DB as Database
    participant Pay as Payment Provider

    Note over Player, Web: Player has selected a sports hall and time slot (steps 1–2)
    Player->>Web: requestBooking(hallId, startTime, endTime)
    Web->>API: POST /bookings
    API->>DB: read overlapping Requested/Confirmed bookings and hall rate
    DB-->>API: rows
    alt overlapping active booking exists (4a)
        API-->>Web: 409 Conflict, with conflict details
        Web-->>Player: shows conflict and returns to slot selection
    else slot is free
        API->>DB: insert Booking (Requested)
        DB-->>API: saved booking
        API->>Pay: createCheckout(bookingId, totalPrice)
        alt payment provider unavailable or payment fails (6a)
            Pay-->>API: error / timeout
            API-->>Web: 202 Accepted, Requested (15-min timeout, retry allowed)
            Web-->>Player: shows Requested status and retry option
        else payment initiated
            Pay-->>API: checkoutUrl, paymentRef
            API->>DB: insert Payment (pending) and link providerRef
            DB-->>API: saved
            API-->>Web: 201 Created, booking and payment status
            Web-->>Player: shows booking details and payment status
        end
    end
```
How it follows the use case:

| Use case | In the diagram |
|---|---|
| steps 1–2 (browse and select hall/slot) | top note: `Player has selected a sports hall and time slot` |
| steps 3–4 (submit request, check BR-1 overlap) | `requestBooking`, `POST /bookings`, `read overlapping Requested/Confirmed bookings and hall rate` |
| extension 4a (overlapping active booking) | first `alt` branch: `409 Conflict` -> shows conflict |
| steps 5–7 (store `Requested`, initiate payment, show status) | `insert Booking (Requested)`, `createCheckout`, `insert Payment (pending)` (creates the optional `Payment` record from Lab 2), `201 Created` |
| extension 6a (payment provider unavailable/fails) | inner `alt` first branch: `202 Accepted`, keeps `Requested` with 15-min timeout (`BR-2`); retry is handled as a separate follow-up action |

## State machine: Booking

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Requested : requestBooking
    Requested --> Confirmed : paymentConfirmed [slot still available] / recordPaidAt
    Requested --> Cancelled : cancel / releaseHold
    Requested --> Cancelled : after(15 min) [unpaid] / expireBooking
    Confirmed --> Completed : completeSession / finalizeBooking
    Confirmed --> Cancelled : cancel [before start] / refundIfNeeded
    Confirmed --> Cancelled : paymentReversed / refundBooking
    Completed --> [*]
    Cancelled --> [*]
```
Idempotent/ignored webhook events (`Confirmed` on duplicate `paymentConfirmed`, `Requested` on `paymentReversed`) are intentionally omitted from the arrows to keep the diagram readable and are specified in the state-event table below.

The states are the values of the enumeration in the [class diagram](../2-structure/README.md).

## State-event table

Every state meets every event. A cell says what happens: **→ State** (a transition), **reject** (the user gets an
error, nothing changes), **ignore** (nothing changes, no error) or **n/a** (the event cannot occur in this state).
No cell stays empty.

| State \ Event | paymentConfirmed | cancel | after(15 min) | completeSession | paymentReversed |
|---|---|---|---|---|---|
| **Requested** | → Confirmed, if slot is still available; else reject | → Cancelled | → Cancelled (BR-2) | reject | ignore |
| **Confirmed** | ignore | → Cancelled, if before start; else reject | n/a | → Completed | → Cancelled (F1) |
| **Completed** | ignore | reject | n/a | ignore | reject |
| **Cancelled** | reject (F2) | ignore | n/a | reject | ignore |

Note on `n/a`: the 15-minute unpaid expiration timer (`BR-2`) only applies while a booking is in `Requested`.

## Findings

| # | Cell | What the table showed | Decision |
|---|---|---|---|
| **F1** | **Confirmed × paymentReversed** | A chargeback or payment reversal after confirmation was missing from the initial diagram, leaving the booking `Confirmed` despite failed payment. | Added `Confirmed --> Cancelled : paymentReversed / refundBooking` to the state machine and kept `paymentConfirmed` as `ignore` (idempotent webhook). |
| **F2** | **Cancelled × paymentConfirmed** | A delayed payment callback can arrive after `BR-2` timeout or administrator cancellation; accepting it would reopen a cancelled booking. | Reject / keep `Cancelled` in domain logic (and log for manual refund/audit instead of mutating state). |

## Tests that follow from the model (optional now — you automate at least one in Lab 5)

| Test | Events | Expected | Covers |
|---|---|---|---|
| TC1 | `requestBooking`, `paymentConfirmed` | `Confirmed` | the main path |
| TC2 | `requestBooking`, `cancel`, `paymentConfirmed` | rejected; stays `Cancelled` | F2 / a "reject" cell |
| TC3 | `requestBooking`, `after(15 min)` | `Cancelled` | BR-2 timeout |
| TC4 | `requestBooking`, `paymentConfirmed`, `paymentReversed` | `Cancelled` | F1 reversal |
