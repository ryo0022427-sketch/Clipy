# Build and Test

## Level 2 Skill: Build & run tests for the Clipy project

### Steps
1. Ensure dependencies are installed:
   ```bash
   cd /home/user/Clipy
   bundle install --path=vendor/bundle
   bundle exec pod install
   ```
2. Run the test suite via fastlane:
   ```bash
   bundle exec fastlane test
   ```
3. If tests fail:
   - Parse the test output to identify failing test cases
   - Report each failure with: test name, file path, line number, and error message
   - Suggest a fix for each failure
4. If tests pass:
   - Report the number of tests run and passed
   - Report build time

### Output Format
```
Build: SUCCESS/FAILURE
Tests: X passed, Y failed, Z skipped
Duration: Xs

[If failures exist]
Failures:
- TestName (File:Line): Error description
  Suggested fix: ...
```
