# RAJEX AI Agent — 3-Day Development Plan

Realistic roadmap for completing the essential RAJEX AI Agent prototype without breaking existing functionality.

---

## Plan Overview

```
Day 1: Phase 4 (Planner & Tool Registry) + Package Refactoring
Day 2: Phase 6 (Local Memory) + Phase 7 (Adaptive Router) + Phase 5 (Accessibility Shell)
Day 3: Phase 8 (Evaluation Benchmark Suite) + Phase 9 (Packaging & Physical Device Verification)
```

---

## Day 1: Phase 4 — Safe Action Planner & Tool Registry

* **Goal:** Turn parsed intent strings and validated JSON schemas into real, permission-checked, user-confirmed Android actions.
* **Tasks:**
  1. **Clean up directory mismatch:** Move `ActionSchemaValidator.kt` and `MiniJson.kt` to `com/rajex/app/actions/`.
  2. **Implement `ToolRegistry`:** Define allowlisted executable tools:
     * `open_app`: Launches target application package via Android `PackageManager` and `Intent.ACTION_MAIN`.
     * `device_info`: Reads and returns hardware profile information.
     * `send_message`: Formats SMS/Messaging intent with explicit confirmation requirement.
  3. **Implement `ActionPlanner`:** State machine that receives structured action requests, checks Android runtime permissions, enforces confirmation for `sensitive` actions, executes allowlisted tools, and verifies post-conditions (e.g., target app in foreground).
  4. **Implement Confirmation Dialog UI:** Compose popup/dialog displaying action details before executing sensitive operations.
  5. **Verification:** Add unit tests for `ToolRegistry` and `ActionPlanner`. Test app opening and device info execution on physical device.

---

## Day 2: Phase 6 (Local Memory) + Phase 7 (Adaptive Router) + Phase 5 (Accessibility Shell)

* **Goal:** Enable user-controlled persistent memory, resource-aware routing across decision routes, and basic UI automation capability.
* **Tasks:**
  1. **Phase 6 Local Memory:**
     * Set up SQLite/Room database for user-approved memory items, preference key-values, and execution history.
     * Add Compose UI controls to view, export, and clear stored memory.
  2. **Phase 7 Adaptive Router (`AdaptiveRouter`):**
     * Build unified orchestrator evaluating rules R1-R5:
       * R1: Check privacy setting (`local-only`).
       * R2: Route A (deterministic rule-based parser) if command supported.
       * R3: Route B (local LLM via LiteRT-LM) if model loaded and memory budget fits.
       * R4: Route C (optional online) if enabled and consented.
       * R5: Route D (refuse & explain limitation).
     * Add `ConnectivityManager` listener to detect offline state.
  3. **Phase 5 Screen Understanding (Accessibility Shell):**
     * Create `RajexAccessibilityService` skeleton for reading UI node hierarchies and masking sensitive fields.

---

## Day 3: Phase 8 (Evaluation Suite) + Phase 9 (Packaging & Verification)

* **Goal:** Automate evaluation metric collection (TSR, OCR, AFR, VR, P95 latency) and finalize release build.
* **Tasks:**
  1. **Phase 8 Automated Benchmark Harness:**
     * Implement `BenchmarkHarness` executing command set across Routes A, B, and C.
     * Record Task Success Rate (TSR), Offline Completion Rate (OCR), Action Failure Rate (AFR), Verification Rate (VR), PSS Peak Memory, and 95th Percentile Latency into CSV logs (`Table 8` template).
  2. **Physical Device Verification:**
     * Run full test suite on connected physical Android device over USB debugging.
     * Test offline execution with airplane mode enabled.
  3. **Phase 9 Final Release & Packaging:**
     * Verify clean release APK compilation (`./gradlew assembleRelease`).
     * Audit ProGuard keep rules (`rules.keep`).
     * Present final completion summary and test report.
