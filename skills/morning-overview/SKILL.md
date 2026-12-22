---
name: morning-overview
description: A short briefing of the day in a LineUp studio, with who works, bookings, gaps and what needs attention. Use when the owner, manager or receptionist asks what today or tomorrow looks like, wants a morning overview or daily summary, or asks what they should take care of first.
---

# Morning overview

This only reads. Change nothing unless the person then asks for it.

1. Call `get_my_studios` for the studio's date and time. With several studios, cover each one, or ask if there are more than three.
2. Call `get_day_overview` for the day: shifts, breaks, time off, appointments, free gaps, and appointments without a staff member.
3. Call `list_appointments` for the same day: it has the payment of each booking (`toPayInStudio`).
4. Call `list_pending_bookings`: online bookings that wait for the studio, also those for later days.
5. If the studio takes walk-ins and it is already open, call `get_queue_status`.

A staff member whose permissions do not cover the whole studio has `get_my_schedule` instead: give them their own day.

## What to write

Keep it readable in half a minute. Leave out any part that is empty.

- **First line:** the day, how many appointments, who works and from when to when.
- **Needs attention**, most urgent first: bookings waiting for confirmation (today's first), appointments without a staff member, appointments of someone who is off that day.
- **Gaps:** free gaps of an hour or longer per person, as times. Skip gaps that have already passed.
- **To collect in the studio:** the total of `toPayInStudio` from `list_appointments`, in the studio's currency, if there is any.
- **Last line:** one offer of a next step that fits, for example "Shall I confirm the two bookings that wait?"

## Rules

- Count only what the tools returned. If a call failed, say which part is missing.
- First names of clients are enough; no phone numbers or e-mails.
- Confirming a waiting booking is `set_appointment_status` with `confirmed`. The client then gets a message, so it needs a preview and a yes like any other change.
