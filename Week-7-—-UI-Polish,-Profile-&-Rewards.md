## Overview
Focus on polishing UI/UX, adding user profile pages, and a simple rewards system (loyalty points). Improve accessibility and responsive layout.

## Completed
* ProfileScreen with editable displayName and photo URL fields; persisted to Firestore users/{uid}.
* Rewards dashboard: simple points accumulation (e.g., +10 points per order).
* UI polish: consistent typography, spacing, colors; added loading states.
* Accessibility checks: content descriptions for important visuals and buttons.

## Files / Paths to Commit
app/src/main/java/com/codyhassey/truckmate/ui/profile/ProfileScreen.kt
app/src/main/java/com/codyhassey/truckmate/ui/rewards/RewardsScreen.kt
app/src/main/java/com/codyhassey/truckmate/ui/components/LoadingIndicator.kt
docs/week7-ui-screenshots.png

## Key Code Snippet (save profile)
val userDoc = firestore.collection("users").document(uid)
userDoc.set(mapOf("displayName" to name, "photoUrl" to photoUrl))

## Test Checklist
*  Edit profile and verify persistence in Firestore.
*  Rewards points increment after placing test orders.
*  UI scales for different screen sizes (phone/tablet).
*  Accessibility: run Android accessibility scanner / talkback smoke test.