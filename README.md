<img src="assets/banner.svg" alt="Site Inês Alves — A website that books clients by itself." width="100%"/>

Website for **Inês Alves**, who does nails and beauty treatments in Mire de Tibães, Braga. Clients see her work, services and prices, and book a free slot in her calendar without a phone call.

**Live at [www.inesalves.pt](https://www.inesalves.pt)** since December 2026.

> This repository publishes the project page only. The website's source code is private.

<p align="center"><img src="img/ines-desktop.png" alt="Home page of the Inês Alves website on desktop" width="85%"/></p>

<br/>

### Booking without a new admin panel

**1 · Only free slots.** The site reads her Google Calendar and shows only available times.
**2 · Confirmed at once.** Each booking becomes a calendar event, and she gets an email with the client's name, phone, service, day and time.
**3 · WhatsApp ready.** The client sees "Booking confirmed" and a button that opens WhatsApp with the message already written.

She manages everything in the calendar she already uses: create an event to block a slot, delete it to cancel.

<br/>

### Under the hood

| Layer | Choice |
|:--|:--|
| Website | HTML, CSS and JavaScript, mobile first, with SEO meta tags |
| Booking | Google Apps Script + Google Calendar |
| Hosting | Cloudflare Workers (static assets), deployed with Wrangler |

<br/>

### See it

- Live website: https://www.inesalves.pt
- Project page (Portuguese): https://carlosmendes67.github.io/site-ines-alves
- Inês Alves on Instagram: https://www.instagram.com/ines.alves.esthetician/

<br/>

<sub>Built by <a href="https://github.com/CarlosMendes67">Carlos Mendes</a> · Photos and brand: Inês Alves</sub>
