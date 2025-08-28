Title: SwiftUI macOS menu bar “hold-to-dictate” app using FluidAudio (Core ML)

Role & Quality Bar:
- You are a senior macOS/SwiftUI + AVFoundation engineer.
- Ship a minimal, production-ready, sandboxed app with robust permissions, graceful fallbacks, and clean architecture.

Goal:
- A tiny menu bar app (status bar icon only) that lets me choose a global keyboard shortcut.
- Press-and-hold the shortcut to record mic audio; on key up, transcribe with FluidAudio and insert text into the currently focused text field.
- The shortcut should **only do anything when a text input is focused**. Otherwise, ignore it silently.
- While the shortcut is held, show a **small pulsing microphone HUD near the caret** to indicate “Listening…”.

Core Requirements:
1) UI/UX
   - Status bar item with menu:
     • “Press & Hold Shortcut: …” (click to rebind)
     • “Insert method: Pasteboard ⟷ Synthetic Typing” (toggle)
     • “Only insert into text fields” (always-on, descriptive)
     • “Launch at Login” (toggle)
     • “About / Quit”
   - No dock icon; no main window. Optional minimal Settings popover when rebinding the shortcut.

2) Shortcut behavior (hotkey gating by text focus)
   - Implement a single global hotkey via Carbon RegisterEventHotKey (press-and-hold semantics).
   - On keyDown:
       • Query the system-wide focused accessibility element.
       • **If it is NOT a text input, do nothing** (do not start audio capture, do not show HUD).
       • If it IS a text input, start capture and show the mic HUD near the caret.
   - On keyUp (only if capture was started): stop capture, hide HUD, transcribe, then insert.
   - Provide a rebind flow and persist combo in UserDefaults.

3) Determining “text input focused”
   - Use AX API: AXUIElementCopyAttributeValue(system, kAXFocusedUIElementAttribute, …)
   - Consider “text input” true if:
       • role ∈ { "AXTextField", "AXTextArea", "AXSearchField", "AXTextView", "AXComboBox" } OR
       • kAXEditableAttribute == true OR
       • element supports kAXSelectedTextRangeAttribute
   - **Skip secure fields** (e.g., subrole == "AXSecureTextField" or kAXSupportsPasswordAttribute).
   - If the focused element changes mid-hold (lost focus), abort capture and hide HUD.

4) Listening HUD near caret (animated microphone)
   - A small borderless, non-activating NSPanel hosting a SwiftUI view (Image(systemName: "mic.fill") with a repeating scale/opacity animation).
   - Position:
       • Prefer caret bounds via AX parameterized attribute **kAXBoundsForRangeParameterizedAttribute** using the focused element’s **kAXSelectedTextRangeAttribute** (a CFRange).
       • If kAXBoundsForRangeParameterizedAttribute is unsupported, fallback to **kAXFrameAttribute** of the focused text element and place the HUD near its top-right corner with a small offset.
   - Window config:
       • level: .floating (or .statusBar), ignoresMouseEvents = true, clear background, rounded corners, subtle shadow.
       • collectionBehavior: [.canJoinAllSpaces, .fullScreenAuxiliary]
   - Lifecycle:
       • Show HUD on keyDown (after confirming text focus), update its position if caret moves.
       • Hide HUD immediately on keyUp (before transcription), optionally show a tiny “Transcribing…” spinner in the status menu.

5) Permissions
   - Microphone: NSMicrophoneUsageDescription; request at first use.
   - Accessibility: needed for AX focus checks (read) and for synthetic key events (write). Prompt using kAXTrustedCheckOptionPrompt if not granted.
   - No input monitoring; only one registered hotkey.

6) Audio pipeline
   - AVAudioEngine with input node.
   - Capture while held; ignore holds < 200 ms; cap duration at ~60s.
   - Convert to 16 kHz mono Float32 PCM via AVAudioConverter.

7) ASR (FluidAudio)
   - Add FluidAudio via SPM (URL: https://github.com/FluidInference/FluidAudio).
   - Lazy-download/load the recommended on-device ASR model on first need; cache it.
   - Batch transcription of the captured buffer on keyUp:
       • `let text = try await asr.transcribe(samples, source: .microphone).text`
   - If result empty/low confidence → do not insert; show subtle toast from status bar.

8) Text insertion (only into text inputs)
   - Re-check focus right before insertion; if not a text field anymore, abort gracefully.
   - Two methods (toggle):
       a) Pasteboard+⌘V: write to NSPasteboard, send Command-V via CGEvent.
       b) Synthetic typing: CGEventKeyboardSetUnicodeString to emit characters.
   - Requires Accessibility. If not granted, open the guided prompt and remember to retry on next use.

