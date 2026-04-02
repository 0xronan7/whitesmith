---
id: "15-001"
issue: 15
title: "Add auto-work configuration option and issue-body detection"
depends_on: []
---

## Description

Add the ability to detect "auto-work" mode, which tells whitesmith to skip the task-proposal PR and instead generate tasks then immediately implement them. This task covers:

1. A new `autoWork` boolean field on `DevPulseConfig` (global CLI flag).
2. A `--auto-work` CLI option on the `run` command.
3. A helper function that checks an issue's body for a trigger string indicating auto-work.

The trigger string should be `[whitesmith:auto-work]` — if present anywhere in the issue body, the issue is treated as auto-work regardless of the global flag. The global `--auto-work` flag makes *all* issues auto-work.

## Acceptance Criteria

- `DevPulseConfig` has an `autoWork: boolean` field (defaults to `false`).
- `whitesmith run --help` shows the `--auto-work` option with a description like "Skip task PR and directly implement tasks".
- `--auto-work` sets `config.autoWork = true`.
- A new exported function `isAutoWork(config: DevPulseConfig, issue: Issue): boolean` returns `true` when:
  - `config.autoWork` is `true`, OR
  - the issue body contains the string `[whitesmith:auto-work]` (case-insensitive).
- Unit tests cover both trigger paths (global flag and issue body string).
- No orchestrator behavior changes yet — that is task 15-002.

## Implementation Notes

### 1. `src/types.ts`

Add to `DevPulseConfig`:

```ts
/** Skip task PR and directly implement (auto-work mode) */
autoWork: boolean;
```

### 2. `src/cli.ts`

Add to the `run` command options (after existing options):

```ts
.option('--auto-work', 'Skip task PR and directly implement tasks')
```

And in the config construction:

```ts
autoWork: opts.autoWork ?? false,
```

### 3. `src/auto-work.ts` (new file)

```ts
import type { DevPulseConfig, Issue } from './types.js';

const AUTO_WORK_MARKER = '[whitesmith:auto-work]';

/**
 * Determine if an issue should use auto-work mode
 * (skip task PR, generate tasks and implement directly).
 */
export function isAutoWork(config: DevPulseConfig, issue: Issue): boolean {
  if (config.autoWork) return true;
  return issue.body.toLowerCase().includes(AUTO_WORK_MARKER.toLowerCase());
}
```

### 4. Tests

Add a test file `test/auto-work.test.ts` that verifies:
- Returns `true` when `config.autoWork` is `true`.
- Returns `true` when issue body contains `[whitesmith:auto-work]`.
- Returns `true` when issue body contains `[WHITESMITH:AUTO-WORK]` (case-insensitive).
- Returns `false` when neither condition is met.
