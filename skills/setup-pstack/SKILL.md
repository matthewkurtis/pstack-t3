---
name: setup-pstack
description: Configure which models pstack uses per role and at what reasoning budget. Detects your available models and writes ~/.config/pstack/pstack-models.md, which overrides the skill defaults. Use for /setup-pstack, "configure pstack models", "pstack budget", or changing pstack's model choices.
---

# Setup pstack

A skill named in bold or in backticks, or run as `/<name>`, is the file `../<name>/SKILL.md` beside this skill's directory, and a principle named without its prefix is `../principle-<name>/SKILL.md`. Read the file and follow it. Most pstack skills are user-only, so your skill tool cannot load them.

Write `~/.config/pstack/pstack-models.md`, the file that sets pstack's model per role. Skills read it when they delegate.

## Steps

### 1. Detect available models

Call `orchestrator_capabilities` and keep the providers whose `canRunChildTask` is true. Their models are what you can pass to a `delegate_task` subagent in this session. That is the only source. If it returns no eligible model, say so and offer `inherit-parent` for every role. An entry is `<providerInstanceId>/<model>`, plus `(<effort>)` when the model lists an effort option (`effort` on Claude, `reasoningEffort` on Codex). Never write an entry it did not return. The aliases `inherit-parent` and `auto` are always valid even though they are not detected models.

### 2. Load current state

The default role-to-model mapping is the file shape shown in step 5 below. If `~/.config/pstack/pstack-models.md` already exists, read it and treat its `# budget` line and its role values as the current choices. Otherwise start from those defaults. A line whose role is not in step 5, such as `hardest tasks`, `architect runners`, `reflect tooling`, or `why investigators`, is from a retired role. Drop it.

An older default put another Gemini model, or Gemini 4 Neon at `high`, in the panel seat. So in a panel role (`arena runners`, `arena cross-judge pool`, `interrogate reviewers`), a Gemini entry on any model other than Gemini 4 Neon, or a Gemini 4 Neon entry at `high`, is an old default. Each one becomes Gemini 4 Neon at `xhigh`. A Gemini 4 Neon entry at any other level is the user's choice and stays. Tell the user which entries you replaced.

A file without the `# defaults: 3` line comes from an older setup. That setup wrote a line for every role, so some of its values are old defaults, not choices. Before step 3, replace these values:

- A `# budget: unlimited` line becomes `large`, and each `(max)` effort becomes `(xhigh)`, because no role runs above `xhigh`.
- An `arena cross-judge pool` list of exactly one Claude Fable entry, one other Claude entry, and one Gemini entry, in any order, takes the role's step 5 list. Fable and the other Claude models are one vendor, so the Fable entry could judge only where the other Claude entry also could.

Every other value is the user's choice and stays, including every `inherit-parent` or `auto` value. Tell the user which values you replaced.

### 3. Budget, map, and confirm

**(a) Ask for a budget.** Ask plainly in the thread. Offer these three options with these exact labels, and name the current budget when the file records one. With no file, say that `large` matches the skill defaults.

- `large - xhigh reasoning`
- `medium - high reasoning`
- `small - medium reasoning`

