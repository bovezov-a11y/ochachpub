# Och! & Ach!

Website for Och! & Ach!, a karaoke bar in central Warsaw: menu, table booking, events, photos,
reviews and a karaoke song list, in Polish and English.

**Live: [ochachpub.pl](https://ochachpub.pl/)**

![Menu page with category tabs, search and happy hour banner](docs/screenshot.png)

## What I built

- A static site with no framework and no build step: HTML, CSS and vanilla JavaScript.
- One data file, `data.js`, holds the menu, prices, deals, schedule and contact details, so content
  can be changed without touching the page code.
- A menu with category tabs and search.
- A PL/EN language switch that remembers the choice.
- A booking form sent through [Web3Forms](https://web3forms.com/), with a 12 second timeout and a
  WhatsApp fallback if sending fails.
- Optional content from Google Sheets (`sheet.js`) and guest photo uploads through Cloudinary.
  Neither is connected at the moment.
- Deployment on GitHub Pages with a custom domain and HTTPS.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Note that the booking form is live: a booking sent from a local
copy reaches the bar.

## Notes

- The Web3Forms key in `data.js` is a public form key by design.
- The bar's name, logo, artwork, photos, texts and customer reviews belong to their owners. This
  repository has no license; please do not reuse its content.
