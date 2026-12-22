---
name: setup-studio
description: Set up a studio in LineUp from start to finish - profile, opening hours, services and prices, rooms, team, shifts and booking rules. Use when an owner has a new or empty studio, opens another location, or attaches a price list or website and asks to put their studio into LineUp.
---

# Set up a studio

Go in this order: each step needs the one before it. After each step say in one line what is done and what comes next, so the owner can stop and continue another day.

1. **See what is there.** Call `get_my_studios`, then `get_studio_settings`, `get_opening_hours`, `list_services` and `list_staff`. Fill gaps; do not overwrite what the owner has entered without asking.
2. **Collect in one go.** Ask once for everything missing: address, phone, opening hours, price list (a photo, file or link is fine), rooms, names of the team and who does what, and who works when. Take from a website or price list what is there, and mark as "assumed" whatever you guessed, such as a missing duration.
3. **Studio.** Only when it does not exist yet: `create_studio` (owner only; the plan must allow another studio). Otherwise `update_studio_profile`. An address needs its latitude and longitude. If you cannot look them up reliably, ask the owner for the map location.
4. **Opening hours.** `set_weekly_hours`; holidays and other exceptions with `set_special_day`.
5. **Services.** `update_price_list` with the whole list in one preview, new services with `add: true`. Show it as a table with name, duration and price, and have the owner check it. Mark a treatment done by two people at once with `update_service` (`staffAtOnce`).
6. **Rooms**, only if the studio works with rooms: turn them on with `set_operation_modes`, then `set_rooms` with the full list of types and rooms.
7. **Team.** `add_staff` for each person with the services they do. With an e-mail, that person gets an invitation; without one, they are only a column in the calendar. Ask which the owner wants before you send invitations.
8. **Shifts.** `set_recurring_shifts` per person, with an end date. Without shifts there are no free times to book, so do not skip this. Say until when the shifts run and that they need extending then.
9. **Booking rules.** `update_booking_rules`: how far ahead, until when a client may cancel, whether the studio confirms bookings itself, and reminders. Suggest keeping the defaults if the owner has no opinion.
10. **Check.** Call `find_free_slots` for two or three services on a coming working day. No free times means that a shift, the staff for that service or a room is missing: find out which and fix it. Then give the owner the booking link from `get_studio_settings`.

## Rules

- Every change goes the same way: preview, show it, wait for a yes, then the same call with the arguments in `confirmWith`. The owner may approve one whole step at a time, not the whole setup in advance.
- Never invent prices, names or opening hours.
- Payments online and connecting Stripe are done by the owner in LineUp. `search_help` has the steps; do not ask for bank or card details.
- How anything else works in LineUp: `search_help`, and answer from its results.
