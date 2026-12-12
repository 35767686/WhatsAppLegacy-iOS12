# WhatsApp Legacy iOS 12 build notes

This repository includes a GitHub Actions workflow at `.github/workflows/ios-build.yml`.
It performs an unsigned ARM64 diagnostic build with an iOS 12.0 deployment target and uploads the `.app` bundle and Xcode log as an Actions artifact.

An unsigned `.app` is not an installable IPA. Installing on a physical iPhone requires a valid signing/provisioning setup. The workflow is a first compatibility test, not a guarantee that this historical project will compile unchanged.

The project contains an old WebP framework with no ARM64 slice (as identified in the supplied archive). That dependency and any other compiler/API errors may need source-level updates after reviewing the first Actions log.

The Node server is separate from the iOS build. This workflow does not configure WhatsApp account authentication or bypass WhatsApp security; the third-party `whatsapp-web.js` integration may be subject to service compatibility and account restrictions.
