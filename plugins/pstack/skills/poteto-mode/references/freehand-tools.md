# FreeHand tool mapping for pstack

FreeHand is a minimal harness: the model gets one `bash` tool, its own editable transcript, and about a page of runtime description. Skills carry what the model needs, and the person's `~/.freehand/AGENTS.md` carries the standing instructions. There is no `Skill` tool, no `Agent` tool, and no `AskUserQuestion`: a skill that names a Claude Code tool asks the shell to do it, or asks the person. This mapping says which Claude Code wording maps to which FreeHand wording, and what has no FreeHand equivalent. This file is FreeHand-specific. Read it when a pstack skill names a Claude tool, a driver or bundled skill, or a Claude model.

## Tool actions

| pstack / Claude action | FreeHand equivalent |
| --- | --- |
| Read a file (`Read`) | `bash` (`cat`, `sed`, `rg`, `git`) |
| Create a file (`Write`) | `bash` (here-documents, `tee`) |
| Edit a file (`Edit`) | `bash` (`python3 -c`, `perl -0pi -e`, `sed`) with an exact replacement |
| Find files (`Glob`) | `bash` (`rg --files`, `fd`, `find`) |
| Search contents (`Grep`) | `bash` (`rg`, `grep`) |
| Run a shell command (`Bash`) | `bash`; pstack skills written for Claude Code work here as written |
| Fetch a URL (`WebFetch`) | `bash` with `curl` or `wget` |
| Search the web (`WebSearch`) | No web search tool. An MCP server that provides one can be called through `freehand mcp`; there is no fixed name |
| Invoke a skill (the `Skill` tool, `/command`) | Skills load on their own: each `~/.freehand/skills/<name>/SKILL.md` reads as the file whose path the session was told. Request `poteto-mode` by name, or ask for `/poteto-mode`; both ask the model to read the skill file first. The person's `/<name>` command asks FreeHand to send the message naming the skill file |
| Dispatch a subagent (the `Agent`/`Task` tool) | `bash`, running `freehand -p "<brief>"` as a child session; see Subagent policy |
| Continue or steer a subagent (`SendMessage`) | A running child cannot be steered or messaged. Continue a finished piece of work with `freehand -c -p "<next>"` against the child's session, or start a fresh child; an interactive person can resume the child with `freehand --resume` |
| List subagents | Children are FreeHand sessions; `freehand sessions` lists them newest first. The transcript of a child lives under `~/.freehand/sessions/<id>/` |
| Stop a subagent | `bash` (`pkill`, `kill`) on the child's process, as the fresh-subagent policy requires; stop an abandoned child before reusing its worktree |
| Track tasks (`TaskCreate`, `TaskUpdate`, `TodoWrite`) | No task-tracking tool is exposed. Keep the uncommitted `todo.md` poteto-mode describes, with the playbook steps verbatim and each `skip: <reason>` line |
| Ask the human a fixed-choice question (`AskUserQuestion`) | FreeHand has no fixed-choice question tool. Ask in plain text; a reply without a tool call ends the turn and waits for the person |
| `ScheduleWakeup` / recurring `loop` | Nothing wakes a FreeHand session after the turn ends. Do not poll; wait on a child by waiting on its own report file with a command-level timeout. Count an interactive session as unable to wake itself, and count a headless run as unable to wake itself |

## Subagent policy

poteto-mode's Subagents section applies on FreeHand through fresh headless child processes started from `bash`:

