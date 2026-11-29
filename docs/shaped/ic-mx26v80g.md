---
slug: ic-mx26v80g
status: shaped
followup_count: 0
tasks:
  - id: a
    title: Add the integration check file
    acceptance: [AC-1]
  - id: b
    title: Add the first stacked note
    depends_on: [a]
    acceptance: [AC-2]
  - id: c
    title: Add the second stacked note
    depends_on: [a]
    acceptance: [AC-3]
  - id: d
    title: Add the joined note
    depends_on: [b, c]
    acceptance: [AC-4]
---

# Spec: integration check

## Acceptance criteria

- **AC-1**: The file INTEGRATION_CHECK.md exists at the repository root and contains the line "ginflow integration check". Change no other file. Commit it.
- **AC-2**: The file integration-check/b.md exists and contains the line "stacked on a". Change no other file. Commit it.
- **AC-3**: The file integration-check/c.md exists and contains the line "stacked on a". Change no other file. Commit it.
- **AC-4**: The file integration-check/d.md exists and contains the line "joined b and c". Change no other file. Commit it.
