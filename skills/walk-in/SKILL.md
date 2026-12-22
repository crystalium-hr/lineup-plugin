---
name: walk-in
description: Fit in a client who is standing in the LineUp studio now, without running into a booked appointment. Use when someone walked in, wants something right away or "as soon as possible today", or when the person asks who is free now.
---

# Take a walk-in

The aim is a quick answer for a client who is waiting: who can take them, when, and until when.

1. **Now.** Call `get_my_studios` for the current time in the studio.
2. **Service.** If it is not said, ask for the service and nothing else yet.
3. **Who is free.** Call `find_free_slots` for that service, today, with `timeFrom` set to now. These times already respect shifts, breaks, blocked time, booked appointments and, where the studio works with rooms, free rooms. Call `get_day_overview` for today to see which staff are free at the first of those times.
4. **Answer in one or two sentences.** For example: "Ana is free at 14:15 for 60 minutes; her next client is at 15:30." If the wait is long, also offer a shorter service, checked the same way. If nothing is free today, say so and offer tomorrow's first times.
5. **Preview.** When the person chooses, call `book_appointment` without `confirm`, with the chosen start and staff. LineUp refuses a time that has passed, so use the next free start, not the minute the client came in. Ask for the client's name; a phone or e-mail is optional for a walk-in. Leave `notifyCustomer` off unless it is asked for.
6. **Show the preview**, wait for a yes, then repeat the call with the arguments in `confirmWith`.
7. **Room.** In a studio that works with rooms, call `list_appointments` for today after booking and say which room LineUp gave. To change it, use `move_appointment` with `room`, again with a preview and a yes.

## Rules

- Never shorten, move or cancel another client's appointment to make space unless the person asks for exactly that.
- Never promise a room before the booking is made: the preview does not name one.
- If LineUp says the time was just taken, run step 3 again; do not try times by guessing.
- Studios with a walk-in queue: `get_queue_status` shows how many wait and `call_next_customer` calls the next one. Adding a person to the queue is done in LineUp or with the studio's QR code, not here.
