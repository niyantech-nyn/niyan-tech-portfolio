# Rejoin

**Project type:** In development — mesh prototype complete, physical validation pending

## Overview

An offline crowd companion Android app designed to help groups find each other in dense crowds where mobile networks become congested. It combines GPS, Bluetooth Low Energy, Wi-Fi Direct mesh networking, offline maps, encrypted location/message exchange, and store-and-forward synchronization.

## Key Features

- Create and join groups\n- Offline crowd location sharing\n- BLE + Wi-Fi Direct mesh concept\n- Encrypted location pings and messages\n- Offline map packs\n- Curated and user-created map packs\n- QR-based group joining\n- SOS confirmation\n- Day passes and recharge flow\n- Store-and-forward synchronization\n- Local profile without accounts\n- Railway backend for supporting services\n

## Technology Stack

- **Mobile:** Flutter / Dart\n- **Networking:** BLE + Wi-Fi Direct mesh\n- **Location:** GPS\n- **Maps:** Offline map packs\n- **Backend:** Node.js + TypeScript\n- **Database:** PostgreSQL + Prisma\n- **Production backend:** Railway\n- **Android:** Native Android build / release workflow\n

## My Role

Solo developer responsible for the product architecture, offline-first interaction model, mesh prototype, Android application, backend services, map-pack workflows, group creation/joining, payment/pass flows, and deployment preparation.

## Technical Highlights

The M1 mesh critical path implements GATT server/client communication, chunked framing, role election and routing logic. The project deliberately treats the mesh as code-complete but not field-validated. The backend is deployed to Railway and supports health, region, group and pass-verification endpoints documented in the project reference.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home / create or join group\n- [ ] QR join flow\n- [ ] Offline maps\n- [ ] Group map/location view\n- [ ] SOS flow\n- [ ] Profile\n- [ ] Settings\n- [ ] Pass / recharge\n

## Project Status

**In development — mesh prototype complete, physical validation pending**


## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
