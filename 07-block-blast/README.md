# Block Blast

**Project type:** Google Play — Closed testing

## Overview

A block-placement puzzle game for Android. Players drag pieces onto an 8×8 board to complete rows and columns, working through 300 goal-based levels or playing an endless Classic mode for a high score.

## Key Features

- 300 levels across Easy, Medium and Hard tiers, each with line and obstacle goals inside a move limit
- Endless Classic high-score mode
- Drag-and-drop placement with a live drop preview that highlights the lines a move would complete
- Obstacles that take one or more line clears to remove: crystals, ice, stone and steel plates
- Brick blockers that are broken with a hammer booster
- Limited tries per level, with continue options
- First-game hand-guide tutorial
- Combo and multi-line blast animations with matching sound effects
- 17 languages, playable fully offline with no login

## Technology Stack

- **Platform:** Android
- **Framework:** React Native 0.86 (React 19)
- **Language:** TypeScript
- **Testing:** Jest plus a TypeScript engine test suite (460+ checks)
- **Persistence:** AsyncStorage (player profile and progress, fully offline)
- **Audio:** react-native-sound (music and sound effects) with haptics
- **Localization:** 17-language UI
- **Ads:** Google AdMob (banner, interstitial, rewarded, app open) with UMP consent
- **Updates:** Google Play in-app updates
- **Build:** Android native build workflow (AAB / APK)

## My Role

Solo developer responsible for game design, engine and level-generation logic, UI and animation, audio, localization, ad integration, automated engine tests, and Android release preparation.

## Technical Highlights

Game rules live in a pure TypeScript engine (board, pieces, level definitions, piece generator, drag-and-drop math) that is separate from the React Native UI and covered by more than 460 automated checks. Levels are produced from seeded definitions so they are reproducible, and a bot-based balance script measures win rates per difficulty tier. The same pure function both draws the dragged piece and decides where it lands, so what the player sees is what gets placed. Blast animations are driven by a before/after board diff and run on the native animation driver.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home screen
- [ ] Level gameplay with goal chips
- [ ] Drop preview while dragging
- [ ] Line blast / combo
- [ ] Bricks and hammer booster
- [ ] Classic mode
- [ ] Level complete card
- [ ] Settings / language

## Project Status

**Google Play — Closed testing**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
