# [1.2] — Your First Task
**Time:** ~20 minutes · **You'll finish with:** a completed multi-step task and a reusable 4-line brief format

<!-- journey-map-lesson-1-2:start -->
![Journey map: you are at Lesson 1.2, Your First Task, in Part 1 of 2. Lesson 1.1 is done; 1.3 to 2.5 are ahead.](../assets/lesson-1-2-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 1.2 Your First Task. In this lesson: Send a weak brief → Upgrade the brief → Redirect mid-task → Check the total. You bring: The open course folder and a review habit. You leave with: A payment summary and a reusable 4-line brief. Next: 1.3 Working With Files.
<!-- journey-map-lesson-1-2:end -->

## For the instructor (Claude):
- Teach the loop (brief → plan → execute → review) with the Concept below, then immediately apply it in the exercise — don't teach all four stages abstractly before doing anything.
- In the exercise, when the learner gives the weak brief, deliberately show them your *plan* before executing and let them see where it's underspecified. Then have them upgrade the brief and compare plans.
- Practice course-correction: mid-task, have the learner change one requirement and show that redirecting beats restarting.
- "Done" looks like: `brightline-payment-status.md` exists, built from the *upgraded* brief, and the learner has redirected you once mid-task.
- Quiz, update progress, offer lesson 1.3.

## Concept
Every task you give Claude runs the same loop, and once you see it, you'll never write a one-line request again.

**Brief:** what you tell Claude. The quality of everything downstream is set here. A good brief answers four questions in about four lines: what's the *goal*, what are the *inputs* (which files, which folder), what should the *output* be (a file? what name? what format?), and what are the *constraints* (length, tone, what to exclude).

**Plan:** before doing multi-step work, Claude proposes how it will proceed. This is your cheapest intervention point — correcting a plan costs seconds; correcting a finished output costs the whole task.

**Execute:** Claude does the work. You don't have to watch, but you can — and you can interrupt.

**Review:** you check the output. Not everything, but the things that matter: the numbers, the claims, anything going to a client.

The most underused move in this loop is **course-correcting mid-task**. If you see the plan or the early output drifting, say so immediately — "actually, exclude the May invoice" — rather than letting it finish and starting over. Claude keeps everything else and adjusts. People trained on chat tend to abandon and re-prompt; people trained on delegation redirect.

## Exercise (uses /scenarios/messy-folder/)
Metamorfeus scenario: Dana's todo list says to chase Brightline's unpaid invoice — but which ones, and for how much?

1. **Weak brief first.** Tell me: *"Figure out the Brightline invoice situation."* — I'll show you my plan. Notice what I had to guess: output format? Include the May retainer? A file or just an answer?
2. **Upgrade it.** Now give the 4-line version. For example: *Goal: a payment-status summary for Dana. Inputs: the three Brightline invoice files in scenarios/messy-folder. Output: brightline-payment-status.md in the course root — a table of invoice #, date, amount, plus total outstanding. Constraints: flag anything ambiguous instead of guessing.* Compare my new plan to the first one.
3. **Redirect mid-task.** While I'm working, add: *"Also note which invoice todo.txt says to chase."* Watch it get folded in without a restart.
4. **Review:** check the total against the three files yourself. (Instructor: the May invoice is deliberately vague — "$6,000, sent 6/2?" — the correct output *flags* this rather than asserting it. Make sure that lands.)

<!-- lesson-1-2-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

Dana works at Metamorfeus, our made-up company. Dana’s to-do list says to chase Brightline about an unpaid invoice. But which one, and for how much?

Not sure how to open the course folder? [Lesson 1.1 shows you](https://claudecoworktraining.com/course/1-1-what-is-cowork/).

### 1. Send a vague request

**Say this to Claude:**

```text
Figure out the Brightline invoice situation.
```

In this lesson, Claude shows you its plan first and doesn’t save anything yet.

![Claude composer with the vague Brightline request and step 1 marking the request and Send control.](../assets/lesson-1-2-step-01-weak-brief.png)

### 2. See what Claude had to guess

Read the plan and its assumptions. In our run, Claude said it would most likely count a rough note about May in the total. It also asked whether to assume that everything is still unpaid. The files don’t settle either question.

Fix that now, before Claude writes anything.

![Claude lists assumptions from the weak brief; step 2 highlights the ambiguous May retainer and the unsupported outstanding assumption.](../assets/lesson-1-2-step-02-check-assumptions.png)

### 3. Write it again in four lines

Send the request again with all four parts.

**Say this to Claude:**

```text
Goal: a payment-status summary for Dana.
Inputs: the three Brightline invoice files in scenarios/messy-folder.
Output: brightline-payment-status.md in the course root, with invoice number, date, amount and a clearly labeled total.
Constraints: flag ambiguity instead of guessing; keep the May retainer separate and do not treat missing payment evidence as confirmed non-payment.
```

The last line does a lot of work. It tells Claude what to do when the files aren’t clear.

![The four-line brief typed in Claude, with step 3 outlining goal, inputs, output, constraints and Send.](../assets/lesson-1-2-step-03-four-line-brief.png)

### 4. Compare the two plans

The new plan uses exactly three files, keeps the May note separate and names the file it will create. The total is now called “total invoiced”, because the files don’t show what has been paid.

When the plan matches your brief, tell Claude to go ahead and to pause before it saves.

![Claude-generated comparison of weak and upgraded plans, with step 4 highlighting the separate May note and corrected total label.](../assets/lesson-1-2-brief-vs-vague.png)

### 5. Add something halfway

You’ve just remembered something. Don’t start again. Say it in the same conversation.

**Say this to Claude:**

```text
Also note which invoice todo.txt says to chase.
```

Claude adds it and keeps the rest of the task as it was. You don’t need the pause in real work. We used it here so you can see the moment clearly.

![Claude pauses before saving and the composer contains the todo.txt redirect; step 5 marks the new requirement and Send.](../assets/lesson-1-2-plan-and-redirect.png)

### 6. Read the closing message

Claude says it saved brightline-payment-status.md, and that Dana’s list points to the March invoice, MM-2026-031, for $11,470. That’s only a message, though. The file is what counts.

![Claude confirms saving brightline-payment-status.md and incorporating the todo.txt redirect, highlighted as step 6.](../assets/lesson-1-2-step-06-redirect-incorporated.png)

### 7. Check the total

Open the file from your course folder and compare it with the invoices.

| Invoice | Calculation | Amount |
| --- | --- | --- |
| March | 62 hours × $185 | $11,470 |
| April | 54 hours × $185, plus $500 | $10,490 |
| Together | March and April | $21,960 |

That’s what Brightline was billed. It doesn’t prove that the money is still owed.

![The saved payment summary in Markdown Preview, with step 7 outlining the $21,960 total and the note that it is not a confirmed amount still owed.](../assets/lesson-1-2-payment-status-table.png)

### 8. Check the unclear parts

Scroll down. The $6,000 for May has no invoice number and no date, so it isn’t in the total, and the file says why. Then open todo.txt and check that it really names MM-2026-031. If you find a mistake, tell Claude.

![The saved file flags May as not in the total and identifies the March invoice from todo.txt, outlined as step 8.](../assets/lesson-1-2-step-08-review-may-and-chase.png)

### 9. Answer three questions

Claude asks about the four parts of a brief, why the plan is the cheapest place to fix a problem, and why the May note stays separate. Then ask it to save your progress in my-progress.md.

![Claude confirms Lesson 1.2 complete with 3 out of 3 quiz answers, saved progress and no start of Lesson 1.3, highlighted as step 9.](../assets/lesson-1-2-step-09-quiz-complete.png)

<!-- lesson-1-2-visual-walkthrough:end -->

## Check yourself
1. What are the four parts of a good brief?
2. Why is the plan stage the cheapest place to fix a problem?
3. In the exercise, why was flagging the May invoice better than including it in the total as fact?

## Going further
→ Overview and more brief examples: claudecoworktraining.com/course/1-2-first-task/
