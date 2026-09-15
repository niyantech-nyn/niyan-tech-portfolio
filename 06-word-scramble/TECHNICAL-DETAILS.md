# Word Scramble — Technical Details

## Technology Stack

- **Platform:** Android\n- **Framework:** React Native\n- **Language:** TypeScript\n- **Content:** 300 curated words across 15 categories\n- **Localization:** 17-language UI/category localization strategy\n- **Ads:** Google AdMob with 60-second cooldown\n- **Build:** Android native build workflow\n

## Architecture / Implementation

Incorrect submissions return selected letters to the available pool while preserving hint-revealed letters. Hints are capped at two letters per word and never reveal the complete answer. Interstitial ads are placed at stage boundaries rather than during active words.

## Challenges & Solutions

Maintaining uninterrupted gameplay while supporting monetization drove the natural-break ad model. Expanding the word bank from 142 to 300 words also required category cleanup and localized category labels.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
