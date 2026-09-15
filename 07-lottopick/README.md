# LottoPick

**Project type:** Google Play — Closed testing

## Overview

A React Native lottery analysis application for users who want to work with lottery numbers using mathematical analysis rather than outcome prediction. The app supports 50+ lottery configurations worldwide and combines number selection, historical draw data, saved tickets, wheeling, expected-value analysis, and simulation.

## Key Features

- Number selection and lottery-specific picker workflows\n- 50+ worldwide lottery configurations\n- Historical draw results and cache-first loading\n- Saved tickets and local ticket management\n- Wheeling systems\n- Expected value calculator\n- Monte Carlo simulation\n- Multi-language interface\n- Firebase-backed draw data and authentication\n

## Technology Stack

- **Framework:** Expo SDK 54; Expo Router v6\n- **Language:** TypeScript 5.9; React 19\n- **State:** Zustand v4\n- **Backend:** Firebase Firestore + Firebase Auth\n- **Local storage:** AsyncStorage for saved tickets and local profile/cache\n- **Localization:** i18next + react-i18next\n- **Navigation:** Expo Router file-based routing\n- **Math:** Pure TypeScript analysis, wheeling, EV and simulation\n- **Build:** Native Android project / EAS history documented in project reference\n

## My Role

Independently designed and developed the application, including the product UI, mathematical analysis workflows, lottery configuration model, local persistence, Firebase integration, localization, data synchronization tooling, Android build and deployment preparation.

## Technical Highlights

Uses a dedicated TypeScript mathematics layer for picks, balance analysis, frequency analysis, wheeling, expected value and simulation. Draw history uses a cache-first approach with incremental Firestore fetching. The project also includes bulk-import, auditing, cleanup and backup tooling for lottery data. Firebase SDK compatibility required a dedicated Metro configuration for Expo SDK 54.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Main picker / number-selection screen\n- [ ] Lottery selector\n- [ ] Latest draw results\n- [ ] Wheeling system\n- [ ] Expected value calculator\n- [ ] Monte Carlo simulation\n- [ ] Saved tickets\n- [ ] Settings / language selection\n

## Project Status

**Google Play — Closed testing**


## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
