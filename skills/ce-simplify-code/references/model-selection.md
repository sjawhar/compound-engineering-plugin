# Reviewer Model Selection

Read this before dispatching the Step 2 reviewers. It says which model they run on and why.

Dispatch these reviewers on a top-tier reasoning model at its highest effort — never a mid-tier or cheaper class. The persona rubrics are gated ("preserve exact behavior", "not worth flagging when…"); a weaker model returns plausible findings that fail the gate, and those are the behavior-changing "simplifications" this skill exists to prevent.

Prefer a non-Anthropic provider so the pass is also a cross-model review of Claude-authored code.

- **oh-my-pi:** dispatch each persona as the `astra` agent, falling back to the bundled `reviewer` agent; never the generic or scout-class agents, whose roles resolve to a mid-tier model. These agents are chosen for the model they run on, an exception to the generic-subagent rule in `references/reviewer-dispatch.md`: still pass the persona rubric verbatim as the task.
- **No non-Anthropic route (Claude Code):** use the strongest Anthropic tier the harness exposes — the Opus class, never Sonnet.
- **No per-agent model selection at all:** omit the override and inherit the parent model -- a working pass on the parent model beats a broken dispatch.

