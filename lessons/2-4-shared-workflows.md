# [2.4] — Shared Workflows
**Time:** ~25 minutes · **You'll finish with:** your 2.2 skill documented to the four-field standard, a workflow library started, and the colleague test passed

<!-- journey-map-lesson-2-4:start -->
![Journey map: you are at Lesson 2.4, Shared Workflows, in Part 2 of 2. Lessons 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.3 are done; 2.5 is ahead.](../assets/lesson-2-4-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 2.4 Shared Workflows. In this lesson: Document yours → Colleague test → Fix and re-test → Document someone else's → Index the library. You bring: Your 2.2 skill and your 2.3 team folder. You leave with: A workflow library with an index and two entries. Next: 2.5 Capstone.
<!-- journey-map-lesson-2-4:end -->

## For the instructor (Claude):
- Core mechanic: the colleague test. You role-play a teammate who has never seen the workflow, following ONLY the learner's documentation — no charitable inference. When the doc says "the usual folder," you ask "which folder?" Every question you're forced to ask is a documentation gap; keep a list.
- The learner documents their 2.2 skill first (they know it best), fixes gaps, re-tests. Then the harder rep: they document a workflow they DON'T own — the Metamorfeus monthly report, from the playbook and lesson 1.4 experience — and discover which steps lived in Dana's head.
- Enforce naming: entries follow area-cadence-name (e.g., reporting-monthly-business-report). Reject "my workflow v2 final" style names on sight, kindly.
- "Done" looks like: `workflow-library/` exists in the course root with an index.md and two entries, and the learner's own entry survived the colleague test with zero forced questions on the second pass.
- Quiz, update progress, offer 2.5.

## Concept
Your 2.2 skill has a flaw you can't see: it works because *you* run it. You know which folder "the inputs" means, what to do when the CSV is late, and why the risks section can't be skipped. None of that is written down, so the workflow's real documentation is your memory — which takes vacations, changes jobs, and forgets.

A **shared workflow** is a skill plus the four fields that let someone else run it: **trigger** (what phrase or event starts it), **inputs** (exactly what it needs and exactly where that lives), **output** (name, format, destination), **owner** (who fixes it when it breaks — every workflow breaks eventually, and "everyone's" workflows are no one's). The `templates/workflow-brief.md` file is this standard as a form.

The quality bar is the **colleague test**: could a teammate who's never seen this workflow run it from the documentation alone, asking you nothing? Not "could they figure it out" — *asking you nothing*. Every question they'd need to ask is a step still living in your head. The test is brutal and cheap, and this lesson runs it with Claude playing the colleague, which means you can fail privately and fix everything before a human ever depends on the doc.

Libraries scale on **naming**. `reporting-monthly-business-report` sorts, searches, and self-describes; `dana's thing (new)` does none of that. The convention barely matters; *having* one before entry five matters enormously.

## Exercise (uses your skills/ folder from 2.2 and /scenarios/team-sim/playbooks/)
1. **Set up the library:** create `workflow-library/` in the course root with an `index.md` table: name, trigger, owner, last-verified date.
2. **Document your own:** write your 2.2 skill's library entry using `templates/workflow-brief.md`. All four fields, no "the usual folder" hand-waving.
3. **The colleague test, round one:** say *"run the colleague test on my entry"* — I become a teammate seeing it cold and follow it literally, asking every question the doc forces. Expect three to five. Nobody passes round one.
4. **Fix and re-test:** patch every gap in the doc (not by explaining to me — by editing the entry), then round two. Target: zero forced questions.
5. **The harder rep:** document the Metamorfeus monthly report — a workflow you *don't* own — from `playbooks/monthly-report-playbook.md` and your 1.4 experience. List the questions you couldn't answer. That list is exactly what makes shared documentation valuable: you've just found the knowledge that would leave with Dana.

<!-- lesson-2-4-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

We document two workflows: our own report from Lesson 2.2, and one that belongs to Dana at our made-up company, Metamorfeus.

### 1. Write down your workflow

Copy templates/workflow-brief.md and fill in the four fields for your skill. Don’t polish it. Our first try asks for “the monthly metrics, Dana notes and April example from the course report-inputs folder”. That’s perfectly clear to the person who wrote it.

![The first version of the workflow page, with its trigger, inputs, output and owner.](../assets/lesson-2-4-01-initial-workflow-brief.png)

**1.** These are the fields. What would a new colleague still have to ask?

### 2. Let Claude play the colleague

**Say this to Claude:**

```text
Run the colleague test on my entry. Follow only its documentation, list every forced question and the wording that caused it, and preserve the first test before changing the entry.
```

Claude follows your page word by word and stops when something is missing. Ours got stuck almost at once, because it couldn’t find the files. It came back with ten questions, such as which year, which file names, and what to do if the report already exists. Expect a few of your own. Nobody passes the first time.

![First colleague-test report in Claude showing the literal walk-through blocked at missing input locations.](../assets/lesson-2-4-02-colleague-test-gaps.png)

**2.** The test gets stuck here. Each stop is a question the page didn’t answer.

### 3. Fix the page

Don’t answer the questions in the conversation. The next colleague won’t see that. Put every answer into the entry itself. Ours now names the exact folder, the version of the skill and the month, and says what to do when a file is missing or wrong.

![The corrected workflow page, which now names the exact folder, the version of the skill and the month.](../assets/lesson-2-4-03-explicit-root-version-trigger.png)

**3.** The folder and the version of the skill are now written down.

### 4. Test it again

Run the same test again. You pass when there are no questions left. “They could probably work it out” isn’t a pass.

Ours passed, with limits worth knowing. It was tested for May 2026 only. Nobody ran a new report. And Claude tested a page it had helped to write, so a real colleague is still the better test.

![Second colleague-test report showing no remaining in-scope questions, the metrics-path and stale-header caveats, and the documentation-only PASS result.](../assets/lesson-2-4-04-second-test-pass-and-limits.png)

**4.** No questions left for this example. The limits are written next to the result.

### 5. Write down someone else’s workflow

Now try one you don’t own: Dana’s monthly business report. Use scenarios/team-sim/playbooks/monthly-report-playbook.md and what you remember from Lesson 1.4. This is harder, because you can only write what you can find. Where something is missing, leave it open and say so.

![Dana-owned business-report brief in Claude showing fictional ownership and clarification-pending status.](../assets/lesson-2-4-05-dana-owned-workflow.png)

**5.** The status is honest: still waiting for Dana’s answers.

### 6. List what only the owner knows

We ended up with eleven questions for Dana. Who receives the report? When is a number so surprising that it needs an explanation? What do you write when nobody knows the reason? The playbook doesn’t say.

You can add your own ideas, but mark them as proposals. Don’t invent a rule, and don’t invent a reason. This list shows what your team would lose if Dana left.

![Corrected question table in Claude shows no defined surprising-number threshold, unspecified handling for unknown causes, and proposed conventions explicitly not approved by Dana.](../assets/lesson-2-4-06-source-gaps-and-proposals.png)

**6.** The playbook wants a reason for every change, but doesn’t say what to do when there isn’t one.

### 7. Build the library

Put both entries in a folder called workflow-library and add an index with the name, the trigger, the owner and the date it was last checked. Write down what was checked, too. A date alone makes an untested page look finished.

![Workflow library index in Claude with two named entries, distinct fictional owners and verification states.](../assets/lesson-2-4-07-library-index.png)

**7.** One entry has been tested. The other one says that it hasn’t.

### 8. Answer three questions

Claude asks about the four fields, when the colleague test counts as passed, and what the open questions about Dana’s report tell you. Then ask it to save your progress in my-progress.md.

![Claude completion response states the third answer is correct, quiz 3/3 and Lesson 2.4 complete.](../assets/lesson-2-4-08-quiz-complete.png)

**8.** All three answers are right, and the lesson is finished.

<!-- lesson-2-4-visual-walkthrough:end -->

## Check yourself
1. What are the four fields, and which one prevents the "everyone's workflow is no one's workflow" failure?
2. What's the pass condition of the colleague test — and why is "they could figure it out" a fail?
3. In step 5, what did the unanswerable questions represent?

## Going further
→ Overview and naming conventions that scale: claudecoworktraining.com/course/2-4-shared-workflows/
