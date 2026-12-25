# [1.4] — Documents and Decks
**Time:** ~25 minutes · **You'll finish with:** a leadership-ready May report built from a CSV, context notes, and an example — then a deck version of it

<!-- journey-map-lesson-1-4:start -->
![Journey map: you are at Lesson 1.4, Documents and Decks, in Part 1 of 2. Lessons 1.1, 1.2, 1.3 are done; 1.5 to 2.5 are ahead.](../assets/lesson-1-4-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 1.4 Documents and Decks. In this lesson: Draft without an example → Add the example → Check against the notes → Reshape into slides. You bring: Redirect, don't redo (1.2); source checks (1.3). You leave with: A Word report and a five-slide deck. Next: 1.5 Agents and Parallel Work.
<!-- journey-map-lesson-1-4:end -->

## For the instructor (Claude):
- The core teaching: an example file is worth more than a page of format instructions. The exercise proves it by generating the report *without* the example first, then *with* it.
- Enforce Dana's notes: the pipeline dip must be explained (cleanup, not demand), Tomás's 91% must appear as a risk, the Cascadia milestone payment must be called out. If your own draft misses one, let the learner catch it in review — that's the lesson working.
- Produce the report as a Word document (.docx) and the deck as a real .pptx so the learner sees actual output files, not markdown pretending.
- "Done" looks like: `may-report.docx` and `may-report-deck.pptx` in the course root, matching the April example's structure, with all three of Dana's notes reflected.
- Quiz, update progress, offer 1.5.

## Concept
The gap between "AI-generated draft" and "document you'd actually send" is almost never writing quality. It's three inputs most people don't provide.

**The data** — obviously. Here, `monthly-metrics.csv`.

**The context that isn't in the data** — the human knowledge that turns numbers into a story. May's pipeline number *fell*, and the data can't tell you that's because two stale leads were cleaned out, not because demand dropped. Without `notes-from-dana.md`, any honest draft would report the dip as bad news. Feeding Claude the "here's what the numbers don't say" file is the single highest-leverage habit in document work.

**An example of done** — `last-month-report-example.md` shows April's report: its structure, its length discipline, its table format, its voice. One good example replaces paragraphs of format instructions and outperforms them, because it encodes decisions nobody thinks to spell out (like leading with a one-line headline).

Same inputs, different container: once the report exists, "turn this into a five-slide deck for the same audience" is a *reshaping* task, not a rewriting one. The thinking is done; only the packaging changes. That's why document-then-deck beats deck-from-scratch.

## Exercise (uses /scenarios/report-inputs/)
1. **Without the example:** *"Write Metamorfeus's May 2026 report from monthly-metrics.csv and notes-from-dana.md."* Skim my draft. It's probably fine — and probably shaped nothing like what leadership expects.
2. **With the example:** *"Redo it matching the structure, length, and voice of last-month-report-example.md exactly. Save as may-report.docx in the course root."* Compare. Name two decisions the example made for you.
3. **Review against Dana's notes:** check all three landed — milestone payment called out, pipeline dip explained correctly, Tomás's utilization framed as risk. If one is missing, don't fix it yourself: tell me what's wrong and have me revise. (Redirect, don't redo — lesson 1.2's habit.)
4. **Reshape:** *"Turn may-report.docx into a 5-slide leadership deck, may-report-deck.pptx: headline, numbers, drivers, risks, next month."* Open it. Review the risk slide especially.

<!-- lesson-1-4-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

You’re writing the May report for Metamorfeus, the made-up company from the earlier lessons.

### 1. Set up the task

If you start a new conversation, this request tells Claude where you are in the course. It also keeps the example closed for now, so you can see later what it changes.

**Say this to Claude:**

```text
Read START-HERE.md, instructor/INSTRUCTOR.md, my-progress.md and lessons/1-4-documents-and-decks.md. Start Lesson 1.4 only. Introduce the exercise, then wait. Do not open last-month-report-example.md until the with-example stage.
```

![Claude introduces the three report inputs and confirms the April example stays unopened for the first draft.](../assets/lesson-1-4-01-introduction.png)

### 2. Ask for a first draft

**Say this to Claude:**

```text
Write Metamorfeus’s May 2026 report from monthly-metrics.csv and notes-from-dana.md in scenarios/report-inputs/. Do not open last-month-report-example.md yet. Show the draft here for review.
```

The draft is correct, but Claude chose the shape: a summary, a table with six figures, and its own order. Is that what your leadership expects?

![The without-example draft has a summary and a six-metric April-to-May comparison table.](../assets/lesson-1-4-02-without-example.png)

### 3. Show Claude an example

Now let Claude read April’s report and write the May report the same way.

**Say this to Claude:**

```text
Redo it matching the structure, length and voice of scenarios/report-inputs/last-month-report-example.md. Save a real may-report.docx in the course root. Keep Dana’s context and correct May-versus-April arithmetic; do not invent the Cascadia payment amount.
```

Open the Word file. It starts with a headline, shows four figures instead of six, and fits on one page. You didn’t have to explain any of that. The example did.

![The one-page May Word report follows April’s headings and four-metric three-column table.](../assets/lesson-1-4-03-word-report.png)

### 4. Check the facts

Dana’s notes contain three things the report must say. Look for each one:

- Revenue includes the first payment from Cascadia.
- The pipeline fell because two old leads were removed, not because demand dropped.
- Tomás is at 91% utilization. That’s a risk, not a success.

Then check the numbers against the table. If something is wrong, tell Claude and let it correct the file. We caught a small slip: Claude said the report’s table had two columns, but it has three. The report itself was right.

![The learner reviews Dana’s context and figures; Claude confirms the report and corrects its table-column description.](../assets/lesson-1-4-04-context-review.png)

### 5. Turn the report into slides

**Say this to Claude:**

```text
Turn may-report.docx into a real 5-slide leadership deck, may-report-deck.pptx, in the course root: headline, numbers, drivers, risks, next month. Reshape the finished report, preserving the figures and Dana’s context. Keep text editable and readable.
```

Open the deck and read every slide. It’s a normal PowerPoint file, so you can edit the text.

![The first slide of the five-slide PowerPoint deck states May revenue of $83.6k and 5.7 percent growth.](../assets/lesson-1-4-05-deck-headline.png)

### 6. Look hard at the risk slide

Slides shorten things, and a risk is easy to lose that way. On slide 4, check that Tomás’s 91% is still called a risk and isn’t hidden behind the team’s 75%. The drop in the pipeline should still have its reason, and the Ferrostar renewal should still be there.

![Slide four shows Tomás at 91 percent as a capacity risk, the pipeline cleanup explanation and Ferrostar renewal.](../assets/lesson-1-4-06-risk-slide.png)

### 7. Answer three questions

Claude asks what Dana knew that the numbers didn’t show, why one example beats long instructions, and why the slides come from the finished report. Take them one at a time.

![Claude confirms the deck review and asks only the first of three Lesson 1.4 quiz questions.](../assets/lesson-1-4-07-quiz-question.png)

### 8. Check your progress

Ask Claude to save your progress, then open my-progress.md. Lesson 1.4 should be there, with both files: may-report.docx and may-report-deck.pptx.

![Claude confirms quiz 3/3 and the saved Lesson 1.4 progress row naming the Word report and PowerPoint deck.](../assets/lesson-1-4-08-complete.png)

<!-- lesson-1-4-visual-walkthrough:end -->

## Check yourself
1. What information did notes-from-dana.md contain that no amount of staring at the CSV could produce?
2. Why does one example file usually beat detailed formatting instructions?
3. Why build the deck from the finished report instead of from the raw inputs?

## Going further
→ Overview plus document-type patterns (proposals, memos, one-pagers): claudecoworktraining.com/course/1-4-documents-and-decks/
