# RAJEX AI Agent — Existing Architecture

Technical architectural overview of the current RAJEX Android project codebase.

---

## 1. Package Structure

The codebase is organized into modular packages located under `app/src/main/java/`:

```
app/src/main/java/
├── actions/                         <-- Action Schema & Strict JSON Parser
│   ├── ActionSchemaValidator.kt
│   └── MiniJson.kt
└── com/rajex/app/                   <-- Main Application Root
    ├── MainActivity.kt              <-- Jetpack Compose UI Host Shell
    ├── ai/                          <-- AI Inference Layer (STT, TTS, LiteRT-LM)
    │   ├── LlmRunner.kt
    │   ├── RecognitionErrors.kt
    │   ├── SpeechInput.kt
    │   └── SpeechOutput.kt
    ├── data/                        <-- Logging & Persistence Layer
    │   ├── LlmLogFormat.kt
    │   ├── LlmLogStore.kt
    │   ├── ProfileReportStore.kt
    │   ├── VoiceLogFormat.kt
    │   └── VoiceLogStore.kt
    ├── eval/                        <-- Benchmark & Accuracy Metrics
    │   ├── PromptSet.kt
    │   └── WordErrorRate.kt
    ├── orchestrator/                <-- Device Profiler & Decision Rules
    │   ├── Command.kt
    │   ├── CommandParser.kt
    │   ├── CompatRules.kt
    │   ├── DeviceProfile.kt
    │   ├── DeviceProfiler.kt
    │   ├── ModelCatalog.kt
    │   ├── ReportFormatter.kt
    │   └── ResponseBuilder.kt
    └── ui/                          <-- Jetpack Compose UI Components
        ├── LlmSection.kt
        ├── PermissionCatalog.kt
        ├── VoiceSection.kt
        └── theme/
            ├── Color.kt
            ├── Theme.kt
            └── Type.kt
```

---

## 2. Core Architectural Principles

1. **Decoupled Decision Logic:** Pure Kotlin classes (`CompatRules`, `CommandParser`, `ResponseBuilder`, `WordErrorRate`, `MiniJson`, `ActionSchemaValidator`) contain no Android SDK dependencies and are unit-tested directly on the host JVM.
2. **Layered Architecture:**
   * **UI Layer:** Jetpack Compose screens (`VoiceSection`, `LlmSection`, `PermissionCatalog`) handling user interactions and displaying state.
   * **Orchestrator Layer:** Captures device hardware profiles and classifies capability tiers (`LOW`, `MID`, `HIGH`).
   * **AI / Runtime Layer:** Interfaces with Android's `SpeechRecognizer`, platform `TextToSpeech`, and Google `LiteRT-LM` engine.
   * **Safe Action Layer:** Enforces action schema validation before execution.
   * **Data & Logging Layer:** App-private CSV storage for offline verification logs (`voice_log.csv`, `llm_log.csv`).

---

## 3. Technology Stack & Dependencies

* **Language:** Kotlin 2.4.0
* **Build System:** Android Gradle Plugin 9.5.3, Gradle 8.13 wrapper
* **UI Framework:** Jetpack Compose with Material 3
* **Target SDK:** Android 37 (`compileSdk = 37`, `minSdk = 26`)
* **AI Runtime:** `com.google.ai.edge.litertlm:litertlm-android:0.18.0`
* **Coroutines:** `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.2`
* **Testing:** JUnit 4 for JVM unit tests

---

## 4. Identified Architectural Deviations & Justifications

* **Package Directory Location for Actions:** `ActionSchemaValidator.kt` and `MiniJson.kt` reside in `app/src/main/java/actions/` while declaring `package com.rajex.app.actions`. This generates a compiler warning. *Fix plan:* Move files to `app/src/main/java/com/rajex/app/actions/`.
* **Tap-to-Talk vs Push-to-Talk:** The synopsis specifies push-to-talk (press-and-hold), but `VoiceSection` implements tap-to-talk. *Justification:* Tap-to-talk provides a more reliable touch state in Compose across varied physical devices and avoids accidental touch release issues.
