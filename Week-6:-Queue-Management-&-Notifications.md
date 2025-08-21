## Overview
Implemented queue management UI and basic push notification integration. This week begins integration with Firebase Cloud Messaging and Firestore triggers (mocked where necessary).

## Completed
* QueueScreen to show customer’s queue position.
* Order status updates (Pending → Preparing → Ready).
* FCM integration (client receives notification; Cloud Function stub or manual server test).
* Firestore structure for queue: orders/{orderId} with status, queuePosition.

## Files / Paths to Commit
app/src/main/java/com/codyhassey/truckmate/ui/queue/QueueScreen.kt
app/src/main/java/com/codyhassey/truckmate/notifications/FCMManager.kt

## Key Code Snippet (Firestore order update listener)
val docRef = firestore.collection("orders").document(orderId)
docRef.addSnapshotListener { snap, err ->
  if (snap != null && snap.exists()) {
    val status = snap.getString("status")
    // update UI with new status
  }
}

## Test Checklist
*  Place a test order and verify queue position increments.
*  Simulate an order status change in Firestore and verify app updates in real time.
*  Test push notifications on device/emulator (FCM token printed/logged).
*  Ensure app handles notification taps correctly (navigates to Order details).