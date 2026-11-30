# NanoCloud Assistant (Android — Firebase AI Logic Hybrid Inference)

A serverless, client-side **MVVM** Android productivity app built with **Jetpack Compose (Material 3)**, **Firebase AI Logic Hybrid Inference SDK**, **Gemini Function Calling**, **Cloud Firestore**, **Firebase Auth**, and **Android Intents**.

## Architecture Overview

- **UI Layer (`ui/`)**: Jetpack Compose Material 3 screens (`AuthScreen`, `HomeScreen`, `AskTab`, `EmailTab`, `SummarizeTab`, `TasksMemoryTab`, `HybridStatusSheet`).
- **ViewModel Layer (`viewmodel/`)**:
  - `AuthViewModel` — Firebase Auth state (`Email/Password`, `Anonymous Guest`, and local demo fallback).
  - `AssistantViewModel` — Unifies hybrid inference streaming, Gemini Function Calling, real-time Firestore streams, and one-shot `AndroidIntentEvent` emission.
- **AI Brain (`data/ai/`)**:
  - `FirebaseHybridAiRepository` — Uses `Firebase.ai(backend = GenerativeBackend.googleAI())` with `OnDeviceConfig(mode = InferenceMode.PREFER_ON_DEVICE)` (Gemini Nano via AICore / ML Kit Prompt API first, automatic fallback to `gemini-2.5-flash` via Gemini Developer API).
  - Monitors & manages the native on-device model via `GenerativeModel.onDeviceExtension` (`checkStatus()`, `download()`, `warmUp()`).
  - Displays a live `ExecutionSourceBadge` (`On-Device (Gemini Nano)` / `Cloud (Gemini API)` / `Cloud + Tools`) on every response.
  - Runs a multi-step **Gemini Function Calling** loop via `AssistantToolExecutor` for To-Do CRUD, Persistent Memory, Email Drafts, and Android Intents.
- **Persistence (`data/firestore/`)**:
  - `FirestoreWorkspaceRepository` — Per-user collections (`users/{uid}/todos`, `users/{uid}/memories`, `users/{uid}/drafts`) with offline persistence enabled.
- **Native Android Intents (`util/AndroidIntentLauncher.kt` & `MainActivity.kt`)**:
  - Outbound `ACTION_SENDTO` (`mailto:`) for drafted emails.
  - Outbound `ACTION_SEND` (`text/plain`) to share summaries.
  - Outbound `ACTION_INSERT` (`CalendarContract.Events`) to schedule to-do items.
  - Inbound `ACTION_SEND` (`text/plain`) intent filter so users can share text from Chrome or any Android app directly into the Summarizer.
- **Security**:
  - Build-type split App Check: `DebugAppCheckProviderFactory` in `src/debug/` and `PlayIntegrityAppCheckProviderFactory` in `src/release/`.
  - Per-user Cloud Firestore rules in `firestore.rules`.

## Firebase Setup (Before Running with Live Cloud Services)

1. Create or open a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android app with package name `com.nanocloud.assistant` and replace `app/google-services.json` with your downloaded config.
3. Enable **Firebase AI Logic** (`AI Services > AI Logic > Get started`) and select **Gemini Developer API**.
4. Enable **Firebase Authentication** (Email/Password and/or Anonymous providers).
5. Enable **Cloud Firestore** and deploy `firestore.rules`.
6. Register your debug token printed in Logcat (`DebugAppCheckProvider`) under **App Check > Apps > Manage debug tokens** (and configure Play Integrity for release builds).

## Building & Testing

```bash
gradle :app:assembleDebug
gradle :app:testDebugUnitTest
```
