# RAJEX AI Agent — Retrospective Phase 2 Test Report

**Target Phase:** Phase 2 (Offline Voice Interface)  
**Test Device:** Nothing CMF Phone 2 Pro (Android 16 / API Level 36)  
**Hardware ABI:** `arm64-v8a`  
**Date of Audit:** November 2026  
**Log Reference:** [phase2_test_log.csv](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/phase2_test_log.csv)  

---

## 1. Executive Summary & Synopsis Compliance Verdict

### Status Verdict: **CODE-COMPLETE & FUNCTIONALLY VERIFIED (RESEARCH BENCHMARK PENDING)**

* **Code Implementation Status:** **100% COMPLETE.** All software components required for Phase 2—including `SpeechInput` (`ON_DEVICE` mode), `SpeechOutput` (TTS), `CommandParser`, `ResponseBuilder`, `WordErrorRate`, `VoiceLogFormat`, `VoiceLogStore`, and `VoiceSection` Compose UI—are fully implemented and passing 30 unit tests.
* **Manual Functional Check Status:** **PASSING.** Manual testing on the physical Nothing CMF Phone 2 Pro confirmed that microphone input, speech-to-text recognition, text-to-speech output, rule parsing, text fallback, and airplane mode (offline) operation function correctly without crashes.
* **Synopsis Compliance Verdict:** According to Section 3.3 of the RAJEX project synopsis (*"A phase is labelled completed only when there is evidence (build, log or test record)"*), Phase 2 cannot be claimed as fully completed for research evaluation until the formal Appendix A pilot protocol (CSV-logged measurements for WER, STT latency, and total latency across quiet, offline, and noisy conditions) is recorded.

---

## 2. Distinction Between Verified Evidence and Manual Observations

To maintain research integrity and avoid fabricating data, evidence is explicitly separated into two categories:

### A. Independently Verified Automated Evidence (Unit Tests & Static Code Audit)
* **30 Phase 2 Unit Tests** pass 100% on the JVM:
  * `CommandParserTest` (11 tests): Verifies normalization, rule matching for `open_app`, `device_info` (version, RAM, storage, model), `help`, `unknown`, and stable type names.
  * `ResponseBuilderTest` (5 tests): Verifies natural language responses use `DeviceProfile` data and that `open_app` explicitly states Phase 4 handling.
  * `WordErrorRateTest` (7 tests): Verifies Levenshtein word distance for identical text (WER=0.0), case/punctuation insensitivity, substitutions, insertions, deletions, empty hypothesis (WER=1.0), and empty reference (undefined).
  * `RecognitionErrorsTest` (3 tests): Verifies Android speech recognizer error codes (permission error 9, missing language pack error 13, unknown fallback).
  * `VoiceLogFormatTest` (4 tests): Verifies CSV string escaping, column count matching, and null WER formatting.
* **Architecture Compliance:** Pure Kotlin decision logic is strictly separated from Android SDK classes, enabling host-side unit testing.

### B. Manually Tested Features (Physical Device Observation on Nothing CMF Phone 2 Pro)
* **Microphone Access:** `RECORD_AUDIO` permission request and runtime granting.
* **Speech Input:** Tap-to-talk button triggers Android `SpeechRecognizer` in `ON_DEVICE` mode (offline capable).
* **Watchdog Protection:** 12-second timeout safety mechanism prevents infinite listening states when no audio or error is returned.
* **Speech Output:** Platform `TextToSpeech` speaks the generated response.
* **Offline Operation:** Voice loop operates with network connectivity disabled (Airplane Mode).
* **Text Fallback:** Manual command typing via Compose `OutlinedTextField`.

---

## 3. Unrecorded Measurements Matrix

During the manual test runs on the Nothing CMF Phone 2 Pro, numeric CSV log files were not saved. In accordance with strict evaluation rules, no metrics have been invented. All unrecorded metrics are explicitly marked as **"Not recorded"**:

| Test Metric | Status | Reason / Note |
| :--- | :--- | :--- |
| **Word Error Rate (WER)** | **Not recorded** | Reference text was not systematically logged during manual runs |
| **STT Latency (`stt_ms`)** | **Not recorded** | End-of-speech to recognition timestamp difference was not exported to CSV |
| **Total Response Latency (`total_ms`)** | **Not recorded** | End-of-speech to TTS completion timing was not saved |
| **Peak Proportional Set Size (PSS)** | **Not recorded** | Memory profiling was observed manually in Android Studio Profiler but not logged |
| **Quantitative Test Attempt Count** | **Not recorded** | Manual test iterations were performed informally without saving attempt counters |

These unrecorded fields are represented in [phase2_test_log.csv](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/phase2_test_log.csv).

---

## 4. Source File Reference

The following source files define Phase 2 functionality:

* [SpeechInput.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/ai/SpeechInput.kt) — Android `SpeechRecognizer` wrapper with `ON_DEVICE` detection & watchdog.
* [SpeechOutput.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/ai/SpeechOutput.kt) — Android `TextToSpeech` engine wrapper.
* [CommandParser.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/orchestrator/CommandParser.kt) — Rule-based intent parser (Route A).
* [ResponseBuilder.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/orchestrator/ResponseBuilder.kt) — Natural language response formatter.
* [WordErrorRate.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/eval/WordErrorRate.kt) — Levenshtein word error rate metric calculator.
* [VoiceLogFormat.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/data/VoiceLogFormat.kt) — Pure CSV row formatter.
* [VoiceLogStore.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/data/VoiceLogStore.kt) — App-private CSV log storage manager.
* [VoiceSection.kt](file:///C:/Users/Student/AndroidStudioProjects/RAJEX/app/src/main/java/com/rajex/app/ui/VoiceSection.kt) — Compose UI section for voice interactions.

---

## 5. Remaining Tests Requiring Formal Repetition

To elevate Phase 2 from "Functionally Verified" to "Empirically Complete" for the final project report, the following formal benchmark protocol (Appendix A of the synopsis) must be executed:

1. **Formal Appendix A Pilot Benchmark:**
   - Execute the 10 standard commands: `open calculator`, `open the camera`, `what is my android version`, `how much memory does this phone have`, `how much storage is free`, `which phone is this`, `help`, `what can you do`, `open settings`, `tell me a joke`.
   - Run each command 3 times under 3 distinct environmental conditions:
     * Condition A: Quiet environment with active network.
     * Condition B: Quiet environment with Airplane Mode enabled (offline).
     * Condition C: Noisy background environment with Airplane Mode enabled (offline).
   - Total planned runs: 90 systematic tests (10 commands × 3 repeats × 3 conditions).
2. **Automated Log Export:**
   - Pre-populate reference text in the `VoiceSection` UI before speaking each utterance so `WordErrorRate.compute()` automatically calculates WER.
   - Save the resulting CSV file via `VoiceLogStore` to produce verified numerical logs for median latency, P95 latency, WER, and offline success rates.
