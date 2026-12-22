# Agent Team Starter

A team of seven Claude Code agents that takes a plain-language request through planning, building, testing and review, and stops for your approval before anything is committed. It is a handful of text files, with nothing to install beyond Claude Code.

The agent that tests or reviews a change did not write it, and it gets the goal rather than the builder's reasoning. Each agent also has only the tools its job needs. The director keeps the thread and is the only one that talks to you.

## Quick start

1. Clone this repo and open a terminal in its folder.
2. Run `claude`. The first time, it asks whether you trust the folder. Look through `.claude/` before you accept, as you should with any repo. The startup header should then show `@director`.
3. Type a request:

   > Build the ticket intake function described in examples/ticket-intake/EXERCISE.md

The exercise needs Node.js 18 or later. The team itself does not. When the team asks for your approval, answer "commit only, do not push", because `origin` is not your repo.

## What is inside

```text
README.md                               this page
CLAUDE.md                               team rules: routing, approvals, secrets, lessons
.gitignore                              keeps common secret files out of git
.claude/
  settings.json                         starts the director, sets the permission rules
  agents/
    director.md                         talks to you, plans, routes, reports
    builder.md                          builds code, integrations and workflows
    qa-tester.md                        tests the result independently
    code-reviewer.md                    reviews the change before a commit
    security-reviewer.md                reviews anything exposed or sensitive
    docs-writer.md                      writes READMEs, guides and runbooks
    agent-builder.md                    adds agents and records lessons
  skills/
    pipeline/SKILL.md                   the 11 stages, also available as /pipeline
examples/
  ticket-intake/EXERCISE.md             a small task to try the team on
  ticket-intake/sample-ticket.json      sample webhook payload for it
```

## How a request travels

You talk to the director. It asks what it needs to know, plans the work, then hands each stage to the agent that owns it. It starts without showing you the plan. To see it first, end your request with "show me the plan and wait".

1. **Plan:** director
2. **Build and self-check:** builder, plus docs-writer if docs change
3. **Simplify:** builder, with `/simplify`
4. **Independent test:** qa-tester
5. **Looks right on screen:** qa-tester, if something visual changed
6. **Real-use test:** qa-tester, if it can be run end to end
7. **Code review:** code-reviewer, with `/code-review`
8. **Security review:** security-reviewer, with `/security-review`, if the change is sensitive or exposed (the pipeline skill lists the triggers)
9. **Your approval:** you
10. **Save and ship:** builder, only what you approved
11. **Report:** director, with proof and a reason for every skipped stage

Stages 1 to 4 run in order. After that, those of stages 5 to 8 that apply may run together. If one fails, the work goes back to its builder, then through stage 4 and every later stage that applies.

To start the pipeline by name, type `/pipeline` followed by your request.

### What updates itself, and what does not

`/simplify`, `/code-review` and `/security-review` are built into Claude Code, so they change when you update Claude Code. Everything in this repo is yours to maintain: the agent files, the rules, the permissions and the pipeline skill do not update on their own. After a Claude Code update, run the exercise once to check that the team still works as you expect.

## Add an agent

Ask for it: "We keep getting database work. Create a specialist for it." The director passes this to `agent-builder`, which first checks that a new agent is really needed, then shows you a draft. Claude Code may also ask before it changes a file in `.claude/`.

By hand:

1. Add `.claude/agents/<name>.md`, using an existing agent as the pattern.
2. Add a row to the table in `CLAUDE.md`.
3. Add the name to the `Agent(...)` list in `director.md`. The director can start only the agents listed there.
4. If the agent owns a stage, update the pipeline skill.

## Use it in your own project

Copy `.claude/`, `CLAUDE.md` and `.gitignore` into the project's main folder, and start `claude` there. If some of it already exists, merge instead of overwriting:

- **`CLAUDE.md`:** keep yours, and save ours as `.claude/rules/agent-team.md`. Claude Code loads that folder too. Then change the mentions of `CLAUDE.md` in the agent files and the pipeline skill to the new path.
- **`.claude/settings.json`:** add our `agent` line, and add our `allow`, `ask` and `deny` entries to your lists. Keep the `deny` order, because the `!.env.example` exception must come after `.env.*`. The file must stay valid JSON.
- **`.gitignore`:** add our lines to yours.
- **Agents or skills with the same name:** rename one of them, including its `name` field and every mention of it.
- **Agents you already have:** add their names to the `Agent(...)` list in `director.md` and to the team table, or the director cannot start them.

To go back to normal Claude Code, remove the `agent` line. That stops the director, but the team rules and permissions still apply. To remove those too, delete our `CLAUDE.md` text and our entries in `settings.json`.

Your personal `~/.claude/CLAUDE.md` also loads here, and it can change names or behaviour.

If your work goes through an MCP server, such as one for n8n, connect a test instance, not the live one. Then:

- Add only the tools an agent needs to its `tools` line, by name: `mcp__n8n__<tool>` for a server named `n8n`.
- Add an `ask` rule with the same name for every tool that changes live workflows.

The tool lists are not a wall: helper agents may still reach services you have connected. Do not connect anything you would not want used.

## Limits

**Enforced by Claude Code**

- `git commit` and `git push` stop for your confirmation when Claude runs them the usual way.
- In the folder you started in, the file tools cannot open `.env` files, keys (`*.pem`, `*.key`, `*.pfx`, `id_rsa`, `id_ecdsa`, `id_ed25519`), `.npmrc`, `credentials.json`, `service-account.json` or anything in a `secrets` folder. `.env.example` stays readable. `~/.ssh` and `~/.aws` are blocked too.
- The director has no edit or command tool of its own, and can start only the six specialists. The agents it starts do have those tools.

**Not covered by those rules**

- They match the text of a command. A script, an alias, or `sh -c "git push"` can get past them. So can an MCP server or another tool that pushes for you.
- A script can still read a secret file, and so can a broad search in the shell. Keep real secrets out of the folder, or turn on Claude Code's [sandbox](https://code.claude.com/docs/en/sandboxing).
- Secret files with other names are not protected. Add your own to the `deny` list and to `.gitignore`. An `.npmrc` is blocked from reading but not ignored by git, so keep tokens out of it.
- Deploys, messages and deletions have no rule of their own here. The agents are told to ask first, but that is an instruction, not a lock.

**Good to know**

- `qa-tester`, `code-reviewer` and `security-reviewer` have no Edit or Write tool, but they do have a shell, and a shell can change files. `builder` and `security-reviewer` can also start helper agents, because the built-in reviews use them. Staying inside their role is a rule they follow, not something that is blocked.
- `/security-review` needs an `origin` remote and sees only committed work. Before a commit, `security-reviewer` checks the new files by hand. After the commit, the command runs on it before a push. If it fails with "ambiguous argument", run `git fetch origin`, then `git remote set-head origin --auto`.
- The pipeline order is an instruction too. If a stage is missing from the report, ask about it.
- Several agents per request use more time and tokens than one chat. For a quick question, just ask: the pipeline is only for changes.
- The agents make mistakes. Your approval at stage 9 is a real check, so read the diff.
