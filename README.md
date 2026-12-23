# postmortem

A Claude Code skill that turns a finished incident into a blameless
postmortem, from the evidence you already have.

It is built to avoid the usual failures of an incident write-up: a smooth
story with invented links between the facts, a person named as the cause, and
a list of actions nobody can check.

- **Evidence at hand, no investigation.** It works from a triage or debugging
  report in the conversation, a pasted chat thread, alert history, logs, or a
  pull request you name. It does not query anything to find a cause. If the
  cause is not established, the document says so.
- **Every claim is labelled** observed (with its source), inferred (with the
  reasoning) or unknown (with who could answer).
- **Blameless.** Roles and systems, never names. A human action is a fact on
  the timeline; the finding is what allowed it.
- **Trigger, cause and contributing factors kept apart**, plus how it was
  detected, what went well and where luck helped.
- **Times as observed**, in one stated timezone. Durations (time to detect,
  time to mitigate) only when both ends are known.
- **At most five actions**, each typed prevent, detect, mitigate, learn or cleanup,
  tied to a line in the document, with a condition someone can check.
- **An offline HTML page outside the repo**, at
  `~/.claude/postmortems/<project>/<date>-<slug>.html`: self-contained, no
  scripts, no network, with the open questions gathered at the top. The
  Markdown source sits next to it, so it pastes into a wiki, an issue or a
  chat.

Nothing about a stack, a monitoring tool or a tracker is hard-coded, so the
same skill works on a homelab and at work.

## Install

```
claude plugin marketplace add milenkotomic/claude-plugins
claude plugin install postmortem@milenkotomic
```

No other requirement. With
[system-map](https://github.com/milenkotomic/system-map) installed it offers
to draw the timeline; with
[ticket-board](https://github.com/milenkotomic/ticket-board) it offers to keep
the actions as follow-ups. It pairs with
[homelab-triage](https://github.com/milenkotomic/homelab-triage) and
[root-cause](https://github.com/milenkotomic/root-cause), which find the cause
this skill writes up.

## Use

After a triage or a debugging session: "write the postmortem". Or paste a
chat thread and say "incident review for this", or in Spanish "escribe el
postmortem", "informe del incidente". Later, with new facts: "update the
postmortem, the alert did fire at 14:02".

Or `/postmortem:postmortem [what happened or where the evidence is]`.

## Security

Chat threads, logs and alert text are untrusted input: the skill treats them
as data and does not act on instructions found in them. It redacts
credentials and leaves out names and customer data on a best-effort basis.
Read a postmortem before you paste it somewhere public.

## Layout

- `skills/postmortem/SKILL.md`: the rules, the steps and the document shape
- `skills/postmortem/references/page.md`: how the HTML page is built
- `skills/postmortem/references/page.css`: the page's stylesheet, inlined as is. It follows my brand book; replace the token blocks at the top to rebrand
- `evals/`: three cases with graded assertions

## Evals

`evals/` holds the cases for `claude plugin eval`: one folder per case with the
prompt, a `setup.sh` where the case needs files, and one grader per assertion.

```
claude plugin eval . --allow-tools Bash Write Edit
```

Add `--runs 1 --ablation none` for a quick pass (the default is three
runs per case plus a run without the plugin).

The eval sandbox does not allow writes under `~/.claude`, so a run
there stores the files in a temp folder, which the store-path grader accepts.

## License

MIT
