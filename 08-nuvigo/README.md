# Nuvigo

**Project type:** In development — Phase 7 started

## Overview

A location-oriented listings and classifieds platform designed around a browse → register → pay → admin-approve → live workflow. The project has evolved into a multi-category marketplace with listings, classifieds, reviews, messaging, featured placement, regional pricing, geolocation, and admin management.

## Key Features

- Listings across seeded service categories\n- Classifieds marketplace\n- OTP-gated user profile\n- Payments and renewals\n- Admin approval queues\n- Reviews and ratings\n- In-app buyer/seller messaging\n- Featured listings\n- Geolocation-based region selection\n- Near-me search\n- ID proof workflows\n- Contact unlock gate\n- Admin category management\n- Publicly sourced local information and regional content\n

## Technology Stack

- **Web:** Next.js application\n- **Database:** Supabase / PostgreSQL\n- **ORM:** Prisma\n- **Payments:** Razorpay adapter\n- **Messaging:** Database-backed conversations and messages\n- **Maps/location:** OSM/Overpass and geolocation\n- **UI motion:** Framer Motion\n- **Architecture:** Reusable vertical-slice pattern across listings/classifieds\n- **Hosting:** Project reference documents production/development deployment details\n

## My Role

Solo developer responsible for product architecture, vertical-slice workflows, database design, payments adapters, admin tools, geolocation, marketplace features, messaging, UI behavior, and policy-conscious implementation.

## Technical Highlights

The platform uses reusable flows for browse, registration, payment, approval, and publication. Region resolution uses coordinates and configured region center points. Messaging uses conversations/messages tables with a unique buyer+target constraint and polling rather than realtime WebSockets. Contact-gated rows do not receive protected contact data in server-rendered payloads.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home / category browse\n- [ ] Category listing page\n- [ ] Listing detail\n- [ ] Classifieds browse\n- [ ] Post classified\n- [ ] Profile / renewals\n- [ ] Messages inbox\n- [ ] Message thread\n- [ ] Admin dashboard\n

## Project Status

**In development — Phase 7 started**


## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
