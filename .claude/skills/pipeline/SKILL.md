---
name: pipeline
description: The 11-stage path every change follows, from plan to report. Use whenever a request will create or change a file, or when the user types /pipeline.
argument-hint: "[what you want built or changed]"
---

# Change pipeline

Request: $ARGUMENTS

If the request above is empty, use the change being discussed, or ask what to build.

The director runs this and gives each stage to its owner. Stages 1 to 4 run in order. After stage 4 passes, those of stages 5 to 8 that apply may run together. All of them must pass on the same final code.

Three stages use reviews that are built into Claude Code. Our agents start them and judge the result.

| # | Stage | Owner | Built-in review | Gate |
|---|---|---|---|---|
| 1 | Plan | `director` | | must pass |
| 2 | Build and self-check | `builder`, plus `docs-writer` if docs change | | must pass |
| 3 | Simplify | `builder` | `/simplify` | must run |
| 4 | Independent test | `qa-tester` | | must pass |
| 5 | Looks right on screen | `qa-tester` | | only if something visual changed |
| 6 | Real-use test | `qa-tester` | | only if it can be run end to end |
| 7 | Code review | `code-reviewer` | `/code-review` | must pass |
| 8 | Security review | `security-reviewer` | `/security-review` | only if it touches a trigger below |
| 9 | Your approval | the user | | must pass |
| 10 | Save and ship | `builder` | | must pass, only what was approved |
| 11 | Report | `director` | | always |

## The stages

1. **Plan.** Write down what "done" means, who builds it, and which of stages 5, 6 and 8 apply. Pass it on with the task, and repeat it at stage 9 so the user can compare.
2. **Build and self-check.** The builder makes the change, runs its own tests and checks for leaked secrets. If docs change, `docs-writer` works after the builder.
3. **Simplify.** The builder runs `/simplify` on the changed files, undoes anything that alters behaviour, and runs its tests again.
4. **Independent test.** The tester starts from the goal, not from the builder's report, and shows real output.
5. **Looks right on screen.** Judged from real screenshots. If no browser tooling exists, ask the user to look, and say so in the report.
6. **Real-use test.** Run it the way it will be used: a workflow with a sample payload, a script on a real-looking file. Use test systems only.
7. **Code review.** The reviewer runs `/code-review` on the changed files, checks its findings and adds its own. The verdict is APPROVE or FIX FIRST.
8. **Security review.** Triggers: logins, secrets, user input, webhooks, permissions, personal data, anything that goes online. The reviewer runs `/security-review` and checks the uncommitted files itself, because the command sees only committed work. The verdict is CLEAR or BLOCK.
9. **Your approval.** Summarise what "done" meant, the change and the evidence, name the exact action (commit, push, deploy), then stop and wait.
10. **Save and ship.** The builder does what was approved and nothing more. If stage 8 applied and a push was approved, commit first, have `security-reviewer` check the commit, and push only if it is CLEAR. If it is BLOCK, do not push: go back through stage 4 and ask for approval again. If a secret was committed, remove it from the unpushed commit itself, not in a follow-up commit, and replace the secret. Going live also needs a check afterwards and a way back. If the folder is not a git repository, there is nothing to commit: say so.
11. **Report.** The result, the proof, the files changed, and every skipped stage with its reason.

## If a built-in review does not start

- The agent starts it with the Skill tool. If that fails, the director asks the user to type the command and waits for the result.
- `/security-review` compares your work with `origin/HEAD`. If `origin` exists but the command fails with "ambiguous argument", run `git fetch origin`, then `git remote set-head origin --auto`, and try again. Otherwise `security-reviewer` does the whole review by hand, and the report says so.
- A command that will not run is never a reason to skip the stage.
- Never use the `ultra` level of `/code-review`. It runs in the cloud and can cost extra.

## When a stage fails

- Send the finding to the agent that built the work. After any fix, run **stage 4** again, then every later stage that applies, whichever stage failed.
- BLOCKED from `qa-tester` is not a pass. Remove the blocker and test again, or show the user what could not be tested and let them decide.
- If the same problem survives two fixes, stop and show the user the options.
- After a real problem, `agent-builder` writes the lesson before stage 9, so it is part of what the user approves.

## Work that is not code

- **Documents:** `docs-writer` writes, `qa-tester` runs any command nobody has run, and `code-reviewer` checks the facts. This replaces stages 3 to 7.
- **Agents, skills and `CLAUDE.md`:** `agent-builder` builds, and `code-reviewer` checks that every agent and file mentioned exists, in place of stages 3 to 7. A change to `.claude/settings.json`, or to `tools`, `allowed-tools`, `permissionMode`, `hooks` or `mcpServers` in an agent or skill, also gets stage 8.
- **A lesson** the pipeline itself asked for: `agent-builder` writes it before stage 9, and it is listed in the approval request and the report.

Stages 1, 9, 10 and 11 always stay. If a check fails, fix it and repeat the checks listed here.
