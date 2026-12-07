# How to Write Proper Failure Messages

A failure message is read by someone with no context usually in a CI pipeline. A test
message says what behavior was being checked, and the failure message should indicate
what went wrong.

The failure message should contain answers to these questions:

1. What was expected?
2. What actually happened?
3. Where do the observer should start looking?

## Principles of Writing Failure Messages

- **Always show expected and actual**.
- Include the identifiers that locate the failure, but only include the relevant state.
- Separate test issues with system misbehaves.
