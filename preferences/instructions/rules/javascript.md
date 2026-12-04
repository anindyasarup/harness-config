---
paths:
  - "**/*.{js,mjs,cjs,jsx,ts,mts,cts,tsx}"
---

# JavaScript / TypeScript

## Style

- Prefer a functional style: pure functions, immutability, and higher-order
  functions.
- Use `const` over `let`.
- Use `const` arrow functions only. No `function` declarations, no classes.
- Pass dependencies (logger, db client, clock) into functions as arguments
  instead of importing them. Importing pure functions is fine.
- Merge arrays with `.concat()`, not spread: `a.concat(b)` not `[...a, ...b]`.
- Pass an object when a function receives dependencies or context (`log`,
  `lookup`, `config`, injected functions), or several values with no natural
  order. Factories always take an object.
- Take an object when any argument is optional.
- Destructure in the signature, mirroring the source's shape:
  `({ lookup: { latitude, longitude }, timezone })`.
- Use positional arguments for small data-in/data-out helpers where the order
  reads naturally: `shiftBy(decimal, quantity)`.
- Reach for built-ins (destructuring, array methods, `Object.fromEntries`)
  over utility-library helpers such as `radash` or `lodash`, even where the
  codebase already imports them.

## Naming

- Use `kebab-case` for file names.
- Use `camelCase` for variables and functions.
- Prefix a function that still takes its dependencies with `_`, one `_` per
  step left to apply. Each application drops one `_`, and the wired-up function
  has none:

  ```js
  const _log = ({ logger }) => (input) => logger.info(input);
  const log = _log({ logger });
  log("hello");
  ```

## Tests

- Use the `node:test` runner unless the project already uses another. Use `it`,
  not `test`.
- Tests may mutate shared fixtures in hooks, for example emptying a queue with
  `queue.length = 0` in `afterEach`.

## Tooling

- Use `pnpm` unless the project already uses another package manager.
