# Tenant Manager

**Project type:** Google Play — Production

**Google Play:** [https://play.google.com/store/apps/details?id=com.niyantech.tenantmanager](https://play.google.com/store/apps/details?id=com.niyantech.tenantmanager)

## Overview

Mobile-first property and tenant management software designed for single-user offline use on Android. It helps property owners manage properties, tenants, rooms, rent collection, expenses, financial summaries, reminders, and PDF reports.

## Key Features

- Property and room management
- Tenant records and active/vacated tenant views
- Rent and payment recording
- Finance and expense management
- Financial and P&L reporting
- Tenant and property PDF reports
- Reminders
- Account login, PIN and biometric options
- Multi-language interface
- Local backup and device-file media handling
- Google Play Billing integration

## Technology Stack

- **Framework:** Next.js 14.2.5 App Router with static export
- **UI:** React 18 + Tailwind CSS 3.4.7
- **Mobile:** Capacitor 6.1.2
- **Language:** TypeScript
- **Storage:** Browser localStorage for records; device files for media
- **Localization:** i18next + react-i18next
- **PDF:** jsPDF + html2canvas
- **Billing:** cordova-plugin-purchase with Google Play Billing Library 9
- **Charts:** Recharts 2.12.7

## My Role

Independently designed and developed the product from the application architecture through Android distribution, including property/tenant workflows, local data persistence, media storage, authentication, reporting, localization, billing integration, and production preparation.

## Technical Highlights

The application uses Next.js static export because the web bundle is packaged through Capacitor for Android. Parameterized detail/edit pages use flat routes with query parameters. Records are stored locally, while photos and documents are kept as device files rather than large base64 payloads in localStorage. This avoids Android WebView storage limits.

## Screenshots

<p>
<img src="screenshots/01-Dashboard.png" alt="Tenant Manager — Dashboard" width="220">
<img src="screenshots/02-Add%20Property.png" alt="Tenant Manager — Add Property" width="220">
<img src="screenshots/03-Manage%20Tenants.png" alt="Tenant Manager — Manage Tenants" width="220">
<img src="screenshots/04-Rent%20Collection.png" alt="Tenant Manager — Rent Collection" width="220">
<img src="screenshots/05-Property%20P%26L.png" alt="Tenant Manager — Property P&amp;L" width="220">
<img src="screenshots/06-Finance.png" alt="Tenant Manager — Finance" width="220">
<img src="screenshots/07-Reports.png" alt="Tenant Manager — Reports" width="220">
<img src="screenshots/08-Settings.png" alt="Tenant Manager — Settings" width="220">
</p>

## Project Status

**Google Play — Production**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