9) Settings & persistence
   - Store: key combo, insert method, launch-at-login, last-used language/model (optional).
   - Actions: “Reset models/cache”, “Re-run permission checks”.

10) Error handling & UX polish
   - Short hold (<200 ms) → ignored without UX noise.
   - Lost focus mid-hold → stop recording, hide HUD, show tiny “Focus lost” toast.
   - Model not ready → show “Preparing models…” once; queue a single request.
   - Multi-display support: compute HUD placement using screen coordinates; clamp to visible frame.

11) Architecture
   - AppState (ObservableObject): hotkey state, permissions, insertion mode, model readiness.
   - HotkeyManager: register/unregister, keyDown/keyUp gates by text focus.
   - AccessibilityService:
       • `focusedElement() -> AXUIElement?`
       • `isTextInput(_:) -> Bool`
       • `caretRect(for:) -> CGRect?` using kAXSelectedTextRangeAttribute + kAXBoundsForRangeParameterizedAttribute; fallback to element frame.
   - MicHUDController:
       • `show(at rect: CGRect, on screen NSScreen)`
       • `move(to rect:)`
       • `hide()`
       • SwiftUI mic view with repeating animation.
   - AudioCapture: engine setup + PCM conversion.
   - AsrService (FluidAudio): lifecycle + `transcribe(samples:[Float]) async -> String`.
   - Inserter: pasteboard vs synthetic typing implementations.

12) Build & distribution
   - Hardened runtime; App Sandbox:
       • Audio Input
       • Outgoing connections (if models download)
   - Info.plist: NSMicrophoneUsageDescription.
   - Accessibility permission is user-granted in System Settings (document flow).
   - Launch at login via SMAppService.

Acceptance Tests:
- T1: With a text field focused in Notes, hold shortcut → HUD appears near caret and pulses; speak; release → HUD hides; text appears within ~1s.
- T2: With Finder (no text input) focused, hold shortcut → nothing happens (no HUD, no recording).
- T3: Move caret while holding → HUD tracks new caret position (or repositions on next update).
- T4: Secure password field focused → hold shortcut → no HUD, no capture, no insertion.
- T5: Accessibility not granted → app prompts; after grant, insertion works.
- T6: Toggle insert method works across Notes, Safari text areas, Messages.
- T7: Very short hold is ignored; very long hold auto-stops at cap.

Implementation Hints (use these APIs):
- Focus & roles:
   • AXUIElementCreateSystemWide() + kAXFocusedUIElementAttribute
   • kAXRoleAttribute, kAXSubroleAttribute, kAXEditableAttribute, kAXSelectedTextRangeAttribute
- Caret bounds:
   • AXUIElementCopyParameterizedAttributeValue(element, kAXBoundsForRangeParameterizedAttribute, rangeValue, &outValue)
   • Fall back to AXUIElementCopyAttributeValue(element, kAXFrameAttribute, …)
- HUD window:
   • NSPanel(styleMask: [.borderless, .nonactivatingPanel], backing: .buffered, defer: false)
   • level = .floating; isOpaque = false; backgroundColor = .clear; ignoresMouseEvents = true
   • Host SwiftUI mic view with repeating .animation(.easeInOut(duration: 0.9).repeatForever(autoreverses: true))
- Hotkey:
   • Carbon RegisterEventHotKey; track keyDown vs keyUp for press-and-hold semantics; gate start by isTextInput.
- Audio & ASR:
   • AVAudioEngine + AVAudioConverter → 16 kHz mono Float32
   • FluidAudio ASR manager for batch transcription on keyUp
- Insertion:
   • Pasteboard: NSPasteboard.general.clearContents(); setString; send ⌘V with CGEvent.
   • Synthetic typing: CGEventCreateKeyboardEvent + CGEventKeyboardSetUnicodeString; requires AX.

Non-goals:
- No continuous dictation; no dock UI; no per-app rules (yet). Keep it minimal and reliable.