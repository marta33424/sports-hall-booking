# Lab 2 — Structure and data

## Class diagram (domain model)

```mermaid
classDiagram
    direction LR
    class Player {
        name
        email
        phone
    }
    class HallAdministrator {
        name
        email
    }
    class SportsHall {
        name
        surfaceType
        capacity
        hourlyRate
        /availableSlots
    }
    class Booking {
        startTime
        endTime
        totalPrice
        status : BookingStatus
    }
    class Payment {
        amount
        providerRef
        paidAt
        status
    }
    class BookingStatus {
        <<enumeration>>
        Requested
        Confirmed
        Cancelled
        Completed
    }
    Player "1" -- "0..*" Booking : makes
    HallAdministrator "1" -- "0..*" SportsHall : manages
    SportsHall "1" -- "0..*" Booking : hosts
    Booking "1" -- "0..1" Payment : paid by
    Booking ..> BookingStatus
```

How to read it:

- A **Player** makes any number of **Bookings** over time; each booking belongs to exactly one player.
- A **HallAdministrator** manages any number of **SportsHalls**; each sports hall has one assigned administrator.
- A **SportsHall** hosts any number of **Bookings**; each booking is for one sports hall.
- A **Booking** is paid by zero or one **Payment** (before payment is initiated, no payment record exists yet); each payment pays exactly one booking.
- `/availableSlots` is **derived**: computed from the sports hall schedule and non-cancelled bookings, not stored.
- There is **no composition** in this model: cancelling or completing a booking keeps booking and payment history instead of deleting them.
- **Terms from Lab 1 not modeled as separate classes:** `account` is out of scope for the domain model (authentication/session concern); `time slot` is represented by `Booking.startTime`/`endTime` (`start_time`/`end_time` in ERD) and the derived `/availableSlots` attribute rather than a separate table; `booking request` is the request to create a `Booking` in `Requested` state; `system` is the runtime platform, not a domain class; `Payment Provider` is an external actor outside the internal domain model.

Rules that the diagram cannot show: two active bookings (*Requested* or *Confirmed*) cannot overlap for the same sports hall and time interval (**BR-1**), and unpaid *Requested* bookings expire after 15 minutes (**BR-2**).

## ERD

```mermaid
erDiagram
    players ||--o{ bookings : makes
    hall_administrators ||--o{ sports_halls : manages
    sports_halls ||--o{ bookings : hosts
    bookings ||--o| payments : "paid by"
    players {
        integer id PK
        text name
        text email UK
        text phone
    }
    hall_administrators {
        integer id PK
        text name
        text email UK
    }
    sports_halls {
        integer id PK
        integer administrator_id FK
        text name UK
        text surface_type
        integer capacity
        real hourly_rate
    }
    bookings {
        integer id PK
        integer player_id FK
        integer sports_hall_id FK
        text start_time
        text end_time
        real total_price
        text status
    }
    payments {
        integer id PK
        integer booking_id FK
        real amount
        text provider_ref
        text paid_at
        text status
    }
```

> Note on constraints & rendering: `payments.booking_id` is kept as `FK` in Mermaid for stricter parser compatibility (with `||--o|` capturing the optional one-to-one cardinality), while uniqueness (at most one payment record per booking) is enforced in DDL (`UNIQUE` / `UK`) and application logic. Basic column types (`integer`, `text`, `real`) are used as in the ERD; `start_time`, `end_time`, and `paid_at` are ISO-8601 UTC strings, and `hourly_rate`, `total_price`, and `amount` are amounts in the system's currency.

## From the class diagram to the ERD

| In the class diagram | In the ERD | Rule used |
|---|---|---|
| class `Player` | table `players` | a class becomes a table; its name is plural and snake_case |
| class `HallAdministrator` | table `hall_administrators` | a class becomes a table; its name is plural and snake_case |
| class `SportsHall` | table `sports_halls` | a class becomes a table; its name is plural and snake_case |
| class `Booking` | table `bookings` | a class becomes a table; its name is plural and snake_case |
| class `Payment` | table `payments` | a class becomes a table; its name is plural and snake_case |
| — (domain classes show no identifier) | `id PK` in every table | a table needs a primary key so other tables can reference a row |
| `Booking.startTime` | `bookings.start_time` | camelCase attribute becomes a snake_case column |
| `Player "1" -- "0..*" Booking` | `bookings.player_id` FK | one-to-many: the foreign key is on the "many" side |
| `HallAdministrator "1" -- "0..*" SportsHall` | `sports_halls.administrator_id` FK | one-to-many: the foreign key is on the "many" side |
| `SportsHall "1" -- "0..*" Booking` | `bookings.sports_hall_id` FK | one-to-many: the foreign key is on the "many" side |
| `Booking "1" -- "0..1" Payment` | `bookings \|\|--o\| payments` + `payments.booking_id` FK | optional one-to-one (`0..1`, `paid by`): foreign key on the dependent table; uniqueness is enforced in DDL (`UNIQUE`) and application logic |
| `Booking.status : BookingStatus` | `bookings.status` | enumeration becomes a `text` column; allowed values are enforced via `CHECK` constraint or application logic |
| `/availableSlots` | — | derived attribute: computed on read, not stored |
| `Payment.status` | `payments.status` | plain status attribute (allowed values such as pending/paid/failed enforced at application level) |

## Rules that the keys cannot enforce

- **BR-1 (no overlapping active bookings):** two active bookings (`Requested` or `Confirmed`) cannot overlap for the same sports hall and time interval — enforced in service/application logic and/or a transactional range/exclusion check.
- **BR-2 (unpaid timeout):** a `Requested` booking is automatically cancelled if payment is not completed within 15 minutes (or before the slot starts) — enforced by a scheduled expiration job or state-machine timeout rule.
