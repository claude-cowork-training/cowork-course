# [2.2] — Plugins and Skills
**Time:** ~25 minutes · **You'll finish with:** a working skill built from your best brief, improved through one deliberate revision cycle

<!-- journey-map-lesson-2-2:start -->
![Journey map: you are at Lesson 2.2, Plugins and Skills, in Part 2 of 2. Lessons 1.1, 1.2, 1.3, 1.4, 1.5, 2.1 are done; 2.3 to 2.5 are ahead.](../assets/lesson-2-2-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 2.2 Plugins and Skills. In this lesson: Draft the skill → Run version 1 → Find the gap → Fix the instructions → Run version 2. You bring: A Part 1 brief worth reusing. You leave with: A reusable skill with a version log. Next: 2.3 Team Context Folder.
<!-- journey-map-lesson-2-2:end -->

## For the instructor (Claude):
- Create a `skills/` folder in the course root during this lesson (learner instructs it; explain that real Claude skills live in the product's skills system — this folder is the course's working format and transfers directly).
- The learner turns a brief they already wrote (the 1.2 payment-status brief or 1.4 report brief) into a skill using templates/skill-template.md. Don't write it for them — draft together, learner decides each field.
- The first run must surface at least one imperfection. If the output is somehow perfect, introduce the variation test (run it against different inputs) until something breaks — the maintenance loop IS the lesson.
- "Done" looks like: `skills/[their-skill-name].md` exists, has been run twice, and version 2's instructions differ from version 1's in at least one deliberate way, noted at the bottom of the file.
- Quiz, update progress, offer 2.3.

## Concept
By now you've written briefs good enough that retyping them weekly would be absurd. A **skill** is a saved brief with the judgment written in: goal, steps, what good output looks like, where things go — written the way you'd brief a new colleague, in plain language. Trigger it with a phrase; skip the retyping forever.

What earns skill-ification? Recurrence and stability. A task you run weekly with the same *shape* (inputs change, structure doesn't) is a skill. A one-off is just a brief. The monthly report from 1.4 is a perfect skill; "figure out this weird invoice situation" from 1.2 is not — unless invoice situations turn out to be weekly, in which case congratulations, that's a skill too.

The part nobody tells you: **skills are drafts forever**. The first run always reveals an assumption you didn't write down — the report skill that never says what to do when a metric is missing, the digest skill that doesn't cap section length. The improvement loop is the actual discipline: run it, find the gap between what you got and what you meant, fix *the instructions* (not the output — fixing the output helps once, fixing the skill helps every week after), and run it again. A skill that's been through three of these cycles is worth ten that haven't been run at all.

**Plugins**, briefly: prebuilt capabilities you add rather than write — think of them as skills someone else maintains. The build-vs-add question is the same as anywhere: add for generic needs, build for anything with your team's judgment in it.


<!-- lesson-2-2-revision-concept-map:start -->
## How the lesson works

1. **Write version 1:** The goal, the files, the steps, and what good looks like.
2. **Run it:** Keep the result, even if it isn’t right.
3. **Find the gap:** What did Claude do that you didn’t want?
4. **Fix the instructions:** Change the skill, not the report.
5. **Run version 2:** Same files. Did the fix work?

<!-- lesson-2-2-revision-concept-map:end -->

## Exercise
1. **Choose:** which brief from Part 1 would you actually rerun — the payment-status one, the monthly report, or the research decomposition? Pick one.
2. **Draft it as a skill:** create `skills/` in the course root, copy `templates/skill-template.md` into it, and fill it in together with me — you decide every field, especially "what good looks like."
3. **Run it:** trigger the skill against the same scenario files. Then hunt the gap: name one thing the output did that you didn't intend, or one decision it made that your instructions never covered. (There is one. There always is.)
4. **Fix the skill, not the output:** revise the instruction that caused it. Log the change at the bottom of the skill file: "v2 — added X because first run did Y."
5. **Run it again** and confirm the fix held.

<!-- lesson-2-2-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

We use the monthly report from Lesson 1.4. You can choose another brief of your own.

### 1. Open the template

Open templates/skill-template.md. It has eight fields: the name, the phrase that starts it, the goal, the input files, the steps, what good looks like, the output, and what to do when something is wrong with the files.

![Claude source viewer shows the eight skill-template fields and its initial revision log.](../assets/lesson-2-2-01-skill-template.png)

### 2. Fill it in

Create a folder called skills and save your copy there. Claude helps, and you decide every field. Be exact about which files it may use. Keep a copy of version 1, so you can compare it later.

![V1 skill shows the conversation trigger and explicit course-format limitation in red, with the three allowed sources in yellow.](../assets/lesson-2-2-02-saved-v1-skill.png)

### 3. Run it

Start the skill with the phrase you chose. This is ours:

**Say this to Claude:**

```text
Run my monthly leadership report for May 2026, using scenarios/report-inputs/monthly-metrics.csv, version v1, label original.
```

Claude reads the skill, follows it and saves a new report in skills/runs. Your Word report from Lesson 1.4 stays as it was.

![V1 trigger in Claude names May 2026, the CSV, version and output label, and instructs preservation of earlier files.](../assets/lesson-2-2-03-v1-trigger.png)

### 4. Find what you forgot

Read the report and look for one thing you didn’t intend. Here’s ours. Dana’s notes say that the renewal talks with Ferrostar start this month, in May. The report says so, and then lists them again under “Next month”. Nothing in the notes says that.

The instructions didn’t say what to do when the notes have no plans for next month. Now you know what’s missing.

![V1 report highlights its unsupported Next month renewal item in red and the source-consistent this-month renewal context in yellow.](../assets/lesson-2-2-04-real-v1-gap.png)

### 5. Fix the instructions

Leave the report alone and change the skill. We added two rules. Keep every fact in the month it belongs to. And if there are no plans for next month, say so. Claude may still suggest something, as long as it’s marked as a suggestion.

![V2 skill’s temporal-source check preserves source timing, explicitly marks unknown priorities and labels proposed actions.](../assets/lesson-2-2-05-v2-temporal-rule.png)

### 6. Write down what you changed

At the bottom of the skill, note the date, what you changed and why. Keep version 1 next to version 2. When someone asks why the rule is there, the answer is in the file.

![V2 skill shows the dated cause-and-change revision log in red and non-overwriting output/validation rules in yellow.](../assets/lesson-2-2-06-v2-revision-log.png)

### 7. Run it again

Same month, same files, new version.

**Say this to Claude:**

```text
Run my monthly leadership report for May 2026, using scenarios/report-inputs/monthly-metrics.csv, version v2, label temporal-fix.
```

This time the renewal stays in May. Under “Next month”, the report says that no priorities are given. It suggests asking Dana about June, and marks that as a suggestion. The figures are the same in both reports.

![V2 report marks unspecified next-month priorities and a clearly labelled suggested action in red; the this-month source facts remain in yellow.](../assets/lesson-2-2-07-v2-successful-rerun.png)

### 8. Answer three questions

Claude asks what makes a task worth a skill, why you fix the instructions and not the result, and why a skill that works is still a draft. Then ask it to save your progress in my-progress.md.

![Claude completion summary confirms quiz 3/3 and Lesson 2.2 saved, with the preserved skill versions, separate report runs and course-format limitation.](../assets/lesson-2-2-08-quiz-course-skill-complete.png)

<!-- lesson-2-2-visual-walkthrough:end -->

## Check yourself
1. What two properties make a task worth turning into a skill?
2. Why fix the skill's instructions instead of just correcting the output?
3. Your skill ran perfectly today. Why is it still a draft?

## Going further
→ Overview, plugin picks for business teams, and scheduled tasks: claudecoworktraining.com/course/2-2-plugins-and-skills/
