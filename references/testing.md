# Testing Reference

## Table of Contents
1. [AI Execution Rules](#ai-execution-rules)
2. [Prerequisites](#prerequisites)
3. [The ONE Real Device UI Test](#the-one-real-device-ui-test)
4. [Non-UI Integration Tests](#non-ui-integration-tests)
5. [Seeds-Based Testing](#seeds-based-testing)
6. [Device Log Streaming](#device-log-streaming)
7. [Screenshot-Driven Verification](#screenshot-driven-verification)
8. [Post-Test Review Checklist](#post-test-review)
9. [Fix Strategy](#fix-strategy)
10. [Troubleshooting](#troubleshooting)
11. [After Tests Pass](#after-tests-pass)

---

## AI Execution Rules

When running `xcodebuild` commands:

1. Always use test timeouts: `-test-timeouts-enabled YES -maximum-test-execution-time-allowance 120`
2. If stuck, check log: `tail -50 /tmp/test-output.log`
3. Kill stuck process: `pkill -f "xcodebuild.*test"`

**After ANY code change, a build-only check is NEVER sufficient.** You must:
1. Run unit tests — fix before proceeding
2. Run UI test on real device
3. Extract screenshots with `xcparse`
4. Review EVERY screenshot
5. Fix & iterate

## Prerequisites

### Required Tools
```bash
brew install chargepoint/xcparse/xcparse   # screenshot extraction
brew install xcresultparser                 # AI-friendly test output
brew install libimobiledevice               # device log streaming
```

### Device Setup
1. Connect iPhone via USB
2. Trust the computer on the device
3. Device must be unlocked during test execution
4. Device registered in Apple Developer account

### List Available Devices
```bash
xcrun xctrace list devices 2>&1
```
Look for physical devices under `== Devices ==` (not Simulators).
Format: `DeviceName (iOS Version) (Device-UUID)`

For just physical devices:
```bash
xcrun xctrace list devices 2>&1 | sed -n '/== Devices ==/,/== Simulators ==/p' | grep -E "\(" | grep -v "^==" | grep -v Simulator
```

### Verify Project Signing
Ensure `project.yml` has `DEVELOPMENT_TEAM` set. After changes: `xcodegen generate`.

## The ONE Real Device UI Test

There is exactly ONE UI test file: `CompleteFlowTests.swift`. It's a smoke test that verifies the app works end-to-end.

### Test Structure
```swift
final class CompleteFlowTests: AIFriendlyUITestCase {
    func test_CompleteFlow() {
        // Step 1: App launches, title visible
        // Step 2: Settings configured and saved
        // Step 3: Feature interaction with screenshots at each state
        // Step 4: Navigation and return to main screen
        // Screenshot at EVERY step
    }
}
```

### Running the UI Test
Start device log streaming BEFORE running the test.

```bash
rm -rf /tmp/test-results.xcresult /tmp/test-output.log /tmp/test-screenshots

xcodebuild test \
  -project [AppName].xcodeproj \
  -scheme [AppName] \
  -destination 'platform=iOS,id=DEVICE_UUID' \
  -only-testing:[AppName]UITests/CompleteFlowTests/test_CompleteFlow \
  -resultBundlePath /tmp/test-results.xcresult \
  -allowProvisioningUpdates \
  -test-timeouts-enabled YES \
  -maximum-test-execution-time-allowance 180 \
  2>&1 | tee /tmp/test-output.log
```

### Handling System Permission Dialogs
```swift
let springboard = XCUIApplication(bundleIdentifier: "com.apple.springboard")

// Photo library permission
for label in ["Allow Full Access", "Allow Access to All Photos", "OK"] {
    let btn = springboard.buttons[label]
    if btn.exists { btn.tap(); break }
}

// Face ID dialog (dismiss)
for label in ["取消", "Cancel"] {
    let btn = springboard.buttons[label]
    if btn.exists { btn.tap() }
}
```

### Testing Gestures
XCUITest blocks during gesture execution — you cannot screenshot mid-gesture.
- Use `element.press(forDuration:)`, then screenshot after release
- For result states, use a test-only TextField gated by `--uitesting` launch arg
```swift
if isUITesting {
    TextField("Test context", text: $viewModel.additionalUserContext)
        .accessibilityIdentifier("testVoiceContextInput")
}
```

### Debug State Label Pattern
Add invisible labels to read ViewModel state in tests:
```swift
.overlay(alignment: .topTrailing) {
    Text("state:\(String(describing: viewModel.state))")
        .font(.system(size: 8))
        .foregroundColor(.clear)
        .accessibilityIdentifier("debugStateLabel")
        .accessibilityLabel("state:\(String(describing: viewModel.state))")
}
```

## Non-UI Integration Tests

Run on simulator, fast, no device needed.

```bash
xcodebuild test \
  -project [AppName].xcodeproj \
  -scheme [AppName] \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:[AppName]Tests \
  2>&1 | tee /tmp/unit-test-output.log
```

### Test Organization
```
[AppName]Tests/
├── ViewModels/          # State transitions, UI logic
├── Services/            # API request/response formatting
├── UseCases/            # Business logic
└── Repositories/        # Data persistence
```

## Seeds-Based Testing

Tests use a shared `Seeds/` folder. Same `DependencyContainer` for production and tests with builder pattern.

```swift
let container = DependencyContainer.create()
    .withCoreDataStack(InMemoryCoreDataStack())
    .withAPIConfiguration(.local)

@MainActor
struct TestSeeds {
    static func createTestNote(using container: DependencyContainer,
                                content: String = "Test") async throws -> Note {
        try await container.noteRepository.create(content: content, folderId: nil)
    }
}
```

**Rules:**
- Only Seeds call repository functions directly
- Tests assert on ViewModel state, not repository state
- Seed data must be deterministic (fixed UUIDs, dates)
- ViewModels created via DependencyContainer

## Device Log Streaming

`print()` does NOT appear in device logs. Use `os_log`:

```swift
import os.log
private let myLog = OSLog(subsystem: "com.myapp.app", category: "MyCategory")
os_log("Message: %{public}@", log: myLog, type: .default, someString)
```

**Key rules:**
- `%{public}@` for strings (default is redacted)
- `%d` for integers
- `.error` type for errors

### Streaming During Tests
```bash
# Start BEFORE test
idevicesyslog -u DEVICE_UUID -m "MyApp" > /tmp/device-logs.txt 2>&1 &
echo "SYSLOG_PID=$!"

# Run test...

# After test, read logs
cat /tmp/device-logs.txt
kill $SYSLOG_PID
```

## Screenshot-Driven Verification

Screenshots are the primary verification mechanism. Name them descriptively so the sequence tells a story.

```bash
mkdir -p /tmp/test-screenshots
xcparse screenshots /tmp/test-results.xcresult /tmp/test-screenshots
ls -1 /tmp/test-screenshots/ | sort
```

After extraction, read EVERY screenshot to verify:
- Correct screen showing
- Elements rendered properly (not blank/overlapping)
- Text readable, not truncated
- No unexpected errors or alerts

### Parse Results for AI
```bash
xcresultparser -o md /tmp/test-results.xcresult > test-summary.md
xcresultparser -o junit /tmp/test-results.xcresult > junit.xml
```

## Post-Test Review

After EVERY UI test run:

### A: Review ALL Screenshots
Extract and visually inspect every screenshot.

### B: Check Crash Reports (on failure)
```bash
mkdir -p /tmp/crashlogs
idevicecrashreport -u DEVICE_UUID -e /tmp/crashlogs
ls -lt /tmp/crashlogs/ | grep -i "[AppName]" | head -5
```

Key crash report fields: `termination.details`, `exception.type`, `faultingThread`.

### C: Check Device Logs
```bash
grep -i "error\|fail\|success\|state" /tmp/device-logs.txt | tail -50
pkill -f idevicesyslog 2>/dev/null
```

### D: Check Test Output
```bash
grep -E "(error|Error|ERROR|failed|Failed|FAILED)" /tmp/test-output.log
```

## Fix Strategy

When a bug is found:
1. Identify root cause, not just symptom
2. Search for the same pattern in ALL test files
3. Fix ALL occurrences at once
4. Re-run failed test to verify
5. Run full batch for regressions

### Reproduce UI Errors with Non-UI Tests First
1. Identify root cause from screenshots/logs
2. Write a non-UI test reproducing the issue
3. Fix code, verify non-UI test passes
4. Re-run UI test for end-to-end confirmation

## Troubleshooting

| Problem | Fix |
|---------|-----|
| System dialog crashes app | Pre-grant permission or handle via springboard |
| Element type mismatch | Use `app.descendants(matching: .any)["id"]` |
| Face ID blocks access | Dismiss dialog, pre-authorize on device |
| NSPhotoLibraryUsageDescription missing | Add to main app's Info.plist |
| accessibilityIdentifier propagates to children | Add `.accessibilityElement(children: .contain)` before `.accessibilityIdentifier()` |
| Nested accessibility containers hide children | Only use `.accessibilityElement(children: .contain)` on outermost container |
| API DTO decoding errors | Make non-essential fields optional, check for error field first |
| Signing errors | Add `DEVELOPMENT_TEAM` to project.yml, run `xcodegen generate` |
| Device not found | Check connection, unlock device, trust computer, verify UUID |
| Keychain password prompt | `security unlock-keychain ~/Library/Keychains/login.keychain-db` |
| Test timeout | Check device not in low power mode, sufficient battery |
| Keyboard covers elements | Dismiss keyboard before assertions: `app.navigationBars["Title"].tap()` |
| xcodebuild hangs | Use test timeouts, `pkill -f "xcodebuild.*test"` as last resort |

## After Tests Pass

```bash
# Install app on device
xcrun devicectl device install app --device DEVICE_UUID PATH_TO_APP.app

# Kill stale keyboard extension process
KEYBOARD_PID=$(xcrun devicectl device info processes --device DEVICE_UUID 2>&1 | grep -i "keyboard" | awk '{print $1}' | head -1)
if [ -n "$KEYBOARD_PID" ]; then
  xcrun devicectl device process terminate --device DEVICE_UUID --pid $KEYBOARD_PID
fi
```
