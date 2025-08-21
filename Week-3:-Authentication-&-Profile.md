# Week 3: Authentication & Profile

## Features Implemented
- Email/password sign‑in & sign‑up screens (Firebase Auth)
- User profiles saved to Firestore under `users/{uid}`

## Code Snippets

```kotlin
// LoginScreen.kt (ui/auth/LoginScreen.kt)
@Composable
fun LoginScreen(onSuccess: (FirebaseUser) -> Unit) { … }


// saveUserProfile() persists displayName & photoUrl
private fun saveUserProfile(user: FirebaseUser, db: FirebaseFirestore) { … }

service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
    }
  }
}

```

## Testing
* Created and tested with two accounts: test1@example.com, test2@example.com
* Verified login, logout, error messaging for invalid credentials

## Release
* Merged feature/auth → main
* Tagged v0.1-auth