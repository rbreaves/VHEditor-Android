---
schema_version: 1
id: "5b04e1d4-0ebf-5de2-a3f5-70dc54dc7eaa"
project_id: "github.com/rbreaves/vheditor-android"
title: "Add real unit tests for preferences and session logic"
status: "backlog"
rank: 300
rating: 0
created_at: "2026-12-22T22:11:38Z"
updated_at: "2026-12-22T22:11:38Z"
completed_at: null
qa: "inherit"
test_result: "not_run"
depends_on: []
source: "source_review"
source_revision: "43f7c2b080216b5b5ca1a72177afe41fba152aed"
---

# Add real unit tests for preferences and session logic

The only test is the Android template addition test, and CI builds only on version tags without running tests. Add host-side unit tests for testable logic such as editor preference defaults and session bookkeeping, and run them in CI.

## Acceptance criteria

- [ ] The placeholder test is replaced by tests covering at least one preferences or session class
- [ ] A CI workflow runs the unit tests on push or pull request

## Evidence

- `app/src/test/java/vn/vhn/vhscode/ExampleUnitTest.kt`
- `.github/workflows/build-android.yaml`
