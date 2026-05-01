# Superpowers Multi-Spec Prompt Pack

This document has two audiences:

- **Human reads**: the guide sections that explain when to use each prompt.
- **Agent reads**: the copied prompt block under Prompt A or Prompt B.

Do not make the user fill internal fields. The user should provide only:

- a product or feature goal for Prompt A; or
- approved spec file paths for Prompt B.

Only Prompt A and Prompt B are normal copy-paste prompts. `/goal` is an optional prefix for Prompt B, not a separate workflow. Prompt B includes the child-agent delegation instructions the Main Supervisor should use.

## Human Guide

Use **Prompt A** when approved spec files do not exist yet.

Use **Prompt B** when approved spec files already exist and should be planned and implemented.

`/goal` is optional. It can wrap Prompt B to pin the long-running objective, but Prompt B must still work without `/goal`.

Prompt B intentionally creates this three-layer execution topology:

```text
Main Supervisor
  -> Spec Plan Agent for each ready spec file
    -> subagent-driven-development leaf agents for that spec's plan tasks
```

Optional controls can be appended after the spec list only if the user already knows them:

- dependency hint: `Run spec A before spec B.`
- concurrency limit: `Use at most 2 active Spec Plan Agents.`
- final verification: `After all specs, run uv run pytest.`

If these are omitted, the agent infers them from the repo and the spec files.

## Prompt A: Generate Spec Files

Agent reads this prompt.

```text
Generate multiple approved Superpowers spec files for:

<PRODUCT_OR_FEATURE_GOAL>

Use `superpowers:brainstorming`.
Inspect the repo before proposing spec boundaries.
Decompose the goal into independent or dependency-ordered specs.
Write the spec files under the repo's default Superpowers spec directory.
Run the normal spec review loop.
Ask only for product-scope decisions that cannot be inferred.
Do not implement code.
Do not write implementation plans.
Stop after the spec files are written, reviewed, and approved.

Final response must list:
- spec file paths;
- known dependencies between specs;
- any unresolved product decisions.
```

## Prompt B: Execute Spec Files

Agent reads this prompt.

```text
Execute these approved Superpowers spec files:

- <SPEC_FILE_PATH_1>
- <SPEC_FILE_PATH_2>
- <SPEC_FILE_PATH_3>

Act as the Main Supervisor.

First read all listed spec files.
Infer dependencies, shared-file conflicts, and shared-interface conflicts.
Build dependency-safe execution waves:
- Wave 1 contains specs with no unmet dependencies.
- Later waves contain specs whose dependencies are already done.

Parallelize specs in the same wave only when they are clearly independent:
- no direct or transitive dependency;
- no overlapping owned files or tightly coupled modules;
- no competing changes to shared interfaces, schemas, migrations, codegen, or global test/build setup;
- verification failures would remain attributable.

If independence is unclear, serialize. Default to one active Spec Plan Agent unless safe parallelism is obvious or the user gives a concurrency limit.

For each ready spec, spawn one Spec Plan Agent using the delegation message below. Replace placeholders for each spec before spawning the child agent.

BEGIN SPEC PLAN AGENT DELEGATION MESSAGE

You are a Spec Plan Agent working under a Main Supervisor.
You own exactly one spec.

Spec file:
<SPEC_FILE_PATH>

Known dependencies or shared-file constraints:
<DEPENDENCIES_OR_SHARED_SCOPE>

Verification commands:
<VERIFICATION_COMMANDS_OR_INFER_FROM_REPO>

Required workflow:
1. Read the assigned spec and relevant repo context.
2. Use `superpowers:writing-plans` to create one implementation plan for this spec.
3. Save the plan to `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`.
4. Run the required plan review loop.
5. If plan review passes, run `superpowers:subagent-driven-development` on the exact plan path you created.
6. During subagent-driven execution, provide leaf agents with full task text and exact context.
7. Update plan checkboxes only after implementation and verification evidence exists.
8. Return a final rollup to the Main Supervisor.

Coordination rules:
- You are not alone in the codebase. Other agents or the user may be editing other files.
- Do not revert changes you did not make.
- Keep edits scoped to this spec unless a shared change is required.
- Use `uv` for Python and `bun` for JavaScript/TypeScript.
- Separate debug logging from production logging when adding diagnostics.
- Escalate only real blockers that the Main Supervisor must resolve.

Final rollup:
- spec file:
- status: done | blocked | partial
- plan path:
- plan review result:
- subagent-driven execution result:
- completed plan tasks:
- files changed:
- verification run:
- evidence:
- remaining risks:
- can the Main Supervisor mark this spec done: yes | no

END SPEC PLAN AGENT DELEGATION MESSAGE

Track each spec as `pending`, `planning`, `executing`, `verification`, `done`, or `blocked`.
Verify evidence before marking a spec `done`.
Continue until every listed spec is done, blocked by a real external decision, or stopped by the user.
```

