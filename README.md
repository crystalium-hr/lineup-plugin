# LineUp Private for Claude

[LineUp](https://lineup.direct) is booking software for massage, spa, beauty and hair studios. With this plugin a studio's owner, manager or receptionist runs the studio by talking to Claude: "book Frane a massage on Thursday at 17", "someone just walked in, who is free?", "what does today look like?"

## What is in it

- **The LineUp Private connector**, which gives Claude the tools of your LineUp account. It is the same server as the LineUp Private connector in Claude's directory, so with both you still have one set of tools.
- **Five skills** that tell Claude how to do the most common jobs properly:

| Skill | What it does |
| --- | --- |
| `book-appointment` | Finds the client and a free time, shows the booking, then books it |
| `walk-in` | Fits in a client who is standing in the studio, without touching booked appointments |
| `move-or-cancel` | Moves or cancels an appointment, and makes sure the client hears about it |
| `morning-overview` | Who works, bookings, gaps and what needs attention |
| `setup-studio` | Sets up a new studio: hours, prices, rooms, team, shifts and rules |

Nothing is changed before you have seen it and said yes.

## Getting started

1. Install the plugin.
2. Connect **lineup-private** and sign in to LineUp. You choose the studios, whether Claude may only read or also change things, and for how long.
3. Ask in your own language.

You need a LineUp account as an owner or a manager, or as staff allowed to connect by the owner. LineUp does not charge for the connector. New to LineUp? [Try it free](https://lineup.direct/register).

## What it runs, sends and fetches

- It runs no code on your computer: the plugin is text files and the address of one server.
- It connects only to `https://api.lineup.direct`. Sign-in is OAuth, on LineUp's own page. No keys or passwords are stored in the plugin.
- Claude sends LineUp what a task needs, such as a client's name and the time of an appointment, and reads back the data of the studios you chose. With your yes, LineUp may send a client a message, or a refund through Stripe.
- You can end the connection at any time in LineUp, under AI assistant.

[Privacy](https://lineup.direct/privacy#ai-assistants) · [Terms](https://lineup.direct/terms) · [How to connect](https://lineup.direct/ai-connectors) · support@lineup.direct
