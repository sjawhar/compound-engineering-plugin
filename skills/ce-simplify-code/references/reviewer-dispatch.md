# Reviewer Dispatch

Read this before dispatching the Step 2 reviewers. It covers the reviewers' model, what happens when the harness is full, how review agents are released, and the permission mode.

**Model selection.** Dispatch these reviewers on a top-tier reasoning model at its highest effort, preferably not Anthropic's, never the platform's balanced mid-tier model (the Sonnet class) or a cheaper class. The persona rubrics are gated ("preserve exact behavior", "not worth flagging when…"); a weaker model returns plausible findings that fail the gate, and those are the behavior-changing "simplifications" this skill exists to prevent. A non-Anthropic provider also makes the pass a cross-model review of Claude-authored code. In Codex, this needs an explicit model or custom-agent selector; task wording alone does not select a different model. Each harness's route:

- **oh-my-pi:** dispatch each persona as the `astra` agent, falling back to the bundled `reviewer` agent; never the generic or scout-class agents, whose roles resolve to a mid-tier model. These agents are chosen for the model they run on, an exception to the generic-subagent rule below: still pass the persona rubric verbatim as the task.
- **Antigravity (`invoke_subagent`):** pass `inherit`, the session model; never `flash` or `flash_lite`.
- **No non-Anthropic route (Claude Code):** use the strongest Anthropic tier the harness exposes — the Opus class, never Sonnet.
- **No per-agent model selection at all:** omit the override and inherit the parent model -- a working pass on the parent model beats a broken dispatch.

If the user's or project's active instructions or the live prompt name a model for this subagent, use that model instead of the default tier above. They can name it by the subagent's tier, by its prompt-asset name, or for the subagents being dispatched. Without such an instruction, a model configured for this subagent's role takes precedence over the default tier.

A generic subagent is one whose whole brief is the prompt you send it. When the host's subagent tool makes you name an agent, use only a name you have seen the host list, and list its agents before the first dispatch if you have not. Pick the plain one that adds no role of its own, which still counts as a generic subagent. Never pick a specialist, such as a reviewer or worker agent, whose own role prompt, output format, or tool limits would replace or narrow your prompt.

**Bounded dispatch.** Each reviewer starts in a fresh subagent whose context holds only its own rubric and inputs. The one exception is the combined reviewer that `references/single-pass.md` chooses below a size cutoff, which is itself one reviewer. Otherwise do not combine reviewers in one prompt, and do not send a reviewer to an agent that already ran another. Queue the reviewers and launch only as many as the harness accepts at once. When the harness is full, wait for a running reviewer to finish, release it, and launch the next. A full harness is not a reason to run a reviewer inline. A concurrency or active-agent-limit error means the harness is full, not that the reviewer failed: leave the reviewer queued and retry after a slot frees. When a dispatch cannot recover through active work, supported release, or a corrected invocation, run that pass inline using the same prompt asset and disclose the substitution.

**Agent lifecycle.** Collect terminal outcomes, including failures, before cleanup. Close or release review-owned agents when the harness provides caller-owned cleanup, before refilling slots, advancing stages, or returning. Do not message completed agents with no remaining work. Do not infer released capacity from completion or interruption, or invent cleanup operations.

**Permission mode.** Omit the `mode` parameter on the dispatch call so the user's configured permission settings apply.
