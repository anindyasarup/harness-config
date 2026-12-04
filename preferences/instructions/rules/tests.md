---
paths:
  - "**/*.test.*"
  - "**/*.spec.*"
  - "**/test_*.py"
  - "**/*Tests.cs"
  - "**/*_test.go"
  - "**/test/**"
  - "**/tests/**"
---

# Tests

## Names

- Write each test name as a plain English sentence that continues the name
  of its group (a `describe` block, test class or test module), starting
  with the verb: "returns 404 when the order does not exist".
- Name the concrete inputs and outputs in the project's domain terms (its
  glossary, where one exists).
- Write out the noun a possessive refers to, or name the concrete values:
  "instead of the default prices" or "instead of 0 and 1", not "instead of
  the defaults'".
- Name a test group after the behaviour it observes (the output and the
  field or column), not after an internal function.
- Use one level of grouping until a second group of tests needs a sibling.

## Shape

- Declare the expected value first, then the actual value, then assert that
  actual equals expected. Name them `expected` and `actual`.
- Write each test's input inline, one item per line, so the test reads
  without jumping to shared constants.
- Shape test input like the data the system receives (for example a flat
  list where each item names its parent by id), and write it the same way
  in every test. Every value a test depends on appears in that test.

## Helpers

- Split a test helper into one that builds the input and one that runs the
  code under test and returns the observed value. Name each for what it
  returns.
- Put helpers below the tests that use them.
