---
id: "15-001"
issue: 15
title: "Add auto-work configuration option and issue-body detection"
depends_on: []
---

## Description

Add the ability to detect "auto-work" mode, which tells whitesmith to skip the task-proposal PR and instead generate tasks then immediately implement them. This task covers:

1. A new `autoWork` enum field on `DevPulseConfig` (global CLI flag) with values: `never`, `always`, `triggered`, `ai`.
2. A `--auto-work <mode>` CLI option on the `run` command (default: `triggered`).
3. A helper function that determines whether an issue should use auto-work mode based on the configured mode and the issue body.

The modes are:
- **`never`**: Auto-work is disabled; always create a task-proposal PR.
- **`always`**: Auto-work is enabled for all issues; never create a task-proposal PR.
- **`triggered`** (default): Auto-work is enabled only when the issue body contains the trigger string `[whitesmith:auto-work]` (case-insensitive).
- **`ai`**: Auto-work is enabled when the issue body contains the trigger string OR when the AI determines from the issue content that it should work directly (e.g., the issue is phrased as a direct instruction or simple task). This uses a lightweight prompt to the configured AI model to decide.

## Acceptance Criteria

- `DevPulseConfig` has an `autoWork: AutoWorkMode` field (defaults to `'triggered'`).
- A new `AutoWorkMode` type is exported: `'never' | 'always' | 'triggered' | 'ai'`.
- `whitesmith run --help` shows the `--auto-work <mode>` option with a description like "Auto-work mode: never, always, triggered (default), or ai".
- `--auto-work <mode>` sets `config.autoWork` to the given mode.
- A new exported function `isAutoWork(config: DevPulseConfig, issue: Issue, aiDecider?: (issue: Issue) => Promise<boolean>): Promise<boolean>` returns `true` when:
  - `config.autoWork` is `'always'`, OR
  - `config.autoWork` is `'triggered'` and the issue body contains the string `[whitesmith:auto-work]` (case-insensitive), OR
  - `config.autoWork` is `'ai'` and (the issue body contains the trigger string OR the `aiDecider` callback returns `true`).
- Returns `false` when `config.autoWork` is `'never'`.
- An `aiDecider` implementation is provided that sends a lightweight prompt to the AI asking whether the issue should be directly worked on.
- Unit tests cover all four modes and their trigger paths.
- No orchestrator behavior changes yet — that is task 15-002.

## Implementation Notes

### 1. `src/types.ts`

Add new type and update `DevPulseConfig`:

```ts
/** Auto-work mode controls when whitesmith skips the task-proposal PR */
export type AutoWorkMode = 'never' | 'always' | 'triggered' | 'ai';
```

Add to `DevPulseConfig`:

```ts
/** Auto-work mode: never, always, triggered (default), or ai */
autoWork: AutoWorkMode;
```

### 2. `src/cli.ts`

Add to the `run` command options (after existing options):

```ts
.option('--auto-work <mode>', 'Auto-work mode: never, always, triggered (default), or ai', 'triggered')
```

And in the config construction:

```ts
autoWork: opts.autoWork ?? 'triggered',
```

Validate the value:

```ts
const validModes = ['never', 'always', 'triggered', 'ai'];
if (!validModes.includes(config.autoWork)) {
  console.error(`ERROR: --auto-work must be one of: ${validModes.join(', ')}`);
  process.exit(1);
}
```

### 3. `src/auto-work.ts` (new file)

```ts
import type { DevPulseConfig, Issue, AutoWorkMode } from './types.js';

const AUTO_WORK_MARKER = '[whitesmith:auto-work]';

/**
 * Check if the issue body contains the auto-work trigger string.
 */
function hasAutoWorkMarker(issue: Issue): boolean {
  return issue.body.toLowerCase().includes(AUTO_WORK_MARKER.toLowerCase());
}

/**
 * Determine if an issue should use auto-work mode
 * (skip task PR, generate tasks and implement directly).
 *
 * @param config - The whitesmith configuration
 * @param issue - The issue to check
 * @param aiDecider - Optional callback for 'ai' mode that asks the AI
 *                    whether the issue should be directly worked on
 */
export async function isAutoWork(
  config: DevPulseConfig,
  issue: Issue,
  aiDecider?: (issue: Issue) => Promise<boolean>,
): Promise<boolean> {
  switch (config.autoWork) {
    case 'never':
      return false;
    case 'always':
      return true;
    case 'triggered':
      return hasAutoWorkMarker(issue);
    case 'ai':
      // First check the marker (fast path)
      if (hasAutoWorkMarker(issue)) return true;
      // Then ask the AI
      if (aiDecider) return aiDecider(issue);
      // If no aiDecider provided, fall back to marker-only
      return false;
  }
}
```

### 4. `src/ai-decider.ts` (new file)

Provide a default `aiDecider` implementation that can be used with the `ai` mode:

```ts
import type { Issue } from './types.js';

/**
 * Build a prompt that asks the AI whether this issue should be
 * directly worked on (auto-work) or should go through the normal
 * task-proposal PR flow.
 */
export function buildAutoWorkDecisionPrompt(issue: Issue): string {
  return `You are a project management assistant. Given the following GitHub issue, determine if it should be directly worked on (auto-work) or if it should go through a task-proposal review process first.

Auto-work is appropriate when:
- The issue is a simple, well-defined task
- The issue is phrased as a direct instruction (e.g., "fix the typo in...", "add a button to...")
- The scope is small and clear
- There is low risk of misinterpretation

Task-proposal review is appropriate when:
- The issue is complex or ambiguous
- Multiple approaches are possible and should be discussed
- The scope is large or unclear
- Human review of the plan would be valuable

Issue #${issue.number}: ${issue.title}

${issue.body}

Respond with exactly one word: YES (for auto-work) or NO (for task-proposal review).`;
}
```

The orchestrator will wire up the actual AI call using the configured agent/provider when constructing the `aiDecider` callback.

### 5. Tests

Add a test file `test/auto-work.test.ts` that verifies:
- Returns `false` when `config.autoWork` is `'never'` (even with marker in body).
- Returns `true` when `config.autoWork` is `'always'` (even without marker).
- Returns `true` when `config.autoWork` is `'triggered'` and issue body contains `[whitesmith:auto-work]`.
- Returns `true` when `config.autoWork` is `'triggered'` and issue body contains `[WHITESMITH:AUTO-WORK]` (case-insensitive).
- Returns `false` when `config.autoWork` is `'triggered'` and issue body does NOT contain the marker.
- Returns `true` when `config.autoWork` is `'ai'` and issue body contains the marker (fast path).
- Returns `true` when `config.autoWork` is `'ai'`, no marker, and `aiDecider` returns `true`.
- Returns `false` when `config.autoWork` is `'ai'`, no marker, and `aiDecider` returns `false`.
- Returns `false` when `config.autoWork` is `'ai'`, no marker, and no `aiDecider` provided.
