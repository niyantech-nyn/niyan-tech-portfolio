# Status Saver

**Project type:** Google Play — Closed testing

## Overview

An Android-only React Native utility for viewing and saving WhatsApp/WhatsApp Business status media, with a direct-chat utility that opens WhatsApp using a public wa.me deep link. The app is not affiliated with or branded as WhatsApp.

## Key Features

- View currently available image and video statuses\n- Preview status media\n- Save selected media to device Gallery\n- Saved images and videos\n- Direct chat without saving a contact\n- Language selection\n- Notification and auto-save preferences\n- How-to-use and privacy information\n- Ad-supported experience with App Open and interstitial formats\n

## Technology Stack

- **Framework:** React Native bare workflow\n- **Language:** TypeScript\n- **Android storage:** Storage Access Framework via react-native-saf-x\n- **File handling:** react-native-fs + MediaStore\n- **Ads:** react-native-google-mobile-ads / AdMob + UMP consent\n- **Navigation:** React Navigation bottom tabs + native stack\n- **Lists:** Shopify FlashList\n- **Localization:** i18next + react-i18next + react-native-localize\n- **Persistence:** AsyncStorage\n- **Platform:** Android only\n

## My Role

Independently designed and developed the Android application with a focus on Play Store policy compliance, native storage access, media handling, navigation, localization, ad behavior, and user controls.

## Technical Highlights

The project deliberately uses Android Storage Access Framework rather than MANAGE_EXTERNAL_STORAGE. Saved media is inserted through MediaStore so it is visible in the device Gallery. App Open ads are gated to avoid first-launch disruption, and full-screen preview ads use controlled cooldown behavior. The direct-chat feature opens WhatsApp through a wa.me link rather than a private API.

## Screenshots

Screenshots will be added separately by the developer. Recommended captures:

- [ ] Status image grid\n- [ ] Status video grid\n- [ ] Full-screen media preview\n- [ ] Saved media\n- [ ] Direct Chat\n- [ ] Settings\n- [ ] Language picker\n- [ ] Privacy / About\n

## Project Status

**Google Play — Closed testing**


## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
