# bet

[![skills.sh](https://skills.sh/b/jarbasmoraes/bet)](https://skills.sh/jarbasmoraes/bet)

An agent skill that asks five questions before you start a project, helps you
strengthen weak answers and the idea as a whole, and saves the result as a
one-page bet in your project's `bets/` folder. It decides with you whether to
start and what to build first. It builds nothing.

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
without a date. Each pushback comes with a stronger version of your answer,
which you can take, change or ignore. If questions 1 or 2 stay open, it tells
you it is not yet time to build and names the smallest thing that would find
the answer.

After the last question, the agent looks at the whole bet and offers up to
three alternatives that beat it: a smaller delivery, another way to move the
same number, or a change that makes the result worth more for similar effort.
It says what each one gains and gives up, and you choose before the bet is
saved. The bet marks what you adopted from a suggestion.

At most three bets stay active per project. A fourth asks you which one leaves.

## Council mode

`council <idea or project>` runs the same bet, but a council of advisors
pushes back and improves the idea instead of the agent. You still answer the
five questions first. The council then tests your answers against the same
pushback reasons, checks the evidence you named, gives the strongest version
of the bet each advisor can find, and recommends a path. The agent brings you
those versions and the decisions the council left open, and saves a short
`Council` section in the bet. If a bet for the same idea already exists, the
council works from its answers.

Council mode needs [pi-subagents](https://github.com/nicobailon/pi-subagents)
in Pi, which provides `/council`. Without it, the agent says so and runs the
normal bet. The advisors are the `council-fable` and `council-astra` agent
profiles. If either is missing, the council uses its default roster.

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
| Pi with pi-subagents | `/skill:bet council <idea or project>` | `/skill:bet review` |

The agent can also load the skill on its own when you ask whether a project
is worth starting. It answers in your language, and `review` works in any
language, such as `/bet revisar`.

Each bet is saved as `bets/<year-month-day>-<slug>.md` at the root of the
current git repository, or in the current directory outside one. If the idea
does not belong to that project, the agent asks which folder to use. The bet
has a title, a status (`active`, `on hold` or `closed`), your five answers in
your words, disagreements and the next step. Run `review` once a month to update the
numbers and decide what continues.

## License

MIT. See [`LICENSE`](./LICENSE).
