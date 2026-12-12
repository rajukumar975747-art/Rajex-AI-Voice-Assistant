# RAJEX AI Agent — Pending Bugs and Technical Debt

Inventory of current issues, compiler warnings, edge cases, and incomplete linkages in the codebase.

---

## 1. Compiler Warnings & Directory Mismatches

| # | File / Component | Severity | Issue Description | Fix Strategy |
| :-: | :--- | :--- | :--- | :--- |
| **B1** | `actions/ActionSchemaValidator.kt` | Warning | Package directive `package com.rajex.app.actions` does not match directory location `app/src/main/java/actions/` | Move file directory to `app/src/main/java/com/rajex/app/actions/` |
| **B2** | `actions/MiniJson.kt` | Warning | Package directive `package com.rajex.app.actions` does not match directory location `app/src/main/java/actions/` | Move file directory to `app/src/main/java/com/rajex/app/actions/` |
| **B3** | `ActionSchemaValidator.kt:19` | Warning | Two comparisons should be converted to range check (`first < 0 \|\| last < first`) | Refactor to `if (first !in reply.indices \|\| last < first)` |

---

## 2. Technical Debt & Incomplete Linkages

| # | Component | Severity | Description | Impact |
| :-: | :--- | :--- | :--- | :--- |
| **T1** | `CommandParser` -> `ResponseBuilder` | High | `Command.OpenApp` parses the app name but `ResponseBuilder` returns a hardcoded string: *"Opening apps is added in Phase 4."* No Intent is launched. | Users cannot open apps via voice/text until Phase 4 tool registry is built. |
| **T2** | `SpeechInput` Watchdog | Medium | Android `SpeechRecognizer` returns error code `-1` (timeout) when an offline speech language pack is not installed on the physical device. | Resolved in UI by showing explanatory message, but requires user to enable offline voice pack in Android Settings. |
| **T3** | `LlmRunner` Model Loading | Medium | `LlmRunner` looks for model files in `appContext.filesDir` (e.g. `Qwen3-0.6B.litertlm`), but no UI helper exists to copy/download model files into app storage. | User must manually place model files in app files directory via ADB or local storage. |
| **T4** | Adaptive Router Orchestrator | High | Rules R1-R5 exist only conceptually; there is no single `AdaptiveRouter` component coordinating speech/text input through rule-based (Route A), local LLM (Route B), or refusal (Route D). | Execution path selection is currently manual in the UI. |
