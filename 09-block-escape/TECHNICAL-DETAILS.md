# Block Escape — Technical Details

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

## Architecture / Implementation

The engine is pure TypeScript and separate from the UI. Levels come from a seeded generator that builds each board backwards from its clearing order, which guarantees a solution with no dead ends. The generator then removes blocks that add no puzzle, fills empty cells with blocks that are already blocked, and places walls where they hold back the most arrows. An analysis module measures free blocks, blocking-chain depth and cross-direction blocking per level so the difficulty ramp can be checked by the engine tests. A simulation script plays the whole campaign to tune the booster economy. Hammer and bomb effects are timed by the animation itself: the strike animation calls back at the moment of impact, and the engine result is applied then.

## Challenges & Solutions

A code review found that level progress was never saved and that rewarded ads never fired because the ad code listened for the wrong event; both were fixed and the ad layer was replaced with the stack shared across the game portfolio. Early levels let edge blocks fly away with no thought, so level generation was redesigned around dense boards with cross-direction blocking and tight move budgets. Walls originally broke before the hammer visibly landed because a fixed timer ran ahead of the animation; the break is now driven by the animation's own callback. Retrying a level used to bring back walls in the engine while the board still drew them as broken; wall damage is now stored per level and the board is rebuilt on retry.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
