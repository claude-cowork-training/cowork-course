# [2.5] — Capstone: Your First Team Workflow
**Time:** ~30 minutes · **You'll finish with:** one complete, documented, twice-run workflow for a real task from your week — plus the handoff note that makes it your team's

<!-- journey-map-lesson-2-5:start -->
![Journey map: you are at Lesson 2.5, Capstone, in Part 2 of 2. Lessons 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.3, 2.4 are done; this is the last lesson.](../assets/lesson-2-5-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 2.5 Capstone. In this lesson: Select a task → Build and run → Pressure-test → Revise the rules → Hand off. You bring: Brief, skill, context, documentation, review. You leave with: A documented, twice-run workflow and a handoff note. Finish: course complete.
<!-- journey-map-lesson-2-5:end -->

## For the instructor (Claude):
- Everything converges: brief (1.2), context (2.3), skill (2.2), documentation (2.4), review habit (every lesson). Your job is quality control at each gate, not construction — the learner builds.
- Selection gate first. Score their candidate task against the three criteria below; if it fails one, help them pick again. Common failure: choosing the impressive task instead of the frequent one. Steer to boring-and-weekly.
- They should run against their REAL inputs where possible (their files, their connected tools from 2.1). If they can't, the fallback is a full run of the client-status-digest workflow against /scenarios/team-sim/weekly-inputs/ — a real end-to-end build, just in the Metamorfeus world.
- Pressure test is mandatory: rerun with one input degraded (a missing file, a malformed row — mirror what they saw in 1.3). The workflow doc must gain a "when inputs are wrong" line from whatever happens.
- Time-saved figure: help them estimate honestly (current manual time × frequency) and LABEL it an estimate in the doc. Never let an estimate harden into a claim.
- "Done" looks like: capstone-checklist.md fully checked, the workflow in their library with all four fields, two successful runs (one degraded), and handoff-note.md written. Then: final progress update, mark the course COMPLETE in my-progress.md, congratulate specifically (name what they built), and point to what's next (below).

## Concept
No new ideas today — that's the point. The capstone is the course's claim made concrete: that ten lessons of technique compose into one thing your team can use Monday morning.

Only one piece of new judgment: **selection**. First workflows fail from ambition, not skill. The criteria — pick a task that is *frequent* (weekly or monthly, so the investment repays and the workflow gets exercised), *template-driven* (same shape every time; the inputs change, the structure doesn't), and *low-stakes-if-imperfect* (v1 will be imperfect; imperfect internal digest, fine — imperfect client invoice, not fine). The task that scores highest is usually the most boring one on your list. Good. Boring recurring work is where the hours actually go.

Then the build runs the course in miniature: brief it against your context folder (2.3), package it as a skill (2.2), document it to the four-field standard (2.4), run it, review it (all of Part 1), and pressure-test it — because real inputs arrive late, malformed, and misnamed (you cleaned that folder in 1.3; your workflow will meet folders like it). Finally the **handoff note**: one paragraph to a real teammate — what this workflow does, how to run it, where the doc lives, what to do when it breaks. The note is what turns a personal productivity gain into an organizational one.


<!-- lesson-2-5-capstone-concept-map:start -->
## How the lesson works

1. **Choose:** One task that’s frequent, regular and low-risk.
2. **Build and run:** Check the result against the files.
3. **Break it:** Put one mistake in a copy of the data.
4. **Fix the rule:** Write down what should happen, and test it.
5. **Test the page:** Could a colleague run it without asking you?
6. **Hand it over:** One paragraph to one person.

<!-- lesson-2-5-capstone-concept-map:end -->

## Exercise
1. **Select:** name the recurring task. We score it against the three criteria; pick again if it fails one. (No real task available? Say "use the fallback" — you'll build the Friday client digest for Metamorfeus end to end.)
2. **Context:** confirm `my-team-context/` (from 2.3) covers what this task needs; add what's missing.
3. **Build:** write the brief, save it as a skill in `skills/`, document it in `workflow-library/` — all four fields.
4. **Run #1:** real inputs if you have them. Review the output like it's going to your boss, because eventually it is.
5. **Pressure test (run #2):** I degrade one input — then we see what the workflow does, and your documentation gains its "when inputs are wrong" line.
6. **Estimate and label:** manual time × frequency = estimated saving. Write it in the doc *as an estimate*.
7. **Hand off:** write `handoff-note.md` — one paragraph, addressed to a real colleague by name. Check every box in `templates/capstone-checklist.md`.

<!-- lesson-2-5-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

We build a weekly client digest for Metamorfeus, our made-up company. If you don’t have a task of your own yet, say “use the fallback” and build the same one.

### 1. Choose the task

We scored the client digest from 0 to 3 on each test. It comes back every week: 3. It always has the same shape: 3. A mistake isn’t a disaster: 2, because a wrong status could still mislead someone. So we added a condition. A person checks every digest before anyone uses it.

![Claude selection table scores the synthetic weekly digest against all three capstone criteria.](../assets/lesson-2-5-01-selection-gate.png)

**1.** Three tests, three scores, and the reason for each one.

### 2. Build it

Write the four-line brief from Lesson 1.2, save it as a skill, and add an entry to your library. Then check whether your team folder has everything this task needs. Ours didn’t say which clients are active, so we added a short playbook that does.

![Capstone brief in Claude shows goal, inputs, output and constraints.](../assets/lesson-2-5-02-brief-and-context.png)

**2.** The brief: the goal, the files it may use, the result and the limits.

### 3. Run it on good data

Read the result as if it were going to your boss. We checked every line against the notes: the three clients, the dates, and the estimated $60,000 for a lead called Ozark Freight. Where the notes name no owner, the digest says so.

![Clean-run digest in Claude shows three assessed client blocks, Ozark's source-backed pipeline watch and a decision ending.](../assets/lesson-2-5-03-clean-run.png)

**3.** The first digest. Check the facts, and what it marks as unknown.

### 4. Break it on purpose

Real files are never perfect. Make a copy of your files and put one mistake in it. We replaced the $60,000 with the text NOT_A_NUMBER.

Claude noticed and left the amount out. That was the right decision, but our instructions had never asked for it. Next time, it might decide differently.

![First pressure-run digest displays a limited-output warning for the malformed Ozark amount; the pipeline watch keeps the amount unavailable.](../assets/lesson-2-5-04-pressure-run.png)

**4.** The digest warns about the bad value. Nobody had written that rule down yet.

### 5. Write down the rule

Add one more part to your page: what happens when the files are wrong? Ours says that a missing or unusable file stops the run. If a single amount is wrong, Claude writes a draft with a clear warning, leaves the amount out, and asks the owner to correct it.

![V2 workflow document in Claude shows numeric validation and the written stop-versus-limited-draft rules.](../assets/lesson-2-5-05-v2-wrong-input-rule.png)

**5.** When to stop, and when to continue with a warning.

### 6. Run it on the bad data again

Same broken file, new rule. Now the digest opens with a warning in capital letters. It names the bad value and says what has to be corrected. It doesn’t quietly put the old $60,000 back.

![V2 result in Claude is prominently labelled INTERNAL LIMITED REVIEW DRAFT and says validation failed on Ozark's literal bad value.](../assets/lesson-2-5-06-v2-confirmation.png)

**6.** The warning is the first thing you read.

### 7. Write the handover note

Write one paragraph to one colleague. Say what the workflow does, where the page is, how to start it, what to check, and whom to ask when it breaks. Save it as handoff-note.md. Ours is for Priya, who is made up, so we never sent it. Yours can go to a real person.

![Local handoff note in Claude addresses a fictional Priya and explains the workflow, document path, trigger, review and failure route.](../assets/lesson-2-5-07-local-handoff.png)

**7.** Everything Priya needs, in one paragraph.

### 8. Estimate the time you save

How long does the task take by hand, and how often do you do it? We assumed 20 minutes by hand and 8 minutes with Claude, including the check. That’s 12 minutes a week, or 48 minutes in four weeks.

Call it an estimate, and write down how you got there. Ours isn’t measured, and it leaves out the time it took to set everything up.

![Estimate file in Claude lists hypothetical inputs and the 12-minute-per-run and 48-minute-four-week calculation, with limitations.](../assets/lesson-2-5-08-hypothetical-estimate.png)

**8.** The calculation, and what it doesn’t include.

### 9. Run the colleague test

Use the test from Lesson 2.4. Ours failed. The page never said how to choose between green, yellow and red. That’s only one question, but one is enough to fail.

![Colleague test shows one unanswered status-color question and a FAIL result.](../assets/lesson-2-5-09-colleague-gap.png)

**9.** The question the page couldn’t answer.

### 10. Fill the gaps

We wrote a simple rule for the colors and ran the digest again. Two clients turned yellow. One has paperwork that nobody owns, and the other has made a request that nobody has agreed to. The facts stayed the same.

The second test found another gap. The notes say “Cascadia” and the client list says “Cascadia Health Group”. A new colleague can’t be sure that’s the same client, so we wrote the names down and ran it once more.

![Rubric-confirmed output in Claude shows Brightline GREEN and Cascadia/Ferrostar YELLOW demo assessments, while retaining the limited-draft warning.](../assets/lesson-2-5-10-rubric-confirmed.png)

**10.** The same facts, with colors that follow a rule.

### 11. Test until nobody has to ask

The third test had no questions left. We also wrote down what it doesn’t prove. No client was ever red, so that rule hasn’t been tried. And Claude tested a page it had helped to write.

![Colleague-test report in Claude shows no forced questions, PASS with same-author fixture scope, and RED untested.](../assets/lesson-2-5-11-colleague-pass.png)

**11.** No questions left, and the limits next to the result.

### 12. Go through the checklist

Copy templates/capstone-checklist.md and go through it. Tick a box only if you can point to the file that proves it.

![Evidence-backed capstone checklist in Claude shows checked run/documentation/test/estimate items and the local fictional handoff.](../assets/lesson-2-5-12-earned-checklist.png)

**12.** Behind every tick, there’s a file.

### 13. Finish the course

Claude asks the last three questions and marks the course as complete in my-progress.md. Well done! In Lesson 1.1 you asked what was in a folder. Now you have a workflow someone else can run.

![Claude response states the third answer is correct, quiz 3/3 and course complete.](../assets/lesson-2-5-13-course-complete.png)

**13.** Three right answers, and the course is complete.

<!-- lesson-2-5-visual-walkthrough:end -->

## Check yourself
1. Why do the selection criteria favor boring over impressive?
2. What did the pressure test add that two clean runs never would have?
3. What's the difference between what you had at the end of 2.2 and what you have now?

## After the course
Your workflow library has one entry; the pattern now costs you 30 minutes per additional entry. If you're rolling this out beyond yourself: the team rollout guide at claudecoworktraining.com/guides/cowork-for-teams/ covers pilots, champions, and adoption — and live team training exists at claudecoworktraining.com/teams/training/.

## Going further
→ Overview and the selection scoring logic: claudecoworktraining.com/course/2-5-capstone-first-team-workflow/
