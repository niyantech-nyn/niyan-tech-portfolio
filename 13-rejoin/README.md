# Rejoin

**Project type:** In development — mesh prototype complete, physical validation pending

## Overview

An offline crowd companion Android app designed to help groups find each other in dense crowds where mobile networks become congested. It combines GPS, Bluetooth Low Energy, Wi-Fi Direct mesh networking, offline maps, encrypted location/message exchange, and store-and-forward synchronization.

## Key Features

- Create and join groups
- Offline crowd location sharing
- BLE + Wi-Fi Direct mesh concept
- Encrypted location pings and messages
- Offline map packs
- Curated and user-created map packs
- QR-based group joining
- SOS confirmation
- Day passes and recharge flow
- Store-and-forward synchronization
- Local profile without accounts
- Railway backend for supporting services

## Technology Stack

- **Mobile:** Flutter / Dart
- **Networking:** BLE + Wi-Fi Direct mesh
- **Location:** GPS
- **Maps:** Offline map packs
- **Backend:** Node.js + TypeScript
- **Database:** PostgreSQL + Prisma
- **Production backend:** Railway
- **Android:** Native Android build / release workflow

## My Role

Solo developer responsible for the product architecture, offline-first interaction model, mesh prototype, Android application, backend services, map-pack workflows, group creation/joining, payment/pass flows, and deployment preparation.

## Technical Highlights

The M1 mesh critical path implements GATT server/client communication, chunked framing, role election and routing logic. The project deliberately treats the mesh as code-complete but not field-validated. The backend is deployed to Railway and supports health, region, group and pass-verification endpoints documented in the project reference.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home / create or join group
- [ ] QR join flow
- [ ] Offline maps
- [ ] Group map/location view
- [ ] SOS flow
- [ ] Profile
- [ ] Settings
- [ ] Pass / recharge

## Project Status

**In development — mesh prototype complete, physical validation pending**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
