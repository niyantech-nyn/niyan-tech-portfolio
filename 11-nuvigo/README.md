# Nuvigo

**Project type:** In development — Phase 7 started

## Overview

A location-oriented listings and classifieds platform designed around a browse → register → pay → admin-approve → live workflow. The project has evolved into a multi-category marketplace with listings, classifieds, reviews, messaging, featured placement, regional pricing, geolocation, and admin management.

## Key Features

- Listings across seeded service categories
- Classifieds marketplace
- OTP-gated user profile
- Payments and renewals
- Admin approval queues
- Reviews and ratings
- In-app buyer/seller messaging
- Featured listings
- Geolocation-based region selection
- Near-me search
- ID proof workflows
- Contact unlock gate
- Admin category management
- Publicly sourced local information and regional content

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

## My Role

Solo developer responsible for product architecture, vertical-slice workflows, database design, payments adapters, admin tools, geolocation, marketplace features, messaging, UI behavior, and policy-conscious implementation.

## Technical Highlights

The platform uses reusable flows for browse, registration, payment, approval, and publication. Region resolution uses coordinates and configured region center points. Messaging uses conversations/messages tables with a unique buyer+target constraint and polling rather than realtime WebSockets. Contact-gated rows do not receive protected contact data in server-rendered payloads.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home / category browse
- [ ] Category listing page
- [ ] Listing detail
- [ ] Classifieds browse
- [ ] Post classified
- [ ] Profile / renewals
- [ ] Messages inbox
- [ ] Message thread
- [ ] Admin dashboard

## Project Status

**In development — Phase 7 started**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
