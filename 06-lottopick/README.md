# LottoPick

**Project type:** Google Play — Production

**Google Play:** [https://play.google.com/store/apps/details?id=com.niyantech.lottopick](https://play.google.com/store/apps/details?id=com.niyantech.lottopick)

## Overview

A React Native lottery analysis application for users who want to work with lottery numbers using mathematical analysis rather than outcome prediction. The app supports 50+ lottery configurations worldwide and combines number selection, historical draw data, saved tickets, wheeling, expected-value analysis, and simulation.

## Key Features

- Number selection and lottery-specific picker workflows
- 50+ worldwide lottery configurations
- Historical draw results and cache-first loading
- Saved tickets and local ticket management
- Wheeling systems
- Expected value calculator
- Monte Carlo simulation
- Multi-language interface
- Firebase-backed draw data and authentication

## Technology Stack

- **Framework:** Expo SDK 54; Expo Router v6
- **Language:** TypeScript 5.9; React 19
- **State:** Zustand v4
- **Backend:** Firebase Firestore + Firebase Auth
- **Local storage:** AsyncStorage for saved tickets and local profile/cache
- **Localization:** i18next + react-i18next
- **Navigation:** Expo Router file-based routing
- **Math:** Pure TypeScript analysis, wheeling, EV and simulation
- **Build:** Native Android project / EAS history documented in project reference

## My Role

Independently designed and developed the application, including the product UI, mathematical analysis workflows, lottery configuration model, local persistence, Firebase integration, localization, data synchronization tooling, Android build and deployment preparation.

## Technical Highlights

Uses a dedicated TypeScript mathematics layer for picks, balance analysis, frequency analysis, wheeling, expected value and simulation. Draw history uses a cache-first approach with incremental Firestore fetching. The project also includes bulk-import, auditing, cleanup and backup tooling for lottery data. Firebase SDK compatibility required a dedicated Metro configuration for Expo SDK 54.

## Screenshots

<p>
<img src="screenshots/01-Picker.jpeg" alt="LottoPick — Picker" width="220">
<img src="screenshots/02-Results.jpeg" alt="LottoPick — Results" width="220">
<img src="screenshots/03-Frequency.jpeg" alt="LottoPick — Frequency" width="220">
<img src="screenshots/04-Gaps.jpeg" alt="LottoPick — Gaps" width="220">
<img src="screenshots/05-Wheeling.jpeg" alt="LottoPick — Wheeling" width="220">
<img src="screenshots/06-Pairs.jpeg" alt="LottoPick — Pairs" width="220">
<img src="screenshots/07-EV.jpeg" alt="LottoPick — EV" width="220">
</p>

## Project Status

**Google Play — Production**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
