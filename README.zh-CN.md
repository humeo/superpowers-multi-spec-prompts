# Superpowers 多 Spec Prompt 包

这个文档有两类读者：

- **人读**：说明什么时候用哪个 prompt、复制哪一段、可选控制项什么时候有用。
- **Agent 读**：复制到 agent 会话里的 Prompt A 或 Prompt B 代码块。

不要让用户填写内部字段。用户只需要提供：

- Prompt A：一个产品或功能目标；
- Prompt B：已经批准的 spec 文件路径。

只有 Prompt A 和 Prompt B 是常规复制入口。`/goal` 是 Prompt B 的可选前缀，不是另一套工作流。Prompt B 已经包含 Main Supervisor 派发子 agent 时需要使用的 delegation message。

## 人类使用指南

当还没有 approved spec 文件时，使用 **Prompt A**。

当已经有 approved spec 文件，并且现在要把它们规划和实现时，使用 **Prompt B**。

`/goal` 是可选的。它可以包装 Prompt B，用来固定长时程目标；但 Prompt B 在没有 `/goal` 的情况下也必须能工作。

Prompt B 有意使用三层执行拓扑：

```text
Main Supervisor
  -> 每个 ready spec file 对应一个 Spec Plan Agent
    -> subagent-driven-development 为该 spec 的 plan task 创建 leaf agents
```

只有用户已经明确知道时，才把可选控制项追加到 spec 列表后面：

- 依赖提示：`Run spec A before spec B.`
- 并发限制：`Use at most 2 active Spec Plan Agents.`
- 最终验证：`After all specs, run uv run pytest.`

如果省略这些控制项，agent 应该从仓库和 spec 文件中自行推断。

## Prompt A：生成 Spec 文件

Agent 读取下面这段 prompt。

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

## Prompt B：执行 Spec 文件

Agent 读取下面这段 prompt。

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

## 可选 `/goal` 包装

人读这一节。

如果 Codex Goals 可用，可以使用下面这个完整的 `/goal` 版本。它和 Prompt B 是同一套工作流；`/goal` 只是更明确地固定长时程目标。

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

没有 `/goal` 时，正常使用 Prompt B。工作流相同；`/goal` 只是把长时程目标固定得更明确。

## 汇报边界

人读这一节。

Main Supervisor 不应该直接接收每个 leaf subagent 的报告。

在 `subagent-driven-development` 内部，leaf agents 会向它们的直接父级 Spec Plan Agent 汇报：

```text
Spec Plan Agent
  -> implementer subagent
  -> spec compliance reviewer
  -> code quality reviewer
```

Main Supervisor 只需要 Spec Plan Agent 的最终 rollup，以及足够用于验证完成状态的 evidence。
