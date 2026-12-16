# PEQON TECHNOLOGY — Website

A responsive software training institute website built with React, Vite, and Lucide icons.

## Quick start

Install Node.js 20 or newer, extract the ZIP, and open a terminal in the project folder.

```sh
npm install
npm run dev
```

Open the local URL printed in the terminal, usually `http://localhost:5173`.

## Production build

```sh
npm run build
npm run preview
```

The `dist` folder contains the ready-to-deploy website. Upload its contents to a static hosting provider such as Netlify, Vercel, or any web server. The ZIP also includes a prebuilt `dist` folder for convenience.

## Files

- `src/main.jsx` — page content, course data, navigation, modals, FAQs, and WhatsApp enquiry form
- `src/styles.css` — responsive styling
- `public/images/` — website images and optimized logo
- `public/fonts/` — local Plus Jakarta Sans font
- `original-assets/logo.png` — original supplied logo
- `index.html` — page title and metadata
- `vite.config.js` — Vite configuration
- `package.json` and `package-lock.json` — dependencies and scripts

## Contact details

- Institute: PEQON TECHNOLOGY
- Phone / WhatsApp: +91 9346606325
- Location: Sarpavaram, Kakinada, Andhra Pradesh

The enquiry form opens WhatsApp with a prefilled message. It does not store personal information on a server. Change the contact details in `src/main.jsx` if needed.

## Features

- Six courses: DevOps, Software Testing, Python, AI & ML, SAP, and Cyber Security
- Course filters, details, and saved-course buttons
- Mobile navigation and accessible dialogs
- Live-project, placement-support, and mock-interview sections
- Click-to-call, WhatsApp, and Google Maps links
- FAQ accordion

Dependencies are not bundled in the ZIP; run `npm install` to install them.
