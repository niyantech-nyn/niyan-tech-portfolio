# Status Saver — Technical Details

## Technology Stack

- **Framework:** React Native bare workflow\n- **Language:** TypeScript\n- **Android storage:** Storage Access Framework via react-native-saf-x\n- **File handling:** react-native-fs + MediaStore\n- **Ads:** react-native-google-mobile-ads / AdMob + UMP consent\n- **Navigation:** React Navigation bottom tabs + native stack\n- **Lists:** Shopify FlashList\n- **Localization:** i18next + react-i18next + react-native-localize\n- **Persistence:** AsyncStorage\n- **Platform:** Android only\n

## Architecture / Implementation

The project deliberately uses Android Storage Access Framework rather than MANAGE_EXTERNAL_STORAGE. Saved media is inserted through MediaStore so it is visible in the device Gallery. App Open ads are gated to avoid first-launch disruption, and full-screen preview ads use controlled cooldown behavior. The direct-chat feature opens WhatsApp through a wa.me link rather than a private API.

## Challenges & Solutions

Key constraints included Android scoped storage, Play Store policy requirements for status-saver applications, ad timing, and keeping the product independent from WhatsApp branding and private APIs.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
