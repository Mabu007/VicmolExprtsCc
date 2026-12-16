# Vicmol Experts CC

A lightweight, responsive plumbing company website built with plain HTML, CSS and JavaScript. No build step or framework dependencies are required.

## Run locally

Open `index.html` in a browser, or run a small local server:

```bash
npx serve .
```

## Deploy to Vercel

Import this repository into Vercel and use the default static deployment settings. The site is served from the repository root.

## Before launch

1. Confirm the company services and wording.
2. Add the official company WhatsApp number in `index.html` in the `WHATSAPP_NUMBER` constant. Use international format with digits only, for example `27821234567`.
3. Add the company's phone number, email address and service area if they should appear publicly.
4. Confirm that the supplied logo and project photographs are the approved final assets.

The enquiry form currently prepares the customer's message and copies it when no WhatsApp number has been configured. After the number is added, it opens a pre-filled WhatsApp message for the customer to review and send.
