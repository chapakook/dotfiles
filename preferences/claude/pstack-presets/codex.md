# pstack model configuration

Per-role model overrides for pstack skills. Each pstack SKILL.md names its defaults in a Models section; the values here override those defaults. Delete a line to fall back to the skill default. A value of `inherit-parent` or `auto` runs that role on the parent session's model (the `Agent` call omits `model`); an alias entry in a panel list still counts toward that panel's fan-out. A model may carry a reasoning effort, as in `opus @xhigh` (levels: low, medium, high, xhigh, max); the role's subagent then runs at that level, each entry of a panel list on its own. `default effort` sets the level for a value without one; `session` uses the runtime's platform mapping to start from the parent session's effort. On Codex this requires active-turn metadata or an explicit effort choice. `session hook: off` stops the Claude Code, Codex, or Muse SessionStart hook, or the pstack Pi extension, from injecting the poteto-mode mandate; any other value, or no line, leaves it on.

feature, refactoring: codex:gpt-6-luna:max
bug-fix: codex:gpt-6.1-terra:medium
perf-issue: codex:gpt-6.2-sol:low
hillclimb: codex:gpt-6-luna:max
judgment and prose: opus
strongest judgment: codex:gpt-6.2-astra
how explorer: codex:gpt-6.2-sol:low
how explainer: codex:gpt-6.1-terra:medium
why investigators: codex:gpt-6-luna:max
why synthesizer: codex:gpt-6.2-sol:medium
reflect tooling: codex:gpt-6.2-sol:low
reflect judgment, divergent, synthesizer: codex:gpt-6.2-sol:medium
arena runners: codex:gpt-6.2-sol:low, codex:gpt-6.1-terra:medium, codex:gpt-6-luna:max
arena cross-judge pool: codex:gpt-6.2-sol:low, codex:gpt-6.1-terra:medium, codex:gpt-6-luna:max
swarm workers: codex:gpt-6.2-sol:low
architect runners: codex:gpt-6.2-sol:low, codex:gpt-6.1-terra:medium, codex:gpt-6-luna:max
interrogate reviewers: codex:gpt-6.2-sol:low, codex:gpt-6.1-terra:medium, codex:gpt-6-luna:max
thermos reviewers: opus, codex:gpt-6.2-sol:low
no-comments reviewer: codex:gpt-6.2-sol:low

default effort: session
session hook: on