- A brief is a self-contained headless run: `cd <cwd> && freehand -p "<brief>"`. Put long material in a file and name the file; the command line's argument limit is the ceiling for `<brief>`.
- `subagent_type` has no equivalent. There are no FreeHand agent types: `pstack:poteto-agent`, `pstack:comment-sicko`, `pstack:thermo-nuclear-review-subagent`, and `pstack:thermo-nuclear-code-quality-review-subagent` name roles, not agents, and FreeHand ships no bundled child agents. A brief names the role and gives the absolute paths of the skill files the child must read, including `poteto-mode/SKILL.md` and the role references the skill names.
- `readonly: true` (which the `how` skill's reviewer sets) has no dispatch flag. Say in the brief that the child must not change any file; there is no second limit holding it to that.
- `isolation: "worktree"` has no dispatch flag. Create the worktree first (`git worktree add <path> -b <branch>`) and start the child with `<path>` as its working directory. Do not rely on the harness to make it.
- `run_in_background: true` has no dispatch flag. Start the child detached (`freehand -p "..." > <report> 2> <activity> &`), then end the turn or do other work; read `<report>` when it appears. Do not `sleep` and do not poll; wait on the process ID with a command-level timeout.
- `general-purpose` has no equivalent either; a brief with no skill behind it is the generic worker, and the harness does not check or strip its tools.
- A child does not inherit this transcript. It opens a new directory under `~/.freehand/sessions/<id>/`, reads `~/.freehand/AGENTS.md` (and the trusted repo's `AGENTS.md` and skills), and runs headless with the provider settings it starts with.
- Children are FreeHand sessions; they can themselves run `bash`, read files, and start their own children, with no harness-enforced depth limit. Keep fan-out as small as the work needs. An unattended child that fails leaves its own session behind; `freehand sessions` shows it.
- A child's exit code is the exit code of the run, and its stdout is the final summary. Redirect both; the files are the child's report, the same way a background worker's report file serves in the skill's policy.
- In a trusted repository the session is told the project skills; a child reads them on its own. There is no separate dispatch-time allowlist.

## Model names

FreeHand selects provider and model at session start (`freehand models` lists what the provider new sessions use; `freehand models --provider <provider>` lists another provider's). Do not pass Claude Code model aliases or other runtimes' IDs to FreeHand merely because the parent runs on that provider; pass what `freehand models` lists, with `freehand --model <id> --effort <level> -p "<brief>"` at dispatch. Omit `--model` to start a child on the provider's default.

Roles used by `arena`, `interrogate`, `no-comments`, `poteto-mode`, `swarm`, `thermos` are prompt responsibilities, not FreeHand models. Diverse-model panels (`arena`, `interrogate`) require distinct available models, on distinct families when the provider lists allow; report when they cannot. Do not manufacture diversity by relabeling the same model.

This skills-only integration has no automatic per-role sheet reader. FreeHand loads the person's record of role choices as ordinary text in `~/.freehand/AGENTS.md` (and the trusted repository's `AGENTS.md`); dispatch children with `freehand --model <id>` to match it, as `setup-pstack` tells the person to. When the record is absent, children run on the default of the provider they were started with.

## Session routing

FreeHand has no include syntax an extension can hook into, and no SessionStart instruction from an installed bundle. The routing hook reaches the prompt the same way everything else above does: a standing instruction in the person's `~/.freehand/AGENTS.md` (and in their project `AGENTS.md` for that repository), such as "Use the `poteto-mode` skill on non-trivial tasks." adds the instruction to every session. The skills tree is told to the model in the first message each session (`~/.freehand/skills/<name>/SKILL.md`, `.agents/skills/<name>/SKILL.md` in a trusted repository, and `.freehand/skills/<name>/SKILL.md` likewise); the person or a project can also name `/poteto-mode` to send the message for it. Requesting the skill by name in a task is the always-routed path this integration installs.

This skills-only integration ships the skills tree and this mapping, and nothing that runs. There is no bundled hook and no `session hook` line to read: `session hook: off` in any sheet has no effect. When the person keeps a standing instruction in `~/.freehand/AGENTS.md`, the file's wording is theirs; when they remove it, there is no route.

## Driver and bundled skills pstack references

| Skills or driver named in pstack | On FreeHand |
| --- | --- |
| `run` (the app driver) | FreeHand has no `run` skill. Drive the app yourself through `bash` and observe the real output before claiming done |
| `verify` (the project verifier, or Claude Code's bundled one) | FreeHand does not load `.claude/skills/`; a project that keeps its verifier under `.agents/skills/` or `.freehand/skills/` is told about it, and the model reads that SKILL.md from the path the first message names. Otherwise drive the app as for `run` |
| Project UI driver | Look for it in the repository's skill folders the session was told about; drive with whatever automation exists, or hand the person a concrete manual check |
| `plugin-dev:skill-development` | Not a FreeHand built-in; follow the [Agent Skills specification](https://agentskills.io) for the skill format |
| `loop` (recurring re-invocation) | FreeHand has no wake-up mechanism; count a session as unable to wake itself and do each check in a turn the person or a driver starts |

## Instructions file

Where a pstack skill says "your instructions file", on FreeHand it is `~/.freehand/AGENTS.md` for the person's standing instructions every session, the trusted repository's `AGENTS.md` from the repository root down to the working directory, and `CLAUDE.md` in a directory with no `AGENTS.md`. FreeHand already loads what is there at the start of every session; nothing here writes it. A project without any `AGENTS.md` has no instructions file to extend.

## Per-skill notes

| Skill | On FreeHand |
| --- | --- |
| `poteto-mode` | The todolist falls back to `todo.md`, as the skill describes for that case. A subagent is a `freehand -p` headless child from `bash` with full skill paths in the brief; there is no `subagent_type`. The Subagents section's defaults apply through the flags in Model names. Fresh subagents are separate sessions, and there is nothing to resume inside; the policy's "stop the abandoned agent first" has no `Agent` stop tool and maps to `kill` |
| `reflect` | Claude Code's per-workspace transcript folder `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects` holds Claude Code transcripts, not FreeHand's history in this workspace. FreeHand sessions live in `~/.freehand/sessions/<id>/`, named by date and id; each has `transcript.json` (what the model sent, or can still see, between calls), `log/journal.jsonl` (every message, command, and patch, including versions before `context_edit`), and `log/outputs/` for large output. Read only this workspace's session folder, and from `log/journal.jsonl` pick out the opening user prompt fragment. Do not search `~/.freehand/sessions/` across other folders: read private chats of unrelated projects; it crosses boundaries. Before approval, show its destination, `.agents/skills/<skill>/` for a project copy in a trusted repository or `~/.freehand/skills/<skill>/` for a personal one. After approval, copy the skill folder there; FreeHand does not load `.claude/skills/`, so show the destination and ask before copying there |
| `setup-pstack` | There is no sheet FreeHand reads on its own. Record the person's role choices in `~/.freehand/AGENTS.md` as a dated section, and pass them at dispatch with `freehand -p --model <id> [--effort level]`. `freehand models` lists the provider's list. There is no step 4 (no session hook exists) and no fixed effort questions; the person may ask for a different effort per child with `freehand -p`, or keep one level and change it with `/model` for a resumed child |
| `thermos` | The two thermo reviews are two headless children from `bash`, run in parallel, reading the absolute paths of the bundled agent files. Aggregate their stdout; do not dispatch an agent on the person's behalf without the skill's own brief |
| `babysit` | PR watchers run against `gh` as written. `loop` has no substitute; count a session as unable to wake itself, so each check runs in a turn the person or a checkout starts |
| `no-comments` | `pstack:comment-sicko` is a role, not an agent FreeHand ships. Dispatch `freehand -p "<brief from plugins/pstack/agents/comment-sicko.md>"` and keep the diff review as its report; there is no `isolation: "worktree"` dispatch field, so create the worktree and run the child in it if the review writes |
| `teach` | Running `how` and `why` in parallel maps to two background `freehand -p` children from `bash` whose report files the person's turn reads. FreeHand has no image generation tool, so draw with Mermaid or plain text |
| `create-verification-skill` | The generated skill lands where the session was told to load a skill from: `.agents/skills/<skill>/` (the repository) or `~/.freehand/skills/<skill>/` (the person); there is no `.claude/skills/`. The driving harness is platform-neutral |
| `maintain-verification-skill` | The parallel per-feature source readers map to background headless children, each with the full brief; see Subagent policy |
| `create-formal-verification-skill` | Write the generated skill into `.agents/skills/<name>/` or `~/.freehand/skills/<name>/`, named for the area it verifies; FreeHand has no `.claude/skills/` and no `.pi/skills/` |
| `maintain-formal-verification-skill` | Project skills, formal verification among them, live under the folder the first message lists; show the destination and ask before copying |
| `automate-me` | `plugin-dev:skill-development` is not bundled; follow the [Agent Skills specification](https://agentskills.io). The workspace's transcripts are its FreeHand session folder (see reflect above); FreeHand has no other history source to offer |
| `recall` | Search this workspace's FreeHand session folder for the opening fragment (see reflect above). Do not list `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects/`: it holds Claude Code transcripts, not this session's history |
| `why` | Only the servers in the environment reachable this session are real evidence. There is no `claude mcp list`; `freehand mcp list` is the user's own list of connected servers. Ask the connected servers when they answer, and report missing evidence instead of assuming it. On FreeHand every MCP call is a `freehand mcp call NAME TOOL '<json>'` the child runs from `bash` |
| `show-me-your-work` | `~/.freehand/AGENTS.md` is the file that carries a standing log instruction; it is the person's, and FreeHand loads it on every session. Check the log against this run's session folder (see reflect above), not a Claude Code transcript |
| `swarm` | Each worker is a background `freehand -p` child on the configured provider model; give each writing child `git worktree add` first, created before dispatch, as there is no `isolation: "worktree"` dispatch field |
| `arena` | The parallel candidates and the cross-judge all map to background headless children; see Subagent policy |
| `architect` | No FreeHand dispatch difference; an arena or interrogate panel is still dispatched by the person or the model reading the available providers, never by a typed hook |
| `how` | The one read-only reviewer is a `freehand -p` child whose brief says it must not change any file; there is no dispatch-time `readonly` flag |