**(b) Apply it.** Build the working table from the skill defaults, and on a re-run keep any role you changed by family, list, or alias (`inherit-parent`, `auto`). Families are the ones Phase A of the **arena** skill defines, so Fable is its own family. A default names a model by its `orchestrator_capabilities` label. Write it as the entry of a provider from step 1 that lists that model. If none lists it, a single role gets the strongest model detected, and a panel seat gets the strongest model of a provider not yet in its list, up to three entries. Each role has a target effort, which is its default's effort moved by the budget. `large` keeps it, `medium` lowers it one step, and `small` lowers it two steps, on the ladder `xhigh` > `high` > `medium` > `low`. No role runs above `xhigh`, and a target at the bottom of the ladder stays there. Most defaults are at `xhigh`, and each budget label names where those land. Set the effort of every real entry in the role, panel entries included, to the role's target. If the model does not list the target, use the highest ladder option at or below it that the model lists, else mark the role as needing a choice. Never pick `max` or an option off the ladder, such as `ultra`, `ultracode`, or `ultrathink`. A model with no effort option gets no `(<effort>)`. `inherit-parent` and `auto` do not change. So `medium` turns Claude Opus 5.5 at `xhigh` into `high` and Claude Opus 5.5 at `high` into `medium`, and `small` turns them into `medium` and `low`. Speed is not in the file. Opus 5.5 always runs with its fast option, set at spawn per the Subagents section of the **poteto-mode** skill. Gemini 4 Neon runs from `low` to `xhigh`, so its seat runs at `xhigh`, its top level. A Gemini 4 Neon entry in a panel role takes its own target, `xhigh` moved by the budget, so `large` keeps `xhigh`, `medium` writes `high`, and `small` writes `medium`.

**(c) Show the roles and confirm.** Show every role with its model, marking any real entry not in the detected set as needing a choice. Also list each line step 2 dropped. Ask whether to accept as-is or change specific roles, offering the detected models at `xhigh` or below plus `inherit-parent` and `auto` (both mean: this role runs on the parent thread's model) as the options. Ask plainly in the thread. For panel roles (arena runners, interrogate reviewers) the value is a list, and one subagent runs per entry, alias entries included, so the list length sets the count. `arena cross-judge pool` is also a list, but Arena runs one judge. It tries only values from a vendor other than the parent's, in list order, so order it by preference. A vendor is the provider's `driverKind`, so Fable and the other Claude models are one vendor. An `inherit-parent` or `auto` value never judges. `swarm workers` is the default model for every worker unless a race or comparison assigns another model per arm.

### 4. Validate

Every real entry written must be in the `orchestrator_capabilities` result and at `xhigh` or below. Its provider has `canRunChildTask` true, its model is listed under that provider, and its effort, when it has one, is one of that model's effort options. A model with no effort option has no `(<effort>)`. `inherit-parent` and `auto` always pass. If a chosen real entry is not available, stop and ask again.

### 5. Write the file

Write `~/.config/pstack/pstack-models.md` (create `~/.config/pstack/` if it is missing) as a plain file with the header comments, the `# defaults: 3` line, a `# budget` line with the chosen label and the effort that label names, and one line per role, using the same labels poteto-mode uses. Overwrite the whole file so re-runs stay idempotent. Shape, with the defaults under `large`, where `<Claude Opus 5.5>` stands for the `<providerInstanceId>/<model>` that step 3(b) resolved for that label:

```
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent thread's model (omit delegate_task `target`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: <Claude Opus 5.5> (xhigh)
bug-fix: <Claude Opus 5.5> (xhigh)
perf-issue: <Claude Opus 5.5> (xhigh)
hillclimb: <Claude Opus 5.5> (xhigh)
judgment and prose: <Claude Opus 5.5> (xhigh)
arena runners: <Claude Fable 5.2> (high), <Claude Opus 5.5> (high), <Gemini 4 Neon> (xhigh)
arena cross-judge pool: <Claude Opus 5.5> (high), <Gemini 4 Neon> (xhigh)
swarm workers: <Claude Opus 5.5> (high)
interrogate reviewers: <Claude Fable 5.2> (high), <Claude Opus 5.5> (high), <Gemini 4 Neon> (xhigh)
```

### 6. Confirm

Tell the user the file was written and that it applies the next time a skill delegates, since skills read it then. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, read `../create-verification-skill/SKILL.md` from this skill's directory (the one your harness gave when it loaded this file, else `~/.claude/skills/setup-pstack/` on Claude Code and `~/.agents/skills/setup-pstack/` on Codex) and follow it. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill in `.agents/skills/` or `.claude/skills/` that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /create-formal-verification-skill." On yes, read `../create-formal-verification-skill/SKILL.md` from this skill's directory and follow it. On no, move on without pushing.
