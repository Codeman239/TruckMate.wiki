## Overview
Finalize tests, add CI pipeline, create signed release build, and prepare for Google Play submission. Run through the Google Play Launch checklist.

## Completed
* End-to-end manual test pass (core flows: login → map → menu → order → queue → rewards).
* Added basic CI (GitHub Actions) that: runs ./gradlew assembleDebug, runs unit tests, and lint checks.
* Created a release build (App Bundle .aab) and prepared store listing assets (screenshots, icons).
* Verified app complies with privacy and permissions policies (manifest rationales documented).
* Prepared Play Store listing content and privacy policy URL.

## Files / Paths to Commit
.github/workflows/ci.yml
app/release/TruckMate-release.aab
docs/week8-release-checklist.md
store_listing/

CI Example (GitHub Actions) — ci.yml snippet
name: Android CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '11'
      - name: Build
        run: ./gradlew assembleDebug

## Test Checklist
*  Unit tests and instrumented tests pass on CI.
*  Pre-launch report from Play Console OK (no major crashes).
*  Signed App Bundle generated, keystore securely stored.
*  Privacy policy link added to Play Console listing.
*  Rollout plan: internal test → closed beta → staged production.