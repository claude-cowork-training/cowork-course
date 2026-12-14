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
## Visual walkthrough: document, test, revise and share

Follow a real Claude Desktop exercise with fictional Alex and synthetic Metamorfeus sources. Turn the saved Lesson 2.2 course-format Markdown skill into a documented workflow: trigger, exact inputs, output and owner. Preserve the thin first draft and its 10 actual colleague questions, revise the documentation, and repeat a literal documentation-only role-play. This existing conversation is not reset memory, and no new monthly report is generated. The harder entry documents Dana's workflow without pretending unanswered business rules are known. Numbered circles now have target arrows and matching step legends; lossless PNG privacy crops preserve source pixels without resampling.

### 1. Document your own workflow before testing it

A shared workflow records trigger, inputs, output and owner. Alex's genuine initial draft uses the course template and the area-cadence-name convention, but still leaves details such as the exact inputs and output name implicit. This fictional learner's choices are preserved before the test; they are not a recommended finished brief. The saved Lesson 2.2 skill is a course Markdown working format and conversation trigger, not an installed Claude skill or plugin.

![Real Claude Desktop viewer showing Alex's fictional initial workflow brief, with a numbered circle and arrow pointing to its trigger, inputs, output and owner fields.](../assets/lesson-2-4-01-initial-workflow-brief.png)

**Step legend**

1. **Review the initial workflow fields** — Read the trigger, inputs, output and owner; note which details a new colleague would still need.

### 2. Let the first colleague test expose the gaps

Claude role-plays a new teammate using only the initial entry, without filling gaps from the earlier conversation. The saved first test reports 10 questions and blocks at locating the inputs. They cover the year/month scope, root and filenames, pinned skill, output naming and destination, collision handling, invalid inputs and how to reach the fictional owner. The source lesson suggests three to five questions; this actual run found ten. This is a documentation-only role-play in the existing conversation, not a memory reset or a newly executed report.

```text
Run the colleague test on my entry. Follow only its documentation, list every forced question and the wording that caused it, and preserve the first test before changing the entry.
```

![Actual saved first colleague-test report in Claude showing the literal walk-through blocked at missing input locations, with circle 2 and an arrow to the failed walk-through.](../assets/lesson-2-4-02-colleague-test-gaps.png)

**Step legend**

2. **Review the blocked literal walk-through** — Identify the questions the document forces a new colleague to ask before the workflow can proceed.

### 3. Fix the document, not just the conversation

The revised entry makes the root, exact v2 skill and hash, supported month and trigger explicit. It also names each input, validates the CSV and notes, defines a new output filename, stops on collisions or bad inputs, and gives fictional Alex a local clarification route. The separate revision log maps all ten first-pass questions to written fixes. This is verified only for the concrete May 2026 example; the parameterized metrics slot does not authorize an untested alternative source path.

![Real revised workflow brief in Claude with circle 3 and an arrow highlighting the explicit course root and pinned v2 skill, above the May 2026 scope and trigger.](../assets/lesson-2-4-03-explicit-root-version-trigger.png)

**Step legend**

3. **Review the explicit root and pinned skill** — Replace remembered locations and versions with the written root, exact skill file and verification rule.

### 4. Re-test literally and state what passed

The saved second test checks the entry and its explicitly named dependencies read-only, verifies the skill hash and actual May/April inputs, and finds the proposed output name unused. It maps Q1–Q10 to written answers and reports zero forced questions for the concrete May 2026 example. No fresh report was run. Claude authored the entry and role-played the test in the same conversation, a disclosed source of bias. The fixed CSV path versus parameterized trigger is an out-of-scope limitation; the tested entry's stale pre-test header is retained so its hash stays traceable, while the index records the actual pass.

![Actual second colleague-test report showing no remaining in-scope questions, the metrics-path and stale-header caveats, and the documentation-only PASS result, with circle 4 and target arrow.](../assets/lesson-2-4-04-second-test-pass-and-limits.png)

**Step legend**

4. **Review the zero-question result and its scope** — Confirm the concrete example needs no clarification, then read the caveats before treating the test as broader evidence.

### 5. Document a workflow you do not own

Alex documents Dana's monthly business report from the actual playbook, source inputs and Lesson 1.4 references. It is a Dana-owned one-page DOCX workflow, distinct from Alex's Markdown course skill despite sharing sources. The entry traces the first-business-day trigger, inputs, output and owner to the playbook, keeps the mandatory standards, and marks missing decisions unresolved. Dana is fictional, no one was contacted, and this harder entry is not yet colleague-verified or approved.

![Actual Dana-owned business-report brief in Claude showing fictional ownership and clarification-pending status, with circle 5 and an arrow to its unverified status.](../assets/lesson-2-4-05-dana-owned-workflow.png)

**Step legend**

5. **Review Dana's unresolved verification status** — Keep the harder workflow marked clarification-pending instead of claiming the owner has approved unknown rules.

### 6. Separate unanswered rules from proposed conventions

The saved harder-rep list has 11 source-traced questions, including timing, canonical sources, delivery, page checks, backup/approval, metric ordering and unknown causes. Review corrected three overclaims: Dana remains named owner when absent; the three-board-metric/four-example-metric difference is an apparent mismatch to clarify; and no cause may be invented. The screenshot shows the unspecified surprising-number threshold and missing-cause response, followed by clearly unapproved proposals. The original question draft is retained privately; no business answer was fabricated.

![Corrected actual question table in Claude shows no defined surprising-number threshold, unspecified handling for unknown causes, and proposed conventions explicitly not approved by Dana; circle 6 points to the unknown-cause question.](../assets/lesson-2-4-06-source-gaps-and-proposals.png)

**Step legend**

6. **Review the unknown-cause decision gap** — Record the source's missing rule and ask its owner; never invent a cause or treat a proposal as an approved policy.

### 7. Index the library with ownership and verification state

The actual workflow-library folder contains exactly index.md and two area-cadence-name entries. The index records names, triggers, owners and last-verified status. Alex's entry is dated with the limited documentation-only round-two scope; Dana's entry stays not-yet-verified and clarification-pending. A date alone would hide that distinction, so the scope is part of the record.

![Actual workflow library index in Claude with two named entries, distinct fictional owners and truthful verification states; circle 7 and an arrow point to the index table.](../assets/lesson-2-4-07-library-index.png)

**Step legend**

7. **Review both entries and their verification states** — Check the trigger, accountable owner and what was actually verified before handing a workflow to a colleague.

### 8. Complete the quiz and record this lesson only

All three actual quiz answers were evaluated separately and earned 3/3: the four fields and ownership, zero forced questions as the colleague-test standard, and the undocumented owner knowledge exposed by the harder rep. The screenshot is Claude's authentic completion response. Independent saved-file checks confirm that only the Lesson 2.4 progress row changed; all 109 earlier non-progress learner files, the Part 1 milestone, capstone and blank 2.5 row remain intact. No next-lesson prompt was submitted.

![Real Claude completion response states the third answer is correct, quiz 3/3 and Lesson 2.4 complete; circle 8 and arrow highlight that earned result.](../assets/lesson-2-4-08-quiz-complete.png)

**Step legend**

8. **Review the earned 3/3 completion** — Confirm the quiz result, then verify that progress was saved only for this lesson before stopping.

### Completion and demonstration scope

The actual three quiz answers were evaluated individually: 3/3. Only Lesson 2.4 progress changed; earlier lessons and outputs remain intact, and 2.5 is blank. The library has an index and two entries. The own entry passed its second documentation-only colleague test with zero forced questions for the concrete May 2026 example; this does not establish an executed report, native skill installation or independent human usability test. Dana's entry remains explicitly unverified where source documents leave decisions open. No external communication, connector grant or live account change was used. Stop before Lesson 2.5.

<!-- lesson-2-4-visual-walkthrough:end -->

## Check yourself
1. What are the four fields, and which one prevents the "everyone's workflow is no one's workflow" failure?
2. What's the pass condition of the colleague test — and why is "they could figure it out" a fail?
3. In step 5, what did the unanswerable questions represent?

## Going further
→ Overview and naming conventions that scale: claudecoworktraining.com/course/2-4-shared-workflows/
