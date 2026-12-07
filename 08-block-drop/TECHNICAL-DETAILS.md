# Block Drop — Technical Details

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

## Architecture / Implementation

The engine is pure TypeScript: block orientation and rolling rules, switch and bridge state, fall detection, and a breadth-first-search solver. Levels are produced by a seeded generator and every level is verified by the solver, so each one is solvable, unique, and its par score equals the true shortest solution. The generator also checks that every fragile tile and switch actually matters to the solution. The same solver powers in-game hints by solving from the player's current position. The block is drawn as a real cuboid rotated about the edge it tips over, using a small geometry module that is unit-tested against the engine for every orientation and direction.

## Challenges & Solutions

The first level set repeated a handful of shapes and did not get harder. It was replaced by a generator with per-tier move-count bands and solver-checked rules for each mechanic. Falling off the board originally looked wrong: the block finished a full roll onto empty space before dropping, and could be drawn on top of tiles it should fall behind. Falls were rebuilt as a single tip-and-drop motion, the block is split at the floor plane so the part below is drawn behind nearer tiles, and scripts check thousands of fall cases across all levels for tile penetration. A clipping bug that only appeared on the first play of a level was traced to SVG clip paths being cached by id, and fixed by giving each layout its own id.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
