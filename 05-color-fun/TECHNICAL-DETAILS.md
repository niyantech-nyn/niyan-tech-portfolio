# Color Fun — Technical Details

## Technology Stack

- **Platform:** Android\n- **Framework:** React Native\n- **Language:** TypeScript\n- **Rendering:** Plain React Native Views with geometric region definitions\n- **Localization:** Multi-language UI\n- **Ads:** Google AdMob with controlled interstitial policy\n- **Build:** Android native build workflow\n

## Architecture / Implementation

Pictures are defined as geometric regions and rendered with positioned React Native Views rather than SVG/canvas. Small polar-coordinate helpers are used for ring and ray shapes. The coloring interaction is separated from ad presentation so ads do not interrupt active coloring.

## Challenges & Solutions

The main technical distinction is implementing a coloring/region-fill interaction while keeping the rendering approach lightweight and reusable. The ad policy requires at least two completed pictures and a cooldown, with ads triggered only at natural breaks.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
