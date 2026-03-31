# Localize

## Level 2 Skill: Add or update localization strings

Given a string key and translations, add them to the Clipy localization system.

### Input
- String key (e.g., "preferences.tag_manager.title")
- English text (required)
- Other translations (optional: Japanese, German, Italian, Chinese)

### Steps

#### 1. Add to Localizable.strings
Add the new key-value pair to each language file:
- `Resources/Localization/en.lproj/Localizable.strings` (required)
- `Resources/Localization/ja.lproj/Localizable.strings` (if Japanese provided)
- `Resources/Localization/de.lproj/Localizable.strings` (if German provided)
- `Resources/Localization/it.lproj/Localizable.strings` (if Italian provided)
- `Resources/Localization/zh-Hans.lproj/Localizable.strings` (if Chinese provided)

Format:
```
"key.name" = "Localized text";
```

#### 2. Regenerate SwiftGen Output
Run SwiftGen to update the type-safe `L10n` accessors:
```bash
cd /home/user/Clipy && Pods/SwiftGen/bin/swiftgen
```

#### 3. Verify
- Confirm the new `L10n` accessor is generated in `Clipy/Generated/LocalizedStrings.swift`
- Show usage example: `L10n.preferencesTagManagerTitle`

### Output
Report all modified files and the new `L10n` accessor name.
