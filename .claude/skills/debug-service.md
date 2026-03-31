# Debug Service

## Level 2 Skill: Debug a specific Clipy service

Given a service name and a description of the issue, systematically debug it.

### Input
- Service name (e.g., "ClipService", "HotKeyService", "PasteService")
- Bug description or unexpected behavior

### Steps

#### 1. Understand the Service
- Read the full service file at `Clipy/Sources/Services/{ServiceName}.swift`
- Read the Environment setup at `Clipy/Sources/Environments/Environment.swift`
- Identify how the service is initialized in `AppDelegate.swift`
- Trace the service's dependencies and injected components

#### 2. Map the Data Flow
- Identify inputs: What triggers the service? (User action, timer, notification, Rx observable)
- Identify state: What Realm models or in-memory state does it manage?
- Identify outputs: What does the service produce? (UI update, pasteboard write, notification)
- Draw the flow: input -> processing -> state change -> output

#### 3. Identify the Fault
Based on the bug description, narrow down where in the flow the issue occurs:
- **Input stage**: Is the service receiving the right triggers?
- **Processing stage**: Is the business logic correct?
- **State stage**: Is Realm being read/written correctly?
- **Output stage**: Is the result being delivered to the right place?

#### 4. Check Common Issues
- **Threading**: Realm objects accessed from wrong thread
- **Rx disposal**: Subscriptions disposed too early or not at all
- **Memory**: Retain cycles in closures (missing `[weak self]`)
- **Timing**: Race conditions between services
- **Defaults**: UserDefaults keys mismatched with Constants

#### 5. Propose Fix
- Explain the root cause
- Provide the minimal code change to fix it
- Identify if tests need to be added or updated

### Output Format
```
## Debug Report: {ServiceName}

### Data Flow
input -> ... -> output

### Root Cause
Explanation of what's going wrong and why.

### Fix
Code diff with the minimal change needed.

### Tests
Any test cases that should be added to prevent regression.
```
