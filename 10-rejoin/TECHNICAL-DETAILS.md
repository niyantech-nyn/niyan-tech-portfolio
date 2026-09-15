# Rejoin — Technical Details

## Technology Stack

- **Mobile:** Flutter / Dart\n- **Networking:** BLE + Wi-Fi Direct mesh\n- **Location:** GPS\n- **Maps:** Offline map packs\n- **Backend:** Node.js + TypeScript\n- **Database:** PostgreSQL + Prisma\n- **Production backend:** Railway\n- **Android:** Native Android build / release workflow\n

## Architecture / Implementation

The M1 mesh critical path implements GATT server/client communication, chunked framing, role election and routing logic. The project deliberately treats the mesh as code-complete but not field-validated. The backend is deployed to Railway and supports health, region, group and pass-verification endpoints documented in the project reference.

## Challenges & Solutions

The central engineering challenge is enabling useful group coordination when normal mobile networks are unavailable. The project therefore combines device-to-device networking with offline maps and store-and-forward behavior. Physical 2-phone and 5-phone hop-chain tests remain necessary before claiming field validation.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
