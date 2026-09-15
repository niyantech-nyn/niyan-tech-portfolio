# Chess Master — Technical Details

## Technology Stack

- **Platform:** Android\n- **Framework:** React Native\n- **Language:** TypeScript\n- **Build:** Android native build workflow\n- **Localization:** Multi-language UI strategy shared across the game portfolio\n- **Monetization:** Google AdMob interstitial and App Open ads\n

## Architecture / Implementation

The game portfolio uses a shared Android-first React Native strategy. Chess retains visual move guidance through destination dots and capture rings. Interstitial ads are placed at natural game-start points with a 60-second cooldown, while App Open ad behavior is centrally managed.

## Challenges & Solutions

Balancing monetization with uninterrupted gameplay required explicit ad cooldown and natural-break rules. The game portfolio also uses a multi-language UI strategy from the beginning.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
