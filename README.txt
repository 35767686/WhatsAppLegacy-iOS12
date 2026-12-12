# WhatsApp Legacy iOS 12 build workflow patch

This patch replaces the previous GitHub Actions workflow.

## Install
1. Extract this ZIP into the root of your cloned `WhatsAppLegacy-iOS12` repository.
2. Allow it to overwrite `.github/workflows/ios-build.yml`.
3. Commit and push the change.
4. Open GitHub Actions and run **WhatsApp Legacy iOS 12 Build**.

## What the workflow addresses
- Upgrades legacy Interface Builder XIB documents with the runner's `ibtool`.
- Removes obsolete `VALID_ARCHS` and GCC 4.2 compiler settings from the build copy of the Xcode project.
- Builds for ARM64 with an iOS 12.0 deployment target.
- Uploads the `.app` build product and Xcode log for diagnosis.

This is a diagnostic build workflow, not a guarantee that the application is fully compatible or that a usable IPA will be produced. The old binary frameworks, app APIs, signing, and any third-party service integration may still require separate work. It does not bypass WhatsApp authentication or service restrictions.
