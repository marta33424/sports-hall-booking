# Lab 1 — Requirements

## Use case diagram

![Use case diagram](use-case-diagram.svg)

| Actor | Kind | What they want from the system |
|---|---|---|
| **Player** | primary, a person | browse halls, book a hall, and cancel a booking |
| **Hall Administrator** | primary, a person | manage the schedule, decide on bookings, and cancel a booking |
| **Payment Provider** | supporting, an external system | process payments for bookings |

## Use case specification: UC2 Book Hall

<!-- Replace the title with the number and the name of YOUR main use case — the same name as in the diagram. -->

| Field | Content |
|---|---|
| **Primary actor** | Player |
| **Level** | user goal |
| **Precondition** | The player is signed in and has an active account. |
| **Success guarantee** | A booking with status Requested is stored for the player, hall, and time slot; no overlapping active booking exists for that slot (BR-1); payment is initiated via Payment Provider. |

**Main success scenario**

1. Player browses available sports halls and selects a hall and time slot.
2. System shows the hall details, slot availability, and price.
3. Player submits a booking request for the selected slot.
4. System checks that no active booking (Requested or Confirmed) overlaps that hall and time slot (BR-1).
5. System stores the booking with status Requested.
6. System requests payment from Payment Provider.
7. System shows the booking details and payment status to Player.

**Extensions**

- **4a.** An active booking already overlaps the requested hall and time slot:
  System refuses the booking and explains the conflict. The use case continues at step 1.
- **6a.** Payment Provider is unavailable or payment fails:
  System keeps the booking in Requested status with the 15-minute payment timeout (BR-2) and allows retrying payment. The use case ends.

**Words used above.** Active booking — a booking with status Requested or Confirmed. Time slot — a fixed date and start/end time for a sports hall.
