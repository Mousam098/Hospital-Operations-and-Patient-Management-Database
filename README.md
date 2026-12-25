# Hospital operations database

**Planned project** · This repository currently contains the design brief only.

Model the relationship between appointments, clinical staff and room availability using fictional records.

## First milestone

1. Draw an entity relationship diagram for patients, clinicians, rooms and bookings.
2. Define keys, constraints and a transaction for booking a time slot.
3. Seed synthetic appointments and query daily occupancy by department.

## Acceptance check

Simulate two requests for the same room and time. Only one should succeed. Cancelling that booking should release the slot.
