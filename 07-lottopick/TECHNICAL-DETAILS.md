# LottoPick — Technical Details

## Technology Stack

- **Framework:** Expo SDK 54; Expo Router v6\n- **Language:** TypeScript 5.9; React 19\n- **State:** Zustand v4\n- **Backend:** Firebase Firestore + Firebase Auth\n- **Local storage:** AsyncStorage for saved tickets and local profile/cache\n- **Localization:** i18next + react-i18next\n- **Navigation:** Expo Router file-based routing\n- **Math:** Pure TypeScript analysis, wheeling, EV and simulation\n- **Build:** Native Android project / EAS history documented in project reference\n

## Architecture / Implementation

Uses a dedicated TypeScript mathematics layer for picks, balance analysis, frequency analysis, wheeling, expected value and simulation. Draw history uses a cache-first approach with incremental Firestore fetching. The project also includes bulk-import, auditing, cleanup and backup tooling for lottery data. Firebase SDK compatibility required a dedicated Metro configuration for Expo SDK 54.

## Challenges & Solutions

Key engineering work includes maintaining reliable historical lottery data, separating mathematical analysis from UI concerns, handling local ticket storage independently of authentication, and preparing a standalone Android release workflow.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
