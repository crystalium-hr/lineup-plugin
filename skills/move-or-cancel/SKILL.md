---
name: move-or-cancel
description: Move or cancel an appointment in a LineUp studio and make sure the client hears about it. Use when a client asks for another time or cancels, when a staff member is ill or away and their appointments need a new time or person, or when an appointment needs another room or length.
---

# Move or cancel an appointment

1. **Find it.** Call `list_appointments` for the day, or `customer_appointments` for the client. If more than one fits, ask which. Keep the `appointmentId`.
2. **Move or cancel?** If the client only cannot come at that time, offer a new time first.

## Moving

1. Call `find_free_slots` for the service on the wanted day, with `staff` if the person stays the same. Offer free times; do not choose for them.
2. Call `move_appointment` without `confirm`. The preview shows before and after, the room, and linked appointments of the same visit.
3. If there are linked appointments, ask whether they move too, then set `moveLinked` to true or false.
4. Show the preview and wait for a yes. Then call again with the arguments in `confirmWith`.
5. **The client is not told about a move by itself.** Say so, and offer `resend_confirmation`, which e-mails the appointment with its new time. For WhatsApp or SMS use `message_customer` with one of the studio's templates (`list_message_templates`). Either one has its own preview and yes. If the client has no contact, say that someone has to call them.

## Cancelling

1. Call `cancel_appointment` without `confirm`, with the reason if one was given.
2. By default the client gets the cancellation e-mail. If the person does not want that, set `notifyCustomer: false`.
3. If there are linked appointments, ask whether they are cancelled too, then set `cancelLinked`.
4. Show the preview: which appointment, whether the client gets a message, and what happens with money (`refund`). When the studio cancels, the client gets back everything paid online. For the rules use `get_booking_rules`; do not answer from memory.
5. Wait for a yes, then call again with the arguments in `confirmWith`. A cancellation cannot be taken back: the client would have to be booked again.

## A staff member is away

Call `get_day_overview` for the day and list their appointments first. Agree with the person what happens to each one: another colleague who does that service, another time, or cancelling. Then handle them one by one, each with its own preview and yes. Never cancel a whole day in one go on a general "sort it out".