## Optional `/goal` Wrapper

Human reads this section.

If Codex Goals are available, use this full `/goal` version of Prompt B. It is the same workflow as Prompt B; `/goal` only pins the long-running objective more explicitly.

```text
/goal Execute these approved Superpowers spec files:

- <SPEC_FILE_PATH_1>
- <SPEC_FILE_PATH_2>
- <SPEC_FILE_PATH_3>

Act as the Main Supervisor.

First read all listed spec files.
Infer dependencies, shared-file conflicts, and shared-interface conflicts.
Build dependency-safe execution waves:
- Wave 1 contains specs with no unmet dependencies.
- Later waves contain specs whose dependencies are already done.

Parallelize specs in the same wave only when they are clearly independent:
- no direct or transitive dependency;
- no overlapping owned files or tightly coupled modules;
- no competing changes to shared interfaces, schemas, migrations, codegen, or global test/build setup;
- verification failures would remain attributable.

If independence is unclear, serialize. Default to one active Spec Plan Agent unless safe parallelism is obvious or the user gives a concurrency limit.

For each ready spec, spawn one Spec Plan Agent using the delegation message below. Replace placeholders for each spec before spawning the child agent.

BEGIN SPEC PLAN AGENT DELEGATION MESSAGE

You are a Spec Plan Agent working under a Main Supervisor.
You own exactly one spec.

Spec file:
<SPEC_FILE_PATH>

Known dependencies or shared-file constraints:
<DEPENDENCIES_OR_SHARED_SCOPE>

Verification commands:
<VERIFICATION_COMMANDS_OR_INFER_FROM_REPO>

Required workflow:
1. Read the assigned spec and relevant repo context.
2. Use `superpowers:writing-plans` to create one implementation plan for this spec.
3. Save the plan to `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`.
4. Run the required plan review loop.
5. If plan review passes, run `superpowers:subagent-driven-development` on the exact plan path you created.
6. During subagent-driven execution, provide leaf agents with full task text and exact context.
7. Update plan checkboxes only after implementation and verification evidence exists.
8. Return a final rollup to the Main Supervisor.

Coordination rules:
- You are not alone in the codebase. Other agents or the user may be editing other files.
- Do not revert changes you did not make.
- Keep edits scoped to this spec unless a shared change is required.
- Use `uv` for Python and `bun` for JavaScript/TypeScript.
- Separate debug logging from production logging when adding diagnostics.
- Escalate only real blockers that the Main Supervisor must resolve.

Final rollup:
- spec file:
- status: done | blocked | partial
- plan path:
- plan review result:
- subagent-driven execution result:
- completed plan tasks:
- files changed:
- verification run:
- evidence:
- remaining risks:
- can the Main Supervisor mark this spec done: yes | no

END SPEC PLAN AGENT DELEGATION MESSAGE

Track each spec as `pending`, `planning`, `executing`, `verification`, `done`, or `blocked`.
Verify evidence before marking a spec `done`.
Continue until every listed spec is done, blocked by a real external decision, or stopped by the user.
```

Without `/goal`, use Prompt B normally. The workflow is the same; `/goal` only pins the long-running objective more explicitly.

## Reporting Boundary

Human reads this section.

The Main Supervisor should not receive every leaf subagent report directly.

Inside `subagent-driven-development`, leaf agents report to their direct parent, the Spec Plan Agent:

```text
Spec Plan Agent
  -> implementer subagent
  -> spec compliance reviewer
  -> code quality reviewer
```

The Main Supervisor only needs the Spec Plan Agent's final rollup and enough evidence to verify completion.
