# RAJEX AI Agent — Manual Device Test Plan

**Target Device:** Nothing CMF Phone 2 Pro / Nothing A001 (Android 16 / API Level 36, arm64-v8a)  
**Binary Location:** `C:\Users\Student\AndroidStudioProjects\RAJEX\app\build\outputs\apk\debug\app-debug.apk`  

---

## Manual Physical Device Protocol

This test plan provides step-by-step procedures for manually testing RAJEX AI Agent on your physical Android phone over USB debugging.

---

### Test 1: Installation & First Launch
1. Connect phone via USB with USB Debugging enabled.
2. Run: `adb install -r app/build/outputs/apk/debug/app-debug.apk`
3. Launch RAJEX from app drawer.
4. **Verification:** App opens cleanly to `MainScreen` without crashes.

---

### Test 2: Phase 1 — Device Profile Capture
1. In the app top section, tap **"Capture Device Profile"**.
2. **Verification:** Formatted report displays `manufacturer`, `model`, `android_release`, `sdk_int`, `total_ram_mb`, `avail_ram_mb`, `free_storage_mb`, and `compat_class` (HIGH).
3. Verify ADB output: `adb shell dumpsys meminfo` agrees with reported RAM.

---

### Test 3: Phase 2 — Microphone & Offline Speech Recognition
1. Tap **"Tap to talk"**.
2. When Android system permission prompt appears, grant **"RECORD_AUDIO"**.
3. Speak command: *"what is my android version"* or *"how much memory"*.
4. Enable **Airplane Mode** on the phone. Repeat spoken command.
5. **Verification:** Speech recognition parses input in `ON_DEVICE` mode, displays heard text, speaks the response via TextToSpeech, and appends a line to `voice_log.csv`.

---

### Test 4: Phase 3 — On-Device LLM (LiteRT-LM)
1. Push model file to app storage:  
   `adb push Qwen3-0.6B.litertlm /data/user/0/com.rajex.app/files/`
2. Open **Phase 3 section** in RAJEX UI, tap **"Recheck file"**.
3. Select backend: **CPU** first, tap **"Load model"**.
4. Type question: *"In one sentence, what is RAM?"*, tap **"Ask"**.
5. Select backend: **GPU**, tap **"Load model"** to test OpenCL GPU driver acceleration (`libOpenCL.so`).
6. **Verification:** Model loads, TTFT and total latency display, response text renders, and PSS memory is logged in `llm_log.csv`.

---

### Test 5: Phase 4 — Planner & Tool Registry Confirmation
1. In Phase 2/4 text box, type: *"open calculator"*. Tap **"Send"**.
   - **Verification:** Calculator app launches. If calculator is uninstalled, displays explicit failure message without falling back to Settings.
2. Type: *"send a message to Mom saying hello"*. Tap **"Send"**.
   - **Verification:** `ConfirmationDialog` appears showing `SENSITIVE` risk warning.
3. Tap **"Cancel"** -> Action is cancelled.
4. Repeat and tap **"Approve & Execute"** -> System SMS composer opens (`smsto:`) with pre-filled text. Tap send manually in SMS app to dispatch.

---

### Test 6: Phase 5 — Accessibility Service & Password Masking
1. Go to phone **Settings > Accessibility > Installed Services > RAJEX Accessibility Service**.
2. Toggle service **ON** and grant consent.
3. Open an app containing password fields or text.
4. **Verification:** Password fields display as `[MASKED_PASSWORD]` in compact tree dump. Disabling the service causes app to fall back safely without crashing.

---

### Test 7: Phase 6 — Local Memory Opt-In Consent & Storage
1. In **Phase 6 section**, observe default consent state (**OFF / Disabled**).
2. Toggle **"Enable Local Memory (Opt-In)"** switch to **ON**.
3. Enter key: `User Name`, value: `Raju`. Tap **"Save Memory"**.
4. **Verification:** Memory item appears in list.
5. Toggle consent switch to **OFF**.
6. **Verification:** Memory items are immediately cleared and future storage is rejected.

---

### Test 8: Phase 7 — Adaptive Routing & Privacy Modes
1. Test command *"open settings"* -> Routes to **Route A (Rules)**.
2. Load LLM model, ask complex question -> Routes to **Route B (Local LLM)**.
3. Enable `LOCAL_ONLY` privacy mode -> Route C (Online) is strictly disabled, even with network enabled.
4. Unload model and ask complex question offline -> Routes to **Route D (Refusal/Explanation)**.

---

### Test 9: Phase 8 — 90-Run Pilot Benchmark Execution
1. Tap **"Run Evaluation Suite"** in Phase 8 section.
2. **Verification:** Runs 10 commands × 3 reps across 3 conditions (Quiet Online, Quiet Offline, Noisy Offline).
3. Evaluates TSR, OCR, AFR, VR, Latency, and Memory.
4. Exports results to `appContext.filesDir/benchmark_eval_results.csv`.
