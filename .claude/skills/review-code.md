# Review Code

## Level 2 Skill: Review Swift code for quality, safety, and consistency

Given a file path or a set of changes, perform a structured code review.

### Input
- File path(s) to review, or "staged" to review `git diff --staged`

### Review Checklist

#### 1. Clipy Conventions
- Models use `CPY` prefix
- Services use `*Service` naming
- Preference VCs use `CPY*PreferenceViewController` pattern
- Localized strings use `L10n` (not hardcoded strings)
- Assets use `Asset` references (not string literals)

#### 2. Swift Best Practices
- Proper use of `guard` for early returns
- Correct memory management (`[weak self]` in closures, no retain cycles)
- Optional handling (no force unwraps `!` outside of IBOutlets)
- Access control (`private`, `fileprivate` where appropriate)
- Value types vs reference types used correctly

#### 3. RxSwift Patterns
- Subscriptions disposed via `DisposeBag`
- No nested subscribes (use `flatMap`, `switchLatest` instead)
- Proper scheduler usage for UI vs background work
- Observable chains properly composed

#### 4. Realm Safety
- Write transactions wrapped in `realm.transaction` or `try realm.write`
- No Realm objects passed across threads
- Proper use of `ThreadSafeReference` when needed
- Migration handled for schema changes

#### 5. Security
- No hardcoded secrets or API keys
- Pasteboard data handled safely
- File paths sanitized
- No command injection vectors

#### 6. Performance
- No unnecessary main-thread work
- Image thumbnails properly cached (PINCache)
- Realm queries efficient (indexed properties used)
- No memory leaks from strong reference cycles

### Output Format
```
## Code Review: {filename}

### Issues
- [CRITICAL] Description (file:line)
- [WARNING] Description (file:line)
- [SUGGESTION] Description (file:line)

### Summary
Overall assessment and recommended actions.
```
