# Add Feature

## Level 3 Skill Chain: Scaffold a new feature end-to-end

Given a feature name and description, create all necessary files following Clipy conventions.

### Input
- Feature name (e.g., "TagManager")
- Feature description (what it does)

### Step 1: Create the Service
Create `Clipy/Sources/Services/{FeatureName}Service.swift`:
- Import Foundation, RxSwift, RealmSwift as needed
- Follow the existing service pattern (see ClipService.swift, HotKeyService.swift)
- Add the service to the Environment struct in `Clipy/Sources/Environments/Environment.swift`
- Wire it up in `AppDelegate.swift` if it needs to run at launch

### Step 2: Create the Model (if needed)
Create `Clipy/Sources/Models/CPY{ModelName}.swift`:
- Prefix model class with `CPY`
- Extend Realm `Object`
- Define a `primaryKey()` override
- Add any needed properties with `@objc dynamic var`

### Step 3: Create the Preferences Panel (if UI needed)
Create `Clipy/Sources/Preferences/Panels/CPY{FeatureName}PreferenceViewController.swift`:
- Follow the `CPY*PreferenceViewController` naming convention
- Use XIB-based layout consistent with existing panels
- Register the panel in `CPYPreferencesWindowController.swift`

### Step 4: Add Localization
- Add new strings to `Resources/Localization/en.lproj/Localizable.strings`
- Run SwiftGen to regenerate `L10n` typed accessors:
  ```bash
  cd /home/user/Clipy && Pods/SwiftGen/bin/swiftgen
  ```

### Step 5: Write Tests
Create `ClipyTests/{FeatureName}Spec.swift`:
- Import Quick, Nimble, RealmSwift
- Follow BDD style consistent with existing specs (see FolderSpec.swift)
- Test core CRUD operations and edge cases
- Use in-memory Realm for test isolation:
  ```swift
  let config = Realm.Configuration(inMemoryIdentifier: "testRealm")
  ```

### Step 6: Verify
- Run `/build-and-test` to confirm everything compiles and passes

### Output
Report all created/modified files with a summary of what was added.
