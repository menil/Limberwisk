# Technical Specification: MuteMe Flow (macOS)

## 1. Executive Summary

**MuteMe Flow** is an open-source (MIT-licensed), lightweight macOS menu bar utility that bridges physical **MuteMe** USB hardware buttons with the **Wispr Flow** AI dictation platform. The MuteMe Original is verified on hardware; Mini and legacy variants are best-effort (see section 3.1).

It provides best-effort visual LED feedback (Red for Idle, Green for Dictating; see section 4.3 for when it can drift from Wispr's real state) and supports both **Push-to-Talk (Hold-to-Speak)** and **Tap-to-Toggle (Hands-Free)** interactions out of the box using Wispr Flow's native URL scheme.

---

## 2. System Architecture & Topology

```mermaid
flowchart TD
    subgraph Hardware ["Hardware Layer"]
        MuteMe["MuteMe USB Button\n(VID: 0x3603, PID: 0x0001 verified)"]
    end

    subgraph MuteMeFlow ["MuteMe Flow Daemon (Python / PyObjC)"]
        HIDListener["USB-HID Listener\n(hidapi thread, blocking read)"]
        StateEngine["Dual-Mode State Machine\n(Edge-driven, Debounce)"]
        ProcessWatcher["Conflict Monitor\n(MuteMe.app detector)"]
        MenuBarUI["macOS Menu Bar UI\n(rumps / NSStatusBar)"]
    end

    subgraph OS_App ["macOS / Wispr Flow"]
        LaunchServices["macOS LaunchServices\n(NSWorkspace.openURLs, activates=False)"]
        WisprFlow["Wispr Flow Desktop App\n(Electron Engine)"]
    end

    MuteMe -- "Input Report (Touch State, 0.5s idle heartbeat)" --> HIDListener
    HIDListener --> StateEngine
    StateEngine -- "Output Report (LED Bytes)" --> MuteMe
    StateEngine -- "wispr-flow://start-hands-free\nwispr-flow://stop-hands-free" --> LaunchServices
    LaunchServices --> WisprFlow
    ProcessWatcher --> MenuBarUI
    StateEngine --> MenuBarUI
```

---

## 3. Hardware Specification (MuteMe USB-HID)

### 3.1 Device Identifiers
Devices are matched against an explicit list of `(VID, PID)` pairs, never a VID × PID cross-product.

| VID | PID | Model | Status |
| :--- | :--- | :--- | :--- |
| `0x3603` | `0x0001` | MuteMe Original (current generation) | **Verified** on hardware (HID usage page 9, usage 6; 8-byte input, 1-byte output report) |
| `0x3603` | `0x0002` / `0x0003` / `0x0004` | MuteMe Mini variants | Unverified, no hardware available |
| `0x20A0` | `0x42DA` / `0x42DB` | Legacy Original / Mini | Unverified, no hardware available |

Unverified pairs ship enabled but are flagged in the README until confirmed by a tester.

### 3.2 USB HID Reports
* **Input Report (Button Touch State):**
  * Read with a blocking `d.read(64, timeout_ms)` on a dedicated thread. Returns an 8-byte buffer; only `data[3]` is meaningful.
  * `data[3]` values (verified on 0x3603:0x0001):

    | Value | Meaning | Frequency |
    | :--- | :--- | :--- |
    | `0x04` | Touch begins | Once per touch |
    | `0x01` | Touch held | ~70 Hz (~14 ms) while touched |
    | `0x02` | Touch ends | Once per touch |
    | `0x00` | Idle | Heartbeat every ~0.5 s while idle |

  * A quick tap measured 123 ms (`0x04` to `0x00`); a deliberate hold measured 1.465 s.
  * **The state machine is edge-driven.** Down is `0x04`; up is `0x02`, or the first `0x00` after a non-zero value if `0x02` is missed. `0x00` alone is never a release because it is also the idle heartbeat.
  * **Watchdog:** no report of any kind for ~1.5 s means the device is gone (see hotplug target in section 8).
* **Output Report (LED Control Sequence):**
  * Transmitted via USB HID Output Report: `d.write(bytes([0x00, COLOR_CODE]))`. The leading `0x00` is the report ID that hidapi requires on macOS; the report payload itself is 1 byte.
  * **Constraint:** send exactly 2 bytes. A 3-byte write was accepted without error on hardware, so padding is not known to fault the device, but it is unspecified and must not be relied on.
  * `0x00`: Off
  * `0x01`: **Red** (Idle / Standby)
  * `0x02`: **Green** (Dictation active)
  * `0x03`: **Yellow** (Conflict / Warning)
  * `0x04`: **Blue** (Connecting / device found, Wispr Flow not running)

---

## 4. Interaction & State Machine Specification

The state machine implements **Dual-Mode Operation**. It is driven by touch **edges** (see section 3.2), never by raw report levels:
* **$T_{\text{hold}} = 350\text{ms}$**: a tunable default, stored in `UserDefaults`. The bridge implements hold/tap detection itself, so it does not depend on any Wispr Flow constant. A deliberate quick tap measured 123ms, which leaves comfortable margin.
* **$T_{\text{debounce}} = 30\text{ms}$**: a touch-down within this window of the previous touch-up is ignored. The observed sequences (`4,1…,2,0`) are clean, so this is a conservative default to be tuned during implementation.

```mermaid
stateDiagram-v2
    [*] --> IDLE : Startup / USB Connected

    IDLE --> PENDING_TOUCH : Touch Down (data[3] == 0x04, t0 = now)

    PENDING_TOUCH --> RECORDING_MOMENTARY : Still touched at t0 + 350ms (PTT Mode)
    RECORDING_MOMENTARY --> IDLE : Touch Up (Stop Sent)

    PENDING_TOUCH --> RECORDING_LOCKED : Touch Up before t0 + 350ms (Tap Mode)
    RECORDING_LOCKED --> IDLE : Next Touch Down (Stop Sent)

    note right of PENDING_TOUCH
        LED: Green
        Trigger: wispr-flow://start-hands-free
    end note

    note right of IDLE
        LED: Red
        Trigger: wispr-flow://stop-hands-free
    end note
```

### 4.1 State Definitions
1. **`IDLE`**: Hardware LED is **Red**. Wispr Flow is believed not to be recording.
2. **`PENDING_TOUCH`**: Button is touched. The app immediately dispatches `wispr-flow://start-hands-free` and turns LED **Green**. A one-shot timer fires the transition to `RECORDING_MOMENTARY` at $T_{\text{hold}}$ if the touch is still active; a touch-up first cancels it.
3. **`RECORDING_MOMENTARY` (Push-to-Talk):** User held the button past $T_{\text{hold}}$. Touch-up immediately dispatches `wispr-flow://stop-hands-free` and transitions to `IDLE`.
4. **`RECORDING_LOCKED` (Hands-Free Toggle):** User released before $T_{\text{hold}}$. The recording remains active. The next **touch-down** (not touch-up) dispatches `wispr-flow://stop-hands-free` and returns to `IDLE`; the matching touch-up is ignored.

### 4.2 Wispr Flow Command Semantics (observed on v1.6.1174)
Observed on one machine by firing the URLs through the `open -g` command-line tool, one trial per case, judged by eye and by Wispr's unified-log activity:

| Behaviour | Evidence |
| :--- | :--- |
| `start-hands-free` while already recording is a no-op | Seen directly: nothing changed on screen |
| `stop-hands-free` while idle is a no-op | **Inferred** only: no log activity, nothing seen |
| `stop-hands-free` ~100ms after `start-hands-free` is honoured; Wispr starts and stops cleanly (a visible flicker) with no stuck recording | Seen directly |
| Wispr does not take focus | **Soft**: "I think the window stayed at front" |

**Hard gate before implementation:** the table above was produced with the `open -g` tool, not the `NSWorkspace.openURLs` API (`activates=False`) that section 2 mandates, and from a single trial per case. Implementation does not start until a spike has repeated these cases through the real API and recorded the results here:
1. start while recording, stop while idle, and a stop ~100ms after a start behave as in the table;
2. Wispr does not take focus, checked explicitly against the frontmost application before and after each dispatch;
3. a longer recording still transcribes correctly after a quick start/stop;
4. each case is repeated at least 10 times to rule out one-off results.

If the spike contradicts the table, this section and the state machine are revised before any code is written. Until the spike passes, treat every row above as unconfirmed.

Consequences:
* The originally proposed latch guard (delaying an early stop) is not needed for correctness and was removed from the design, along with its timer and the extra lifecycle paths it required. Re-add it only if testing on the real app shows dropped stops.
* If the idempotence findings hold, the bridge may re-send the command matching its own state (for example, a stop on every return to `IDLE`) to resync after drift.
* The URL scheme is undocumented. A regression run against the real app is required before each release (section 8).

### 4.3 State Drift
The channel to Wispr is one-way, so the LED reflects **button state**, not Wispr's actual state. Drift happens when Wispr is toggled by its own hotkey, stops on its own (silence or time limit), or is not running. v1 accepts best-effort accuracy and relies on idempotent commands to recover on the next touch. Polling Wispr for real state is out of scope for v1.

### 4.4 Wispr Flow Not Running
Dispatching a `wispr-flow://` URL launches Wispr Flow if it is not running, which would be an unexpected side effect of touching a mute button. Therefore:
* Wispr Flow's presence is tracked via a startup check with `NSRunningApplication.runningApplicationsWithBundleIdentifier:` (a class method of `NSRunningApplication`, not `NSWorkspace`; bundle identifier `com.electron.wispr-flow`, read from the installed app's `Info.plist`) plus two live signals: key-value observation (KVO) of `NSWorkspace.runningApplications`, which reports launches only, and `NSWorkspaceDidTerminateApplicationNotification`, which reports quits.
* `NSWorkspaceDidLaunchApplicationNotification` is deliberately **not** relied on. macOS decides whether to post it at the moment an app finishes launching, and only for apps that are regular (`NSApplicationActivationPolicyRegular`) at that moment. Wispr Flow is `LSUIElement`: it finishes launching as an accessory app and promotes itself to regular about 120 ms later, so no launch notification is ever posted for it. Its quit notification still arrives, because it is regular by then. This was observed with Wispr Flow 1.6.1583, and it is exactly what its auto-updater's relaunch does; without the KVO signal the LED stays Blue until Limberwisk is restarted. EnviousWispr happens to become regular at the instant it finishes launching, so its notification works, but that is timing rather than a guarantee. The `runningApplications` KVO fires for both.
* A "not running" answer to a query made on a KVO change is **ignored** (and logged). The log of an installed 0.3.1 showed such answers while the same Wispr Flow process kept running, leaving the LED Blue until another app started or quit. The cause is unknown. The trade-off: a quit that posts no terminate notification goes unnoticed, and the next touch relaunches Wispr Flow.
* While it is not running, **touches are swallowed** (no URL is dispatched) and the LED shows **Blue**.
* The presence is re-queried on each signal rather than inferred from it (a second copy quitting must not read as "not running"), and observers are registered before the first check so no launch is missed. `runningApplications` changes whenever any application on the Mac starts or quits, so the presence reports only changes of its own state, not every signal.
* A small race remains: if Wispr quits in the instant between the notification and a dispatch, that dispatch relaunches it. The window is microseconds and the consequence mild, so it is accepted.
* When it launches, the LED returns to **Red** (`IDLE`). If it quits while a recording state is active, the state machine returns to `IDLE` and the LED shows Blue.

