---
name: book-appointment
description: Book a client into a LineUp studio for a later time. Use when the owner, manager or receptionist asks to book, enter or schedule an appointment, or passes on a client who called or wrote for one. For a client who is standing in the studio now, use walk-in.
---

# Book an appointment

Work through LineUp Private's tools. Times are the studio's local time.

1. **Studio and date.** If you do not know the studio or what "tomorrow" is there, call `get_my_studios`. With several studios, ask which one.
2. **What is needed.** Client name, service, day and time. Ask once, in one message, only for what is missing. Staff is optional: without a wish, LineUp takes whoever is free.
3. **Client.** Call `find_customer` with the name. Several matches: ask which one. No match: this will be a new client, so ask for a phone number or an e-mail, and say that without either the client gets no confirmation or reminder. Book without a contact if the person says so.
4. **Free time.** Call `find_free_slots` for the service and day, with `staff` if one was asked for. If the wanted time is not there, offer the two or three nearest free times and wait for a choice. Never pick another time yourself.
5. **Preview.** Call `book_appointment` without `confirm`. Set `notifyCustomer: true` only if the person wants the client to get a confirmation; if they did not say, ask it together with the preview.
6. **Show the preview** in plain words: client (and whether new or known), service, length, price, day, date, time, staff, and whether the client gets a message. If the preview has `problem`, or `free` is false, go back to step 4.
7. **Wait for a clear yes.** Then call `book_appointment` again with exactly the arguments in `confirmWith`. If anything changes, make a new preview first.
8. **Report** what LineUp returned: booked, for whom and when. If `staffNotFound` is above 0, say that a second staff member is still missing.

## Rules

- Never say "booked" before the confirmed call returns `done: true`.
- If a call fails or times out after `confirm: true`, look with `list_appointments` for that day before you try again, so the client is not booked twice.
- A second therapist or a second service on the same visit: book the first, then `add_linked_appointment`, with its own preview and yes.
- A service at the client's address needs `visitAddress`; the preview then shows the travel fee.
- Do not repeat the client's phone or e-mail back unless it is needed to tell two people apart.
