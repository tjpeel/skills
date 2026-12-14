# Codex delegation

Standard `read_<band>` and `write_<band>` profiles inherit the parent model
when their TOML omits `model`. They set low, medium, high, xhigh or max effort.
`read_deep` aliases `read_max` and `read_exceptional` aliases `read_xhigh`.

For balanced or economy delegation, substitute a cheaper profile only when
it fits the task and costs less than the current model under the active plan.

| Profile suffix for either access | Suitable work |
| --- | --- |
| `budget_low` | Inventory, status observation or a mechanical edit with an exact expected result. |
| `economical_low` | Routine mapping or a local change needing some interpretation. |
| `economical_medium` | Bounded implementation or tests covering interacting cases. |

For example, use `read_budget_low` to collect CI failures and reassess diagnosis
separately. Use `write_economical_medium` for a bounded fix with clear tests.
If cost is unclear, a cheaper profile is missing or the task requires higher
effort, prefer inheritance. Never reduce effort or widen access to fit a tier.

Inspect live tool declarations, `${CODEX_HOME:-$HOME/.codex}/agents` and the
selected repository's `.codex/agents`. Include linked TOML files and active
config_file registrations. Verify name, model, model_reasoning_effort and
sandbox_mode. A file alone does not prove spawning or model access.

Check for stale installations. A standard name with a pinned model still
uses that model. If it differs from the requested parent, use an available
inheriting role with equivalent permissions or follow the shared fallback.
Check the live tool supports the effort on the inherited model. Leave model
overrides unset for inheritance and disclose any unverified runtime settings.