### 4.5 Lifecycle and Edge Cases
| Situation | Behaviour |
| :--- | :--- |
| Device unplugged during a recording state | Send `stop-hands-free`, return to `IDLE`, show "not connected" in the menu |
| App quits (menu Quit, SIGTERM) while recording | Send `stop-hands-free` before exit, LED to Red. A hard crash cannot guarantee this; the next touch resyncs (section 4.3) |
| Device opened while the finger is already down (a `0x01` with no preceding `0x04`) | Ignore until a `0x00` or `0x02` is seen, then require a fresh `0x04` |
| Touch-down within $T_{\text{debounce}}$ of the previous touch-up | Ignored |
| Missing `0x02` | The first `0x00` after non-zero input is treated as the up edge (section 3.2) |
| System sleep / wake | Close the device on sleep; on wake, re-open, send `stop-hands-free`, set LED to Red |

### 4.6 Threading Model
* **HID thread:** one background thread owns the `hid.device`, performs blocking `read(64, timeout_ms)` and all LED writes. It never touches AppKit.
* **Main thread:** owns rumps/AppKit, menu state, and `NSWorkspace` URL dispatch.
* **State machine:** runs on the main thread. The HID thread forwards decoded edge events (`DOWN`, `UP`, `DISCONNECTED`) to it via the main run loop, and the state machine posts LED requests back to the HID thread through a queue. This keeps all state transitions single-threaded and the hold timer a plain main-loop timer.
* **`hidapi` must be imported on the main thread.** On macOS the `hid` module initialises its HID manager on the importing thread's run loop, and the interpreter's exit hook then tears it down from the main thread; importing it first on a worker thread crashes the process at exit (SIGTRAP in `CFRunLoopRemoveSource`, reproduced 6 of 6 times; 0 of 6 when imported on the main thread). The app preloads it at startup before starting the HID thread, and the adapter refuses a first import off the main thread.
* **Gesture timing uses the time the HID thread saw each event**, not the time the main thread got to it. Tap versus hold is decided by how long the finger was actually down (`up - down >= T_hold`), and the hold timer only promotes to push-to-talk early. A busy main thread therefore cannot turn a quick tap into a hold.
* **Timers and main-thread posts run in the common run-loop modes** (`NSRunLoopCommonModes`, and the main operation queue), so they keep firing while a menu is open (event-tracking mode).
* The extra hop is expected to cost well under the 25ms dispatch goal (section 8); measure it, since the goal is unproven.

