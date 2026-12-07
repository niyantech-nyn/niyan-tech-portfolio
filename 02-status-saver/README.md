# Status Saver

**Project type:** Google Play — Production

**Google Play:** [https://play.google.com/store/apps/details?id=com.niyantech.statussaver](https://play.google.com/store/apps/details?id=com.niyantech.statussaver)

## Overview

An Android-only React Native utility for viewing and saving WhatsApp/WhatsApp Business status media, with a direct-chat utility that opens WhatsApp using a public wa.me deep link. The app is not affiliated with or branded as WhatsApp.

## Key Features

- View currently available image and video statuses
- Preview status media
- Save selected media to device Gallery
- Saved images and videos
- Direct chat without saving a contact
- Language selection
- Notification and auto-save preferences
- How-to-use and privacy information
- Ad-supported experience with App Open and interstitial formats

## Technology Stack

- **Framework:** React Native bare workflow
- **Language:** TypeScript
- **Android storage:** Storage Access Framework via react-native-saf-x
- **File handling:** react-native-fs + MediaStore
- **Ads:** react-native-google-mobile-ads / AdMob + UMP consent
- **Navigation:** React Navigation bottom tabs + native stack
- **Lists:** Shopify FlashList
- **Localization:** i18next + react-i18next + react-native-localize
- **Persistence:** AsyncStorage
- **Platform:** Android only

## My Role

Independently designed and developed the Android application with a focus on Play Store policy compliance, native storage access, media handling, navigation, localization, ad behavior, and user controls.

## Technical Highlights

The project deliberately uses Android Storage Access Framework rather than MANAGE_EXTERNAL_STORAGE. Saved media is inserted through MediaStore so it is visible in the device Gallery. App Open ads are gated to avoid first-launch disruption, and full-screen preview ads use controlled cooldown behavior. The direct-chat feature opens WhatsApp through a wa.me link rather than a private API.

## Screenshots

<p>
<img src="screenshots/01-View%20Statuses.jpeg" alt="Status Saver — View Statuses" width="220">
<img src="screenshots/02-Saved%20Videos.jpeg" alt="Status Saver — Saved Videos" width="220">
<img src="screenshots/03-Saved%20Images.jpeg" alt="Status Saver — Saved Images" width="220">
<img src="screenshots/04-Direct%20Chat.jpeg" alt="Status Saver — Direct Chat" width="220">
<img src="screenshots/05-Settings.jpeg" alt="Status Saver — Settings" width="220">
</p>

## Project Status

**Google Play — Production**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
