# bet

[![skills.sh](https://skills.sh/b/jarbasmoraes/bet)](https://skills.sh/jarbasmoraes/bet)

An agent skill that asks five questions before you start a project, pushes
back on weak answers, and saves the result as a one-page bet in `~/bets/`.
It decides with you whether to start and what to build first. It builds
nothing.

## The five questions

1. Which result changes, and which number shows it? What is it today?
2. Where is it stuck today? How do you know?
3. What is the smallest delivery that moves that blocker?
4. What proof will you see with your own eyes?
5. What would make you stop or change course, and on what date will you
   check?

You answer first. The agent pushes back once per answer, only with a reason:
a number without a current value, a blocker without evidence, a delivery that
does not touch the blocker, a proof that is only "done", a stop condition
without a date. If questions 1 or 2 stay open, it tells you it is not yet time
to build and names the smallest thing that would find the answer.

At most three bets stay active. A fourth asks you which one leaves.

## Install

With the [skills](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add jarbasmoraes/bet -g
```

Drop `-g` to install into the current project only.

Or with the installer, which detects Claude Code, Pi, Codex, opencode and
Hermes and installs into each:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/jarbasmoraes/bet/main/install.sh)
```

Restart your agent, or start a new session, to pick up the skill.

## Use

| Agent | New bet | Review active bets |
| --- | --- | --- |
| Claude Code | `/bet <idea or project>` | `/bet review` |
| Pi | `/skill:bet <idea or project>` | `/skill:bet review` |

The agent can also load the skill on its own when you ask whether a project
is worth starting. It answers in your language, and `review` works in any
language, such as `/bet revisar`.

Each bet is saved as `~/bets/<year-month-day>-<slug>.md` with a title, a
status (`active`, `on hold` or `closed`), your five answers in your words,
disagreements and the next step. Run `review` once a month to update the
numbers and decide what continues.

## License

MIT. See [`LICENSE`](./LICENSE).
