# Block Blast — Technical Details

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

## Architecture / Implementation

Game rules live in a pure TypeScript engine (board, pieces, level definitions, piece generator, drag-and-drop math) that is separate from the React Native UI and covered by more than 460 automated checks. Levels are produced from seeded definitions so they are reproducible, and a bot-based balance script measures win rates per difficulty tier. The same pure function both draws the dragged piece and decides where it lands, so what the player sees is what gets placed. Blast animations are driven by a before/after board diff and run on the native animation driver.

## Challenges & Solutions

Early builds placed pieces about one row away from where they were held. The cause was a mismatch between touch coordinates (page frame) and the frame the dragged piece was drawn in, plus a stale board measurement when the ad banner loaded. The fix was to measure the screen and board in the touch frame at every drag start and move all drop math into a tested pure module; the test suite now simulates over ten thousand drops across piece shapes, cells and cell sizes. Dragging also felt slow because every finger move re-rendered the whole screen; the drop preview was moved into its own small view so only that view updates.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
