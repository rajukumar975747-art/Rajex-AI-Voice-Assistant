# RAJEX AI Agent — Known Limitations & Scope Boundaries

This document details technical limitations, platform constraints, and intentional scope boundaries of the RAJEX AI Agent prototype, as specified in the project synopsis.

---

## 1. Android Platform & OS Constraints

* **Non-Universal Automation:** Android's security and permission model prevents arbitrary background control of third-party apps. Unrestricted system control, payment confirmations, device unlocks, or bypassing system security are explicitly not supported.
* **Accessibility Service Fragility:** Accessibility-based UI interaction relies on third-party app developers exposing node trees properly. Unsupported or custom-rendered canvas UI elements may fail safely with an explanation.
* **Offline Speech Recognizer Dependency:** Android's `SpeechRecognizer` in `ON_DEVICE` mode requires that the phone's OS has installed an offline speech language pack (e.g. `en-US` or `en-IN`). If missing, Android returns error code `13` or watchdog timeout code `-1`.

---

## 2. On-Device AI & Hardware Constraints

* **RAM & Storage Demands:** On-device language model inference (LiteRT-LM with Qwen3-0.6B or Gemma-4-E2B) requires substantial RAM (~600 MB to 2.6 GB model weights). Devices classified as `LOW` or `UNSUPPORTED` (< 3.5 GB RAM or < 2 GB free storage) fall back to Route A (Rules) or Route D (Explanation).
* **GPU Driver Variance:** GPU acceleration via LiteRT-LM requires device-specific OpenCL drivers (`libOpenCL.so`). On devices without compatible OpenCL drivers, the app falls back to CPU inference.
* **Thermal Throttling & Battery Drop:** Continuous local LLM generation or speech recognition increases CPU/GPU utilization, which may cause thermal throttling under heavy multi-turn benchmarking.

---

## 3. Privacy & Network Boundaries

* **No Shared API Keys in APK:** The app embeds no shared online LLM API keys. Route C (Online) is disabled by default and requires explicit online provider configuration and per-request user consent.
* **Local-First Privacy:** When set to `LOCAL_ONLY` privacy mode, network transmission is strictly blocked at the application routing layer.
* **Unsigned Release APK:** The release build (`app-release-unsigned.apk`) is produced without an embedded private signing key/keystore for security reasons. For production distribution, sign using `apksigner` or Android Studio key store manager.
