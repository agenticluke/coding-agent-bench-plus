---
name: agent-eval
description: Compare coding agents on repeatable tasks. Measure pass rate, cost, time, and repeat results.
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
---

# Agent Eval

Agent Eval is a small CLI tool for comparing coding agents, such as Claude Code, Aider, and Codex, on the same coding tasks.

It helps answer: “Which agent works best for our real work?”

Source and credit: [joaquinhuigomez/agent-eval](https://github.com/joaquinhuigomez/agent-eval). Please credit the author when sharing or changing this skill.

## Use this skill when

- You want to compare two or more coding agents.
- You are choosing a new model or tool.
- You want to check if an agent got worse after an update.
- Your team needs facts, not guesses, to choose an agent.

## Before you start

Read the project source before you install it.

Use a Git repo with a known commit. Make sure the repo has no work you could lose. Agent Eval uses separate Git worktrees, but your base repo should still be clean.

Do not use tasks that need private data, real payments, or live production systems.

## Key ideas

### Task files

Put one YAML file in `tasks/` for each task. A task says what to change and how to check the work.

```yaml
name: add-retry-logic
description: Add retry logic to the HTTP client.
repo: ./my-project
commit: "abc1234"
files:
  - src/http_client.py
prompt: |
  Add retry logic with exponential backoff to all HTTP requests.
  Allow up to 3 retries.
  Start at 1 second.
  Never wait more than 30 seconds.
judge:
  - type: pytest
    command: pytest tests/test_http_client.py -v
  - type: grep
    pattern: "retry|backoff"
    files: src/http_client.py
```

Keep `commit` fixed. The commit must exist in the repo. This lets you repeat the test later on the same starting code.

Keep prompts clear. Say what must change, what must not change, and how success should look.

### Separate worktrees

Each agent run gets its own Git worktree. This keeps one agent’s edits away from another agent’s edits.

A worktree can still fail to start if:

- The repo is not a Git repo.
- The commit does not exist.
- Git cannot create files in the target folder.
- A prior failed run left a worktree behind.

Check and clean failed worktrees before running again.

### What it measures

| Metric | What it means |
|---|---|
| Pass rate | How often the agent passes all required checks |
| Cost | API cost per task, when the agent reports it |
| Time | Real time from start to finish |
| Consistency | How often the agent passes across repeat runs |

Do not treat missing cost data as zero cost. Mark it as unavailable.

## Quick example

Create a task folder and run two agents three times each:

```bash
mkdir -p tasks
agent-eval run \
  --task tasks/add-retry-logic.yaml \
  --agent claude-code \
  --agent aider \
  --runs 3
```

Then view the report:

```bash
agent-eval report --format table
```

Example output:

```text
Task: add-retry-logic (3 runs each)

Agent        Pass Rate   Cost    Time   Consistency
claude-code  3/3         $0.12   45s    100%
aider        2/3         $0.08   38s     67%
```

A faster or cheaper agent is not always better. Choose based on the pass rate, cost, time, and the risk of failed work.

## Judge types

Use at least one check that gives the same result every time.

### Tests and commands

Use tests, builds, linters, or other fixed commands.

```yaml
judge:
  - type: pytest
    command: pytest tests/ -v
  - type: command
    command: npm run build
```

Make commands safe to run many times. Avoid commands that change shared data, call paid services, or need network access unless that is part of the task.

### Text checks

Use `grep` checks for simple required text.

```yaml
judge:
  - type: grep
    pattern: "class.*Retry"
    files: src/**/*.py
```

A text check only proves that text exists. It does not prove the code works. Pair it with a test or build check.

### Model checks

A model can review the result when a test cannot check the full task.

```yaml
judge:
  - type: llm
    prompt: |
      Check the retry code.
      It must have no more than 3 retries,
      longer waits after each retry,
      and random jitter.
```

Model checks can vary between runs. Do not use them as the only pass rule for important tasks.

## Good task design

- Start with 3 to 5 real tasks from your codebase.
- Run each agent at least 3 times.
- Fix the same commit for every task.
- Use the same prompt, task file, and judge rules for every agent.
- Include at least one fixed check, such as a test or build.
- Set a fair time limit for all agents.
- Record failed setup runs apart from failed code runs.
- Keep task files in version control.
- Check that tests do not depend on the current date, random data, or live network calls.
- Do not change task rules after seeing results. Make a new task version instead.

## Read results with care

A pass means the agent passed the judges you wrote. It does not prove the change is perfect.

If all agents fail, first check the task, the fixed commit, and the judge commands. The task may be unclear or the checks may be broken.

If one agent has one run and another has three, do not compare their pass rates as if they are equal. Run the same number of times.