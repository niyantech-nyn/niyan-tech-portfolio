# Tenant Manager — Technical Details

## Technology Stack

- **Framework:** Next.js 14.2.5 App Router with static export\n- **UI:** React 18 + Tailwind CSS 3.4.7\n- **Mobile:** Capacitor 6.1.2\n- **Language:** TypeScript\n- **Storage:** Browser localStorage for records; device files for media\n- **Localization:** i18next + react-i18next\n- **PDF:** jsPDF + html2canvas\n- **Billing:** cordova-plugin-purchase with Google Play Billing Library 9\n- **Charts:** Recharts 2.12.7\n

## Architecture / Implementation

The application uses Next.js static export because the web bundle is packaged through Capacitor for Android. Parameterized detail/edit pages use flat routes with query parameters. Records are stored locally, while photos and documents are kept as device files rather than large base64 payloads in localStorage. This avoids Android WebView storage limits.

## Challenges & Solutions

Important implementation decisions include offline-first local persistence, a device-file media layer, PDF generation, and an Android-compatible static web architecture.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
