# Block Escape

**Project type:** Google Play — Closed testing

## Overview

A tap-away logic puzzle game for Android. Each block carries an arrow and flies off the board when tapped, but only if its path is clear, so the player has to work out the order in which to release the blocks within a limited number of moves.

## Key Features

- 210 levels across Easy, Medium, Hard and Expert tiers
- Dense boards where blocks are held back by blocks pointing in other directions
- Limited move budget; a blocked tap costs a move
- Spinning gears that remove blocks sent into them
- Brick, chained and steel walls that need one or more hits to break
- Hammer and bomb boosters with animated strikes
- Booster work on a level is kept between retries until the level is completed
- Level 1 hand-guide tutorial
- 17 languages, playable fully offline with no login

## Technology Stack

- **Platform:** Android
- **Framework:** React Native 0.86 (React 19)
- **Language:** TypeScript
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

The engine is pure TypeScript and separate from the UI. Levels come from a seeded generator that builds each board backwards from its clearing order, which guarantees a solution with no dead ends. The generator then removes blocks that add no puzzle, fills empty cells with blocks that are already blocked, and places walls where they hold back the most arrows. An analysis module measures free blocks, blocking-chain depth and cross-direction blocking per level so the difficulty ramp can be checked by the engine tests. A simulation script plays the whole campaign to tune the booster economy. Hammer and bomb effects are timed by the animation itself: the strike animation calls back at the moment of impact, and the engine result is applied then.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Home screen
- [ ] Level 1 with hand guide
- [ ] Dense mid-game board
- [ ] Gears
- [ ] Walls with hammer strike
- [ ] Bomb blast
- [ ] Level complete
- [ ] Settings / language

## Project Status

**Google Play — Closed testing**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
