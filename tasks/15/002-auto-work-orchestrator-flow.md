---
id: "15-002"
issue: 15
title: "Implement auto-work flow in the orchestrator"
depends_on: ["15-001"]
---

## Description

Modify the orchestrator so that when an issue is detected as "auto-work" (via global flag or issue body marker), it skips the task-proposal PR entirely and instead:

1. Generates tasks (investigate phase) on a temporary/working branch.
2. Commits the task files as the **first commit** on the implementation branch.
3. Immediately implements each task on that same branch (or sequential branches per task).
4. Creates implementation PR(s) — never a task-proposal PR.

The key behavioral requirements from the issue:
- The task file should still be written to disk and included in the first commit to the PR branch (for visibility and so existing task-completion logic works).
- The branch should NOT be pushed without the task file commit.
- whitesmith should NOT create a task PR in auto-work cases.
- Labels should transition appropriately: skip `tasks-proposed` and go directly to `tasks-accepted` (or handle inline).

## Acceptance Criteria

- When `isAutoWork()` returns `true` for an issue in the `investigate` action, the orchestrator does NOT create a task-proposal PR.
- Instead, it generates tasks, then for each task (respecting dependency order):
  - Creates branch `task/<task-id>` from `origin/main`.
  - Commits the task file(s) as the first commit on the branch.
  - Runs the implement agent to do the work.
  - The agent deletes the task file as usual.
  - Pushes and creates an implementation PR.
- The issue is labeled `whitesmith:tasks-accepted` (skipping `tasks-proposed`) so reconciliation works.
- If task generation fails (no tasks produced), the issue label is cleaned up and no PR is created.
- The `decideAction()` method accounts for auto-work: when an auto-work issue is picked for investigation, the action type should allow the orchestrator to run the combined flow.
- Existing non-auto-work behavior is completely unchanged.
- Integration or unit tests verify the auto-work flow (mocked agent/provider).

## Implementation Notes

### Approach

The cleanest approach is to add a new method `autoWork(issue: Issue)` to the `Orchestrator` class that combines the investigate and implement phases. The `run()` loop should detect auto-work issues and call this method instead of `investigate()`.

### Changes to `src/orchestrator.ts`

1. **Import** `isAutoWork` from `./auto-work.js` and `buildAutoWorkDecisionPrompt` from `./ai-decider.js`.

2. **Create an `aiDecider` callback** in the orchestrator that uses the configured agent/provider to evaluate whether an issue should be auto-worked. This callback sends the prompt from `buildAutoWorkDecisionPrompt()` to the AI and parses the YES/NO response.

3. **Modify `run()` loop** — when the action is `investigate` and `await isAutoWork(this.config, action.issue, this.aiDecider)` is true, call `this.autoWork(action.issue)` instead of `this.investigate(action.issue)`. Note that `isAutoWork` is now async.

3. **New method `autoWork(issue: Issue)`**:

```ts
private async autoWork(issue: Issue): Promise<void> {
  console.log(`Auto-working issue #${issue.number}: ${issue.title}`);

  // Note: isAutoWork() has already been checked by the caller (run loop)
  // Label as investigating during task generation
  await this.issues.addLabel(issue.number, LABELS.INVESTIGATING);

  // Generate tasks on a temporary local branch (not pushed)
  const tempBranch = `autowork/${issue.number}`;
  const issueTasksDir = `tasks/${issue.number}`;

  await this.git.deleteLocalBranch(tempBranch);
  await this.git.checkout(tempBranch, { create: true, startPoint: 'origin/main' });

  const prompt = buildInvestigatePrompt(issue, issueTasksDir);
  const { exitCode } = await this.agent.run({
    prompt,
    workDir: this.config.workDir,
    logFile: this.config.logFile,
  });

  if (exitCode !== 0) {
    console.error(`Task generation failed with exit code ${exitCode}`);
    await this.issues.removeLabel(issue.number, LABELS.INVESTIGATING);
    await this.git.checkoutMain();
    return;
  }

  // Verify tasks were created
  const tasks = this.tasks.listTasks(issue.number);
  if (tasks.length === 0) {
    console.error('Agent did not create any task files');
    await this.issues.removeLabel(issue.number, LABELS.INVESTIGATING);
    await this.git.checkoutMain();
    return;
  }

  // Commit task files on temp branch (so we can cherry-pick/copy them)
  await this.git.commitAll(`tasks(#${issue.number}): generate implementation tasks`);

  // Transition labels: skip tasks-proposed, go to tasks-accepted
  await this.issues.removeLabel(issue.number, LABELS.INVESTIGATING);
  await this.issues.addLabel(issue.number, LABELS.TASKS_ACCEPTED);

  console.log(`Generated ${tasks.length} task(s), proceeding to implement`);

  // Now implement each task in dependency order
  for (const task of tasks) {
    if (!this.tasks.areDependenciesSatisfied(task)) {
      console.log(`Skipping task ${task.id} — dependencies not yet satisfied`);
      continue;
    }

    await this.git.checkoutMain();
    await this.implement(task, issue);
  }

  // Return to main and clean up temp branch
  await this.git.checkoutMain();
  await this.git.deleteLocalBranch(tempBranch);
}
```

**Important detail on task file in first commit:** The implement method currently creates the branch from `origin/main`, which won't have the task files. The task files need to be on the implementation branch for the existing completion logic to work. Two options:

**Option A (simpler):** Before calling the agent in `implement()`, copy the task files from the temp branch. This can be done by modifying `implement()` to accept an optional parameter indicating the task files should be written first.

**Option B (recommended):** In the `autoWork` method, after generating tasks, for each task:
1. Create branch `task/<task-id>` from `origin/main`.
2. Copy/write the task file(s) for this issue into the branch.
3. Commit as "tasks(#N): generate implementation tasks".
4. Then run the implement agent as normal.

This ensures the task file exists on the branch before the agent runs, and the agent will delete it as part of its work (existing behavior).

To write the task files onto the implementation branch, read the task file content from the temp branch before switching, then write it after creating the implementation branch.

### Changes to `src/prompts.ts`

No changes needed — the existing `buildImplementPrompt` and `buildInvestigatePrompt` work as-is.

### Wiring up the `aiDecider`

The orchestrator should create the `aiDecider` callback that's passed to `isAutoWork()` for `ai` mode:

```ts
private aiDecider = async (issue: Issue): Promise<boolean> => {
  const prompt = buildAutoWorkDecisionPrompt(issue);
  const { exitCode, stdout } = await this.agent.run({
    prompt,
    workDir: this.config.workDir,
    logFile: this.config.logFile,
  });
  if (exitCode !== 0) return false; // On failure, default to task-proposal flow
  return stdout.trim().toUpperCase().startsWith('YES');
};
```

Alternatively, if the agent harness doesn't easily return stdout, the AI could write the decision to a temp file that the orchestrator reads. The exact mechanism depends on the harness interface.

### Label flow for auto-work

- New issue (no labels) → `whitesmith:investigating` (during task generation) → `whitesmith:tasks-accepted` (after tasks generated, skipping `tasks-proposed`) → normal reconciliation flow.

### Edge cases

- If the agent produces tasks with dependencies, only independent tasks can be implemented in the first iteration. Dependent tasks will be picked up in subsequent iterations via the normal `implement` action (since the issue will be labeled `tasks-accepted` and tasks will be on disk after the task PR branches are merged).
- The `noPush` flag should still be respected.
