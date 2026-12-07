# How to Name Tests

## How to Name Test Cases/Functions?

One of the core idea is that a test name is the failure message. When CI goes red, the
name is the first thing you read before deciding how worried to be. A test name should
answer: *What behavior is under test, under what condition, and what we expect to
happen*. Some formulas that works well for most test cases:

- `test_<expected outcome>_when_<condition>`.
  - test_ping_succeeds_when_bound_mac_matches_pc_interface.
  - test_ping_fails_when_bound_mac_does_not_match_pc_interface.
- `test_<action>_<observable result>`.

> 🔼 You should choose a name so that if you remove the test body, you would write the
> same test again.

Small points:

- If the test has an `and` in it, I may have two tests.
- Don't use plain `is_success` or `is_failed`. The observable result should be the
  success criteria and each test should states the action and what you can observe
  afterwards.
