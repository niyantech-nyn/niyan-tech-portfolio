# Nuvigo — Technical Details

## Technology Stack

- **Web:** Next.js application
- **Database:** Supabase / PostgreSQL
- **ORM:** Prisma
- **Payments:** Razorpay adapter
- **Messaging:** Database-backed conversations and messages
- **Maps/location:** OSM/Overpass and geolocation
- **UI motion:** Framer Motion
- **Architecture:** Reusable vertical-slice pattern across listings/classifieds
- **Hosting:** Project reference documents production/development deployment details

## Architecture / Implementation

The platform uses reusable flows for browse, registration, payment, approval, and publication. Region resolution uses coordinates and configured region center points. Messaging uses conversations/messages tables with a unique buyer+target constraint and polling rather than realtime WebSockets. Contact-gated rows do not receive protected contact data in server-rendered payloads.

## Challenges & Solutions

Building the marketplace exposed and resolved issues such as expired listings remaining live at the query layer, invalid nested anchors, cross-region pricing behavior, and missing category-management workflows. The project reference emphasizes correcting data that had previously been presented as test data.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
