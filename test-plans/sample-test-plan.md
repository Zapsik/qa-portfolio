# Sample Test Plan — Mobile App Release

> Portfolio sample. A concise plan structure I adapt per project.

## 1. Objective

Verify that the release build is stable, core user flows work end to end, and no known critical or major defects remain open.

## 2. Scope

**In scope**
- Authentication (sign up, login, logout, password reset)
- Core user flows of the release
- Regression of previously fixed defects
- Compatibility on the agreed device / OS matrix

**Out of scope**
- Load and performance testing
- Third-party services beyond smoke checks of their integration points

## 3. Approach

- Manual functional testing based on requirements and acceptance criteria
- Exploratory sessions around new and changed areas
- Regression pass over core flows before release
- Bug reports with steps, environment, and recordings; fixes verified on the next build

## 4. Entry criteria

- Release candidate build is available and installable
- Test accounts and test data are ready
- Known-issues list from development is shared

## 5. Exit criteria

- All planned test cases executed
- No open critical or major defects
- Remaining minor defects reviewed and accepted for release

## 6. Risks

- Late build changes shrinking regression time
- Environment or test-data issues blocking core flows
- Mitigation: prioritise core flows first, keep a smoke checklist for quick re-runs
