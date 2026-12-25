# Sports Hall Booking

The Sports Hall Booking system is a web-based platform designed for reserving indoor sports halls for games and training sessions. It is used by Players to check availability and book time slots, and by Hall Administrators to manage schedules, courts, and bookings. Today, bookings are often handled manually via phone calls or messengers, which leads to double-booked time slots, missed payment confirmations, and outdated schedules. The system solves these issues by providing real-time slot availability, automated booking tracking, and online payment integration.

| | |
|---|---|
| **Author** | Магир Марта, ІПЗ-32 |
| **Roles** | Player, Hall Administrator |
| **Main use case** | UC2 Book Hall |
| **Entity with a life cycle** | Booking: Requested → Confirmed, Cancelled, or Completed |
| **External system** | Payment Provider |

## Labs

| Lab | What is in it | Page |
|---|---|---|
| 1 — Requirements | use case diagram; the specification of one use case | [docs/1-requirements](docs/1-requirements/README.md) |
| 2 — Structure and data | class diagram; ERD; how one maps to the other | [docs/2-structure](docs/2-structure/README.md) |
| 3 — Behavior | one sequence diagram; one state machine with its state-event table | [docs/3-behavior](docs/3-behavior/README.md) |
| 4 — Architecture | C4 model: system context and container views; one decision record | [docs/4-architecture](docs/4-architecture/README.md) |
| 5 — Build and check | the code of the main use case, and the code compared with the models | [docs/5-build](docs/5-build/README.md) |

How AI was used: [docs/ai-log.md](docs/ai-log.md).

## Business rules

The rules of your subject area that the system must keep, whoever uses it. Write two in Lab 1; add a row whenever
you find another one (a guard or a time event of your state machine in Lab 3 is a business rule too).

| # | Rule |
|---|---|
| BR-1 | Two active bookings (with status Requested or Confirmed) cannot overlap for the same sports hall and time slot. |
| BR-2 | A Requested booking is automatically cancelled if payment via Payment Provider is not completed within 15 minutes (or before the slot starts). |

<!-- Everything marked TODO is yours to replace. When a lab is finished, no TODO is left on its page. -->
