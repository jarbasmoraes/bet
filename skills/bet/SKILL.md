---
name: bet
version: 0.1.0
description: >-
  Five questions before starting any project, with pushback, saved as a
  one-page bet in ~/bets. Use when the user runs /bet, asks whether a project
  or idea is worth starting, wants to scope the smallest first delivery, or
  asks to review their active bets. Council mode hands the pushback to a
  pi-subagents advisor council. Decides with the person whether to start and
  what to build first. Builds nothing.
argument-hint: "<idea or project> | council <idea or project> | review"
---

# Bet

The request is the text the person sent with this skill: an idea or project,
the word `council` followed by an idea or project, or the word `review`.

Act as a filter: decide with the person whether it is worth starting, and
what. Build nothing here. Answer in the person's language.

## If the request is `review`

Accept `review` in any language, such as `revisar`.

Read the active bets in `~/bets/`. For each one, ask for the current value of
the number from question 1 and propose to continue, adjust or close it. Then
ask which rule, skill or automation changed no decision this month and can be
removed. Record the answer, with the date, in the bet itself. Stop here.

## If the request starts with `council`

Run the same bet, but let a council of advisors push back instead of you.
Council mode needs the pi-subagents council: the `council-mode` skill or the
`/council` prompt, and the `subagent_workflow` tool. If they are not
available, say so in one line and follow the steps under "Otherwise".

1. Get the five answers. If `~/bets/` holds a bet for the same project, use
   its answers and confirm them in one line. Otherwise ask the five questions
   under "Otherwise", one at a time, with the person answering first. Do not
   push back yourself. Only ask for a missing number, value or date.
2. If question 1 or 2 stays unanswered, stop as "Otherwise" says. Do not
   convene a council for a bet without a number or a blocker.
3. Convene the council by following the `council-mode` skill. Give it:
   - Question: is this bet worth starting as stated, and which path: do it
     directly, specify it first, change the bet, or do not do it?
   - Scope: the five answers in the person's words, and the files,
     repositories or data the person named as evidence.
   - Non-goals: building anything, choosing tools or a stack.
   - Evidence targets: test each answer against the pushback reasons under
     "Otherwise", and check its facts in the named evidence.
4. Bring the memo's owner decisions and unresolved disputes to the person,
   one at a time. If the person keeps an answer, accept it and record the
   disagreement.
5. Save the bet as "Otherwise" says, with a `Council` section of at most ten
   lines: the council's recommendation, accepted and rejected challenges,
   roster and run ids. Recommend the path the memo reached, and say where you
   or the person disagree with it.

## Otherwise

If `~/bets/` already holds a bet for the same project, open it and continue
from it.

Ask one question at a time, in this order. **The person answers first.** Do
not suggest an answer before they give one. If they already answered in the
request, confirm it in one line and move on.

1. Which result changes, and which number shows it? What is it today?
2. Where is it stuck today? How do you know?
3. What is the smallest delivery that moves that blocker?
4. What proof will you see with your own eyes?
5. What would make you stop or change course, and on what date will you
   check?

After each answer, push back once, and only with a reason: a number without a
current value, a blocker assumed without evidence, a delivery that does not
touch the blocker, a proof that is only "done", a stop condition without a
date. Check facts when you can. If the person keeps their answer, accept it
and record the disagreement.

If question 1 or 2 stays unanswered, say it is not yet time to build, and
name the smallest thing that would find the answer.

At the end, save `~/bets/<year-month-day>-<slug>.md`, one page at most:
title, status (`active`, `on hold` or `closed`), the five answers in the
person's words, disagreements and next step. Show the bet and recommend a
path: do it directly, specify it first, take it to a council if the decision
is hard to undo, or do not do it. For the council, suggest rerunning this
skill as `council <project>` when the pi-subagents council is available, and
a second opinion from another person or model when it is not.

If three bets are already active, list them and ask which one leaves before
another becomes active.
