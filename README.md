<div align="center">
  <h1>Ad Skipper Pro</h1>
  <p><strong>Smart, lightweight, and privacy-focused Android auto ad-skipper built with Kotlin.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Android%208.0%2B-00E676?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
    <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
    <img src="https://img.shields.io/badge/ML%20Kit-On--Device%20OCR-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="ML Kit" />
    <img src="https://img.shields.io/badge/Version-1.3.8-00E676?style=for-the-badge" alt="Version" />
  </p>

  <img src="docs/preview.png" alt="Ad Skipper Pro UI Preview" width="720" />
</div>

---

## What's New in v1.3.8

- **Fixed Double-Back / Unwanted App Return:** `onAccessibilityEvent` now only redirects back when Play Store or a browser (`redirectPackages`) is opened by an ad, instead of pulling you back from any app you switch to manually.
- **Single Clean Return Action:** Removed the combined `GLOBAL_ACTION_BACK` + `startActivity` sequence in `returnToTargetApp()` so the app no longer jumps back twice.