### 4.7 URL Dispatch Failure
`NSWorkspace.openURLs` completes asynchronously and reports an error through its completion handler. Wispr Flow being absent or not running is handled before dispatch by section 4.4, so this path covers genuine API failures only.
* **No automatic retry and no timeout.** A reported error means the command was not delivered; no success is assumed.
* **Start fails:** return to `IDLE`, flash the LED **Yellow** for ~1s then **Red**, set the menu status to `Status: Wispr command failed`, and log the error.
* **Stop fails:** still return to `IDLE` (the user's intent is to stop), apply the same Yellow flash, status and logging, and set a `pendingStop` flag. Because stop is idempotent (section 4.2), the next touch-down re-sends `stop-hands-free` before handling the touch.
* Three consecutive failures keep the menu status on the error until a dispatch succeeds, so a persistent problem stays visible.
* **Completions are matched to what they belong to.** Results can arrive late and out of order, so each command is numbered and each recording has a generation: a late START failure only abandons the recording it started, a stop that failed after Wispr quit is not repeated, and an older stop's success does not erase a newer stop's failure.
* A dispatcher that raises synchronously is treated as a failed dispatch (delivered asynchronously, so the state machine is never re-entered mid-transition).
* **Quitting is terminal.** After the final stop is sent the state machine ignores everything, so a touch during the shutdown drain cannot start a new recording and a failed final stop cannot repaint the LED. The app waits (bounded) for that stop's completion before exiting.

---

## 5. Conflict Resolution & Process Monitoring

Because the official MuteMe companion app attempts exclusive USB-HID communication and resets LEDs:
1. **Detection:** One startup check with `NSRunningApplication.runningApplicationsWithBundleIdentifier:`, then `NSWorkspace` launch/terminate notifications, for the official app. Its bundle identifier has not been confirmed (the app is not installed on the development machine), so until it is, matching falls back to the process names `MuteMe` and `MuteMe-Client`; the identifier must be filled in from a real install before release. There is no polling loop, which keeps idle CPU near zero and avoids races during app startup and shutdown. Matching on display name alone is fragile, which is why the identifier matters.
2. **UI Indication:** If detected, the menu bar title displays `🎙️⚠️` with a menu item:
   `"⚠️ Official MuteMe app is running (click to quit)"`. Clicking opens a confirmation that names each app and its bundle identifier, then requests a polite `terminate()` of exactly the apps that were shown (never a fresh lookup, never a force kill).
3. **LED Indication:** The hardware LED shifts to **Yellow** until the conflict is resolved. Yellow has priority over Red and Green.

### 5.1 Other States and Error Handling
| Condition | Menu status | LED |
| :--- | :--- | :--- |
| Device not connected (no report for ~1.5s) | `Status: MuteMe not connected` | n/a |
| Official MuteMe app running | `Status: Official MuteMe app is running`, title `🎙️⚠️`, plus the quit row | Yellow |
| A Wispr command failed | `Status: Wispr command failed` (for the ~1s flash, and persistently after three failures in a row) | Yellow flash |
| Device connected, Wispr Flow not running (touches swallowed, section 4.4) | `Status: Wispr Flow not running` | Blue |
| Device cannot be opened (for example a missing permission in a signed bundle, see section 7.2) | `Status: Cannot open device` | Yellow |
| System sleep / wake | Re-open the device and resync LED to `IDLE` on wake | Red |
| Multiple MuteMe devices | First device wins in v1; others are ignored | n/a |

When several conditions hold, the menu shows the most useful one, in this order: command failed, official app running (it is also the likely reason the device will not open), cannot open, not connected, Wispr not running, then dictating or ready. The LED follows its own priority (section 4): yellow conditions, then blue, then green, then red.

---

## 6. Menu Bar Interface (`rumps`)

The app runs with `LSUIElement = True` (no Dock icon), presenting a native macOS menu bar item:

```
[🎙️ MuteMe Flow]
├── Status: Ready (MuteMe connected)
├── ⚠️ Official MuteMe app is running (click to quit)   [shown only during a conflict]
├── Mode: Dual (Tap to Toggle / Hold for PTT)
├── Hold Threshold  ▸ 250 / 350 / 500 ms
├── -----------------------------------
├── Start at Login [✓]            (SMAppService, macOS 13+; installed app only)
├── Copy Diagnostics
├── Documentation & Help          (opens the GitHub README)
├── -----------------------------------
└── Quit MuteMe Flow
```

* **Settings:** the hold threshold is stored in `UserDefaults` and applies from the next gesture. Start at Login is held by the system (`SMAppService`) rather than by the app, and is offered only when running as the packaged app: from source the "main app" is the Python interpreter, and registering that would add a login item nobody asked for.
* **Quitting:** the menu item, `SIGTERM`/`SIGINT` and the system's terminate notification all follow the same orderly path (stop any recording, red LED, then exit). A quit that arrives while another is mid-shutdown waits for it rather than terminating the process early, and every shutdown step runs even if an earlier one fails. A second signal restores the default action, so a hung app can still be killed. The app installs its signal handlers and a light 2 Hz wake-up timer, because a Cocoa run loop otherwise never returns control to the interpreter to run them.
* **Responsiveness:** menu refreshes are posted to run after the current state transition (merged when several arrive together), so a slow or failing UI update can neither delay the Wispr command nor abort a state change. The login-item status is read at startup and after a change, not on every refresh. Start at Login sends a login item that is awaiting approval to System Settings instead of re-registering it.
* **Logging:** a rotating file at `~/Library/Logs/MuteMe Flow/muteme-flow.log` (plus stderr) records device connect/disconnect, state transitions, command failures and errors, but never audio or dictated text, which the app never sees. A file is used instead of `os.Logger` because Python cannot call the `os_log` macros, and a bundled app has no usable stderr. **Copy Diagnostics** replaces the home folder in log lines with `~` (the text is meant for public bug reports) and puts app version, macOS version, Wispr Flow version, device VID/PID and the recent log lines on the clipboard, to make Wispr-compatibility breaks reportable.

---

## 7. Packaging & Distribution Specification

### 7.1 Tech Stack
* **Runtime:** Python 3.14+ (the current dev machine has 3.14.2). `py2app` 0.28.10 builds a working bundle on 3.14; the universal2 caveats for `hidapi` are in section 10.1.
* **Core Libraries:** `hidapi` (import name `hid`), `rumps` + `PyObjC` (menu bar, `NSWorkspace` URL dispatch, `ServiceManagement`).
* **Minimum macOS:** 13 (for `SMAppService`).
* **Packager:** `py2app` generating a standalone universal `.app` bundle.

### 7.2 Release Artifact
* `scripts/build_app.sh` and `scripts/make_dmg.sh` build `MuteMe-Flow-<version>.dmg` (no spaces, because GitHub rewrites them in asset names) containing `MuteMe Flow.app` and an `/Applications` symlink. Pushing a `v*` tag runs `.github/workflows/release.yml`, which builds on a macOS runner and creates a **draft** release for a person to publish; the tag must equal the code's version. See `docs/releasing.md` for how, including the secrets and their scoping.
* `build_app.sh` fails if any native binary in the bundle is single-architecture, and builds the universal2 `hidapi` wheel from source.
* **Signing and notarization:** the app is signed with a Developer ID certificate and notarized in CI. An unsigned build is blocked by Gatekeeper and forces a right-click-Open workaround, so "zero terminal interaction" holds only for signed releases. If no Developer ID is available, v1 ships ad-hoc signed with that workaround documented (verified: Gatekeeper reports such a build as `rejected`, so the right-click-Open step is needed on a downloaded copy). The signing script was run with an ad-hoc identity: every native library in the bundle was signed with the hardened runtime (not just the top level, which `codesign --deep` would have done), and the app launched, attached the device and quit cleanly under it, so the entitlements in `packaging/entitlements.plist` suffice for Python, PyObjC and hidapi. The notarization script and signing with a real Developer ID have **never been run**, since no certificate was available; expect to iterate on them.
* **Input Monitoring:** a plain Python process, and then the ad-hoc-signed packaged app, opened the device and kept receiving reports on the development Mac (macOS 26) without any permission prompt. Behaviour of a Developer-ID-signed build is untested and remains a release risk: if a grant is ever required it is tied to the signing identity, so a re-signed build may lose it.

---

## 8. Requirements Traceability & Non-Functional Goals

| Requirement | Target | Release gate | Verification Method |
| :--- | :--- | :--- | :--- |
| **Response Latency** | Touch to URL dispatch < 25ms | **Blocks release** if p95 > 50ms; between 25 and 50ms is accepted and tracked | High-resolution timestamps from the `0x04` report to the `NSWorkspace.openURLs` call, including the thread hop in section 4.6. Dispatch uses `NSWorkspace`, not an `open` subprocess. Measured: see section 10.1 (software path p95 2.1 ms). |
| **Memory Footprint** | < 50 MB footprint (revised from 45 MB: measured 44-48 MB, see section 10.1) | Informational, never blocks a release | `scripts/measure_idle.py` on the packaged app (footprint is what Activity Monitor shows as Memory; resident size also counts shared system frameworks) |
| **CPU Utilization** | < 0.2% CPU when idle | Informational, never blocks a release | Blocking `read(timeout)` on a dedicated thread; the device emits ~2 reports/s idle and ~70/s while touched. While no device is plugged in the app polls twice a second; enumerating only the known vendor IDs measured 0.19% of one core, against 1.6% for listing every HID device. Measured 0.12-0.13% (see section 10.1). |
| **Hotplug Support** | Reconnection < 1.5s after cable replug | **Blocks release** if reconnection takes > 3s or never recovers | Heartbeat watchdog and the fake-device reconnect tests, then `scripts/measure_hotplug.py` (needs a person to unplug and replug the button; all 20 cycles must be measured) |
| **Wispr compatibility** | `start`/`stop-hands-free` semantics in section 4.2 hold | **Blocks release** | Manual regression against the installed Wispr Flow before each release, since the URL scheme is undocumented |

### 8.1 Test Strategy
* The HID layer sits behind an interface so CI can run the state machine against a **fake device** that replays recorded `data[3]` sequences (tap: `4,1×7,2,0`; hold: `4,1×100,2,0`; idle heartbeat `0` every 0.5s).
* The URL dispatcher is an injectable interface so tests assert on commands sent without touching Wispr Flow.
* Hardware and Wispr integration tests are manual and documented, not part of CI.

### 8.2 Known Risks
* Wispr Flow's URL scheme is undocumented and may change; pin and document the tested version range (verified: 1.6.1174) and surface a clear error when commands have no effect.
* Mini and legacy device IDs are unverified (section 3.1).
* Devices are trusted by VID/PID alone, so any USB device presenting a listed pair can inject touches. This needs physical access and is accepted for a desktop button, but the listed pairs should stay explicit (section 3.1).
* `rumps` 0.4.0 is old and lightly maintained; the menu bar layer is thin enough to replace with PyObjC directly if it breaks on a future macOS.
* Signed-bundle Input Monitoring behaviour is untested (section 7.2).

---

## 9. Licensing

* The project is released under the **MIT License** (`LICENSE` at the repository root).
* Bundled dependencies (`hidapi`, `rumps`, PyObjC, `py2app`) must have licenses compatible with MIT redistribution; verify when the dependency list is frozen.

---

## 10. Open Questions

1. Do the section 4.2 command semantics hold when dispatching through `NSWorkspace.openURLs` with `activates=False`, and does it keep focus? (Hard gate before implementation, see section 4.2.)
2. Does a Developer-ID-signed, notarized `.app` bundle need an Input Monitoring grant to read the device, and does it survive re-signing? (An ad-hoc-signed bundle needed none; see section 7.2.)
3. ~~Do `py2app` and a universal2 `hidapi` wheel work on Python 3.14?~~ Resolved, see section 10.1.
4. Do the Mini variants and legacy `0x20A0` devices behave like the verified `0x3603:0x0001` (report layout, LED codes)?
5. How does the idle heartbeat behave when the official MuteMe app is also running?
6. Is there a Developer ID certificate for signing and notarization, or does v1 ship unsigned with a documented workaround?

### 10.1 Spike Log

**Packaging spike (question 3), run 2026-10-19:** python.org Python 3.14.2 (universal2 framework build), `py2app` 0.28.10, `rumps` 0.4.0, `hidapi` 0.15.0, PyObjC 12.2.2. Source: `spikes/packaging/`.
* A minimal menu bar bundle (`LSUIElement`) builds, launches, and stays running with no crash report. The main executable, PyObjC extensions and `rumps` are universal2. **Correction:** that spike only checked that the process stayed alive. Launching the first build of the real app showed the bundle could not `import hid` (`SyntaxError: source code string cannot contain null bytes`): the spike's `packages: ["hid"]` made py2app copy the extension's binary into a `hid.py` that shadows the real module. Listing `hid` under `includes` instead fixes it, and the real app was then verified by launching it and seeing it attach the device.
* **`hidapi` 0.15.0 publishes only an arm64 wheel for cp314 on macOS**, so a bundle built from PyPI wheels is not universal: `hid.so` is arm64-only and would fail to import on an Intel Mac. Building `hidapi` from its sdist with `ARCHFLAGS="-arch arm64 -arch x86_64"` and a clean `PATH` (Apple's clang) yields a `macosx_10_15_universal2` wheel; the rebuilt bundle's `hid.so` verified universal with `lipo`. The release pipeline must build this wheel in CI (milestone 5). Fallback if that proves fragile: ship arm64-only.
* The Intel slice was verified with `lipo` only; it has never been executed.
* **Build gotchas:** `setup_requires=["py2app"]` hung while resolving; the strip step hung when a Nix-provided `strip` was first on `PATH`. The build disables stripping (`"strip": False`) and uses a clean `PATH`. py2app must also be run from a directory without `pyproject.toml` (setuptools otherwise reads its dependencies as `install_requires`, which py2app rejects), so `scripts/build_app.sh` runs it from `packaging/`.
* The real app's bundle is 55 MB on disk (build tooling and unused standard-library parts excluded) and its DMG about 30 MB. Idle memory and CPU are measured in the table at the end of this section.

**`NSWorkspace` dispatch spike (question 1, section 4.2 hard gate): not yet run.** The harness is `spikes/nsworkspace_dispatch/run.py`. It starts real dictation and needs an operator to answer prompts and to switch applications once for its focus self-test, so it is deferred to the manual test pass. Its latency column measures the time until LaunchServices confirms the hand-off, which is a lower bound for the dispatch leg of the 25ms goal, not the whole goal. Until its results are recorded here, the gate in section 4.2 is **unsatisfied**.

**Measurements (milestone 6), run 2026-10-19 on the development Mac (macOS 26, Apple Silicon, MuteMe Original attached):**

| What | Result | Gate or goal |
| :--- | :--- | :--- |
| Touch-to-dispatch, software path (`scripts/measure_latency.py`: 100 synthetic taps and 10 holds through the real HID thread, controller, state machine, main run loop and `NSWorkspace`; every command sent as the idempotent `stop-hands-free`; 120 commands, none failed) | p50 0.87 ms, p95 2.66 ms, max 8.04 ms | goal < 25 ms met; gate p95 <= 50 ms passed |
| LED latency, same run (informational) | green after touch-down: median 17.8 ms, max 35 ms. Red after release with the device silent (worst case): median 44.8 ms, max 46.1 ms | none |
| Idle CPU of the packaged app (`scripts/measure_idle.py`, 90 s, device attached, nobody touching it), two runs | 0.121% and 0.132% of a core. For history: 0.27% with a fixed 50 ms HID read timeout | goal < 0.2% met |
| Idle memory of the packaged app, two runs | footprint 45.0 and 48.0 MB; resident 102-106 MB (includes shared system frameworks) | goal revised to < 50 MB footprint |
| CPU while no device is plugged in (polling twice a second, vendor-filtered enumeration) | 0.19% | goal < 0.2% met (narrowly) |

The latency figure covers the software only: from the HID thread decoding a touch to the command having been handed to LaunchServices. It excludes the USB transfer (microseconds) and Wispr Flow's own reaction. The figure with the real button, and the hotplug gate, need a person (`docs/manual-tests.md` section 6) and are **not yet measured**.

**Read timeout design.** An idle device is read with a 250 ms timeout (4 wake-ups a second instead of 20), which is what brought idle CPU under the goal. After any touch edge the reads drop to 40 ms for a second, so the LED changes that follow a touch reach the device promptly even if the device goes quiet: with a 250 ms timeout alone, the light returning to red after a release could lag by up to 250 ms. The 250 ms bound still applies to changes with no touch behind them (Wispr quitting, an error flash ending) and to how soon the worker notices stop or pause.
