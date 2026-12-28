# Buying a concert ticket inside WhatsApp

An Arabic demo of a ticket purchase that happens entirely in a chat: pick a seat on a map, see the view from that seat, pay, get a ticket with a one-time code, then the gate check and the report after the event.

## What it does

- A chat screen plus three views behind it: purchase, gate and report.
- Seat map, a 3D view from the chosen seat, a ticket code, a gate scan, and a count after the event.

## Run it

Open `index.html`, or use the live page: https://mohamed-oda245.github.io/whatsapp-ticketing-demo/

One file, no build step, no backend.

## Honest state

- Everything is invented: seats, prices, the buyer, the ticket. The page says so on screen.
- Nothing is booked, charged or sent, and there is no WhatsApp integration in this repo. It is a demonstration of the flow, not a booking service.
- The script names a venue and a business account as part of the demo. They are part of the script, not a live service.
- No tests.
