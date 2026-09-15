# PoultryPro — Technical Details

## Technology Stack

- **Frontend:** HTML/CSS/JavaScript application\n- **Cloud backend:** Firebase\n- **Database:** Cloud Firestore\n- **Authentication:** Firebase Email/Password and Anonymous Auth capabilities documented in project\n- **Hosting:** Firebase Hosting\n- **Backup:** Google Drive backup integration\n- **Architecture:** Shared Firebase project with Auth UID-based isolation\n- **Localization:** 15 supported locales fully translated according to project reference\n

## Architecture / Implementation

The current architecture uses a shared Firebase project and isolates each customer's farm document by Firebase Auth UID. Firestore rules enforce account isolation. New accounts receive a 30-day trial before activation is required. The project reference records production hosting at poultrypro-test.web.app and end-to-end sign-up/login/dashboard verification.

## Challenges & Solutions

The major architectural challenge was moving away from a one-Firebase-project-per-customer model to a shared backend with strong per-account Firestore rules while retaining a low-friction signup flow. Backup and rule-based isolation are part of the risk mitigation strategy.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
