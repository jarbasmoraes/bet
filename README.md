# bet

[![skills.sh](https://skills.sh/b/jarbasmoraes/bet)](https://skills.sh/jarbasmoraes/bet)

An agent skill that asks five questions before you start a project, helps you
strengthen weak answers and the idea as a whole, and saves the result as a
one-page bet in your project's `bets/` folder. It decides with you whether to
start and what to build first. It builds nothing.

## Quick start

1. Install the skill:

   ```bash
   npx skills add jarbasmoraes/bet -g
   ```

2. Start a new agent session in your project's folder.
3. Describe the idea in one sentence. In Claude Code:

   ```text
   /bet a weekly email that shows customers their unused features
   ```

4. Answer the five questions, one at a time. Short answers are fine.
5. Pick your version or one of the alternatives the agent offers.
6. Read the bet saved in `bets/` and the path the agent recommends.

## Commands

| What you want | Claude Code | Pi |
| --- | --- | --- |
| Start a bet, or continue one | `/bet <idea>` | `/skill:bet <idea>` |
| Get a council of advisors to challenge and improve it | not available | `/skill:bet council <idea>` |
| Review your active bets | `/bet review` | `/skill:bet review` |

In other agents, ask in plain words: "Use the bet skill on this idea: ...".
The agent can also load the skill on its own when you ask whether a project is
worth starting.

The skill answers in your language, and `review` works in any language, such as
`/bet revisar`.

## What happens in a bet

### 1. You answer five questions

1. Which result changes, and which number shows it? What is it today?
2. Where is it stuck today? How do you know?
3. What is the smallest delivery that moves that blocker?
4. What proof will you see with your own eyes?
5. What would make you stop or change course, and on what date will you
   check?

You answer first. If an answer is weak, the agent says why once and offers a
stronger version, which you can take, change or ignore. An answer is weak when
it has:

- a number without a current value
- a blocker without evidence
- a delivery that does not touch the blocker
- a proof that is only "done"
- a stop condition without a date

An exchange looks like this:

```text
Agent: What proof will you see with your own eyes?
You:   The email is live.
Agent: That shows it shipped, not that it worked. Stronger: "In the first two
       weeks, 10 customers open a feature they had never used." Take it,
       change it or keep yours?
```

To have the agent check a fact, name the file, repository or data that holds
it. It does not look anywhere else.

If question 1 or 2 stays open, the agent says it is not yet time to build,
names the smallest thing that would find the answer, and saves nothing.

### 2. You choose the best version of the idea

The agent looks at the whole bet and offers up to three alternatives that beat
it: a smaller delivery, another way to the same number, or a change that makes
the result worth more for similar effort. It says what each one gains and
gives up. You choose before the bet is saved.

### 3. The bet is saved and you get a recommendation

The file is `bets/<year-month-day>-<slug>.md`, at the root of the git
repository or in the current directory outside one. If the idea does not
belong to that project, the agent asks which folder to use.

It holds a title, a status (`active`, `on hold` or `closed`), your five answers
in your words, disagreements and the next step. It marks what you adopted from
a suggestion.

The agent then recommends a path: do it directly, specify it first, take it to
a council, or do not do it.

At most three bets stay active per project. A fourth asks you which one
leaves, and is saved as `on hold` if none does.

## Review your bets

Run `review` once a month, in the project's folder. For each active bet, the
agent asks for the number's current value and proposes to continue, adjust or
close it. It also asks which rule, skill or automation changed no decision that
month and can be removed.

## Council mode

Use it when a decision is hard to undo. You still answer the five questions
first. A council of advisors then challenges your answers, checks the evidence
you named, and gives the strongest version of the bet each advisor can find.
The agent brings you those versions and the decisions the council left open,
and saves a short `Council` section in the bet. If you already have a bet for
the idea, the council starts from its answers.

Council mode runs in Pi and needs
[pi-subagents](https://github.com/nicobailon/pi-subagents). Without it, the
agent says so and runs the normal bet.

The advisors are two agent profiles named `council-fable` and `council-astra`.
If either is missing, the council uses its default roster. To create them, use
the advisor profile template in the pi-subagents council prompt.

## Other ways to install

Drop `-g` from the quick start command to install into the current project
only.

Or use the installer, which detects Claude Code, Pi, Codex, opencode and
Hermes and installs into each:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/jarbasmoraes/bet/main/install.sh)
```

To update an installation made with the quick start command:

```bash
npx skills update bet -g
```

## License

MIT. See [`LICENSE`](./LICENSE).
