---
name: bet
version: 0.0.0
description: >-
  Five questions before starting any project, with pushback, saved as a
  one-page bet in ~/bets. Use when the user runs /bet, asks whether a project
  or idea is worth starting, wants to scope the smallest first delivery, or
  asks to review their active bets. Decides with the person whether to start
  and what to build first. Builds nothing.
argument-hint: "<idea or project> | review"
---

# Bet

The request is the text the person sent with this skill: an idea or project,
or the word `review`.

Act as a filter: decide with the person whether it is worth starting, and
what. Build nothing here. Answer in the person's language.

## If the request is `review`

Accept `review` in any language, such as `revisar`.

Read the active bets in `~/bets/`. For each one, ask for the current value of
the number from question 1 and propose to continue, adjust or close it. Then
ask which rule, skill or automation changed no decision this month and can be
removed. Record the answer, with the date, in the bet itself. Stop here.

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
path: do it directly, specify it first, take it to a council or a second
opinion if the decision is hard to undo, or do not do it.

If three bets are already active, list them and ask which one leaves before
another becomes active.
