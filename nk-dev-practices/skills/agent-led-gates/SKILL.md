---
name: agent-led-gates
description: How to get a change past a Pushgate gate. A person signs the gate policy; the agent reads it, decides what to run, has it run and attested as its enrolled identity, pushes to refs/for/main, and learns from Pushgate's real refusal or land. No dry run. Use when pushing to a repository behind Pushgate, when a push is refused with a pushgate-challenge, when setting up cilock mcp, or when deciding what CI to run for a change.
---

# Agent-led gates

Cole's method since 2026-12-09 (design: `docs/design/planned/cilockd-agent-led-gates.md`
in testifysec/judge, #25540). Prefer it over any CI loop that grades a change somewhere
other than the push.

## The split

| Who | Does |
| --- | --- |
| A person | Signs the gate policy: what must be true for a change to pass. Assigns it to the repository. |
| The coding agent | Reads the gate, decides what to run, runs it, pushes, reads the answer, goes round again. All the judgment lives here, so it gets better when the model does. |
| cilockd | Runs and attests what the agent asks, signed as the enrolled agent. It does not decide what a gate means. |
| Pushgate | The only grader. The push is the check. |

Agents never sign, assign or publish a policy, and never weaken a rule to pass it.

## Set up once

1. Enroll the agent (`cilock enroll agent ...`; a person approves with a passkey).
2. Start cilockd: `cilock -d`.
3. Register its MCP server for every project:
   `claude mcp add --scope user cilockd -- cilock mcp`.
   (`cilock mcp config claude` prints the same line with `--scope project`, which writes
   `.mcp.json` into the checkout.)

The server serves cilock's own tools, `ci_steps`, `ci_run` and `ci_result`, and relays the
platform's hosted tools under a `platform_` prefix with the agent's own token.

## The loop

1. **Read the gate.** `platform_pushgate_repo_policy`: built-in checks and assigned
   releases, each with its mode (block or warn). `platform_pushgate_list_policies`: each
   release's steps and the attestation types they need.
2. **Decide** the command, the attestors and their options.
3. **Run and attest.** Today: `cilock run --step <step> -- <command>` in the shell.
   `ci_run` answers `ci-no-runner` until the cilockd runner ships, and `ci_steps` still
   serves a pinned-argv menu the design deletes. Do not build on either yet.
   <!-- TODO(pass 2, #25540): switch step 3 to ci_run (argv, attestors, step, env,
   wait_ms) once the runner and the agent-led ci_run land on Pushgate main. -->
4. **Push** to `refs/for/main/<name>`. There is no dry run (`pushgate_land_dry_run` was
   deleted). `platform_pushgate_preflight` can say which required evidence the commit
   already has; it is advisory.
5. **Read the answer.** `pushgate-challenge: {...}` on a refusal, `pushgate-land:` on a
   land or a land refusal. `platform_pushgate_explain_refusal` says who fixes it and how;
   `platform_pushgate_needs_status` says what waits on a person. Fix and push again.

## The exception: testifysec/judge

Judge still lands with `jade review request`, `jade mint remote` and `jade land push`
(its CLAUDE.md, "Git and the lander"). Its releases (`judge-reviewed-push`,
`judge-local-ring`) name their signers by agent identity (a fixed list of
enrolled agents for the ring steps; the reviewer agents or a person at AAL2 for the
code review) and pin the ring step's argv. A lane's own agent is normally not on those
lists, and `ci_run` does not run anything yet. Read the gate and explain refusals with the
MCP tools there too.
