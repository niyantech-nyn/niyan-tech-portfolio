# Status Saver — Technical Details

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

## Architecture / Implementation

The project deliberately uses Android Storage Access Framework rather than MANAGE_EXTERNAL_STORAGE. Saved media is inserted through MediaStore so it is visible in the device Gallery. App Open ads are gated to avoid first-launch disruption, and full-screen preview ads use controlled cooldown behavior. The direct-chat feature opens WhatsApp through a wa.me link rather than a private API.

## Challenges & Solutions

Key constraints included Android scoped storage, Play Store policy requirements for status-saver applications, ad timing, and keeping the product independent from WhatsApp branding and private APIs.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
