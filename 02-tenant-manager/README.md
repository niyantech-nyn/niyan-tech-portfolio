# Tenant Manager

**Project type:** Google Play — Production

## Overview

Mobile-first property and tenant management software designed for single-user offline use on Android. It helps property owners manage properties, tenants, rooms, rent collection, expenses, financial summaries, reminders, and PDF reports.

## Key Features

- Property and room management\n- Tenant records and active/vacated tenant views\n- Rent and payment recording\n- Finance and expense management\n- Financial and P&L reporting\n- Tenant and property PDF reports\n- Reminders\n- Account login, PIN and biometric options\n- Multi-language interface\n- Local backup and device-file media handling\n- Google Play Billing integration\n

## Technology Stack

- **Framework:** Next.js 14.2.5 App Router with static export\n- **UI:** React 18 + Tailwind CSS 3.4.7\n- **Mobile:** Capacitor 6.1.2\n- **Language:** TypeScript\n- **Storage:** Browser localStorage for records; device files for media\n- **Localization:** i18next + react-i18next\n- **PDF:** jsPDF + html2canvas\n- **Billing:** cordova-plugin-purchase with Google Play Billing Library 9\n- **Charts:** Recharts 2.12.7\n

## My Role

Independently designed and developed the product from the application architecture through Android distribution, including property/tenant workflows, local data persistence, media storage, authentication, reporting, localization, billing integration, and production preparation.

## Technical Highlights

The application uses Next.js static export because the web bundle is packaged through Capacitor for Android. Parameterized detail/edit pages use flat routes with query parameters. Records are stored locally, while photos and documents are kept as device files rather than large base64 payloads in localStorage. This avoids Android WebView storage limits.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Dashboard\n- [ ] Properties list and property detail\n- [ ] Tenant list and tenant detail\n- [ ] Record payment\n- [ ] Finance / expenses\n- [ ] P&L report\n- [ ] Tenant PDF report\n- [ ] Settings / account security\n

## Project Status

**Google Play — Production**


## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
