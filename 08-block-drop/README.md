# Block Drop

**Project type:** Google Play — Closed testing

## Overview

A 3D isometric rolling-block puzzle game for Android. Players swipe to roll a 1×1×2 block across floating tile platforms and must finish standing upright on the exit hole, without tipping over an edge.

## Key Features

- 200 levels across Easy, Medium, Hard and Expert tiers
- Four-direction swipe controls on an isometric board
- Mechanics introduced step by step: fragile tiles, light and heavy switches, colour-matched bridges
- One-time tips and on-board labels the first time each mechanic appears
- Real 3D roll, fall and sink animations
- Limited tries per level, shown as hearts
- Next-move hints on Hard and Expert levels
- Level 1 hand-guide tutorial
- 17 languages, playable fully offline with no login

## Technology Stack

- **Platform:** Android
- **Framework:** React Native 0.86 (React 19)
- **Language:** TypeScript
- **Rendering:** react-native-svg isometric board with custom 3D block geometry
- **Testing:** TypeScript engine test suite run with tsx
- **Persistence:** AsyncStorage (player profile and progress, fully offline)
- **Audio:** react-native-sound (music and sound effects) with haptics
- **Localization:** 17-language UI
- **Ads:** Google AdMob (banner, interstitial, rewarded, app open) with UMP consent
- **Updates:** Google Play in-app updates
- **Build:** Android native build workflow (AAB / APK)

## My Role

Solo developer responsible for game design, engine and level-generation logic, UI and animation, audio, localization, ad integration, automated engine tests, and Android release preparation.

## Technical Highlights

The engine is pure TypeScript: block orientation and rolling rules, switch and bridge state, fall detection, and a breadth-first-search solver. Levels are produced by a seeded generator and every level is verified by the solver, so each one is solvable, unique, and its par score equals the true shortest solution. The generator also checks that every fragile tile and switch actually matters to the solution. The same solver powers in-game hints by solving from the player's current position. The block is drawn as a real cuboid rotated about the edge it tips over, using a small geometry module that is unit-tested against the engine for every orientation and direction.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home screen
- [ ] Level 1 with hand guide
- [ ] Rolling across a bridge
- [ ] Fragile tiles
- [ ] Switches and bridges
- [ ] Block dropping into the exit hole
- [ ] Level complete
- [ ] Settings / language

## Project Status

**Google Play — Closed testing**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
