# [2.3] — Team Context Folder
**Time:** ~25 minutes · **You'll finish with:** the cold-vs-context experiment run and your own team's context folder started from the blank kit

<!-- journey-map-lesson-2-3:start -->
![Journey map: you are at Lesson 2.3, Team Context Folder, in Part 2 of 2. Lessons 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2 are done; 2.4 to 2.5 are ahead.](../assets/lesson-2-3-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 2.3 Team Context Folder. In this lesson: Cold run → Context run → Trace differences → Build your kit → Cut weak lines. You bring: Examples beat instructions (1.4); your skill (2.2). You leave with: Cold and context digests and a starter team folder. Next: 2.4 Shared Workflows.
<!-- journey-map-lesson-2-3:end -->

## For the instructor (Claude):
- The proof IS the lesson: the same brief run cold vs. run with /scenarios/team-sim/ attached. Run cold first. Don't soften the cold output — its genericness is the point.
- Walk the team-sim folder as the worked example (about → style → glossary → playbooks → examples), then have the learner start THEIR OWN folder from templates/team-context-folder/ — real team, real terms. This is the first lesson where they build for their actual job.
- Their context file will be too long or too vague on draft one. Apply the test: every line should change an output. Cut lines that wouldn't.
- "Done" looks like: `digest-cold.md` and `digest-with-context.md` exist and differ visibly, and `my-team-context/` exists with at least about + style + glossary drafted.
- Quiz, update progress, offer 2.4.

## Concept
Five people using Cowork alone produce five styles of output, five sets of habits, and five different answers to "what does a status report look like here." The fix costs one folder.

A **team context folder** is a shared location holding what your team knows that Claude doesn't: who you are and what you make (*about*), how you write (*style guide*), what your words mean (*glossary* — every team has a private language; "the board numbers" means something specific at Metamorfeus and nothing anywhere else), how recurring work runs (*playbooks*), and what good looks like (*examples* — lesson 1.4 proved one example beats paragraphs of instructions; this folder is where those examples live permanently).

Attach the folder to a task and the output arrives already sounding like your team — right terms, right format, right standards — instead of arriving generic and needing the same corrections everyone always makes. The experiment in this lesson makes the difference visible in one comparison.

Two design rules keep the folder useful. **Every line must earn its place** by changing an output: "we value excellence" changes nothing, delete it; "red status requires a named recovery action" changes every digest, keep it. And **the folder needs an owner** — shared folders without owners rot, and a context folder describing last year's clients is worse than none, because it's confidently wrong. Ownership, naming, and maintenance get their full treatment in 2.4; today you build.


<!-- lesson-2-3-context-concept-map:start -->
## How the experiment works

1. **Write a digest without the folder:** Claude sees only this week’s notes and the sales pipeline.
2. **Write it again with the folder:** The task and the notes stay the same.
3. **Compare the two:** For every difference, name the file that caused it.
4. **Build your own folder:** Keep only the lines that make a difference.

<!-- lesson-2-3-context-concept-map:end -->

## Exercise (uses /scenarios/team-sim/ and /templates/team-context-folder/)
1. **Cold run:** *"From scenarios/team-sim/weekly-inputs/, write a weekly client status digest. Save as digest-cold.md."* Read it. It's competent — and it belongs to no team in particular.
2. **Context run:** *"Same task, but first read everything in scenarios/team-sim/ and follow it. Save as digest-with-context.md."* Compare: statuses in green/yellow/red, five-line cap, the 'needs a decision' ending, Ozark handled per Friday's note. Name three specific differences the folder caused, and find which context file caused each.
3. **Build yours:** copy `templates/team-context-folder/` to `my-team-context/` in the course root and draft the three core files for your real team — about, style, glossary. I'll interview you for the glossary: what would a new hire not understand in your team's Slack on day one?
4. **Apply the earn-its-place test:** we go through your about file line by line — for each, name an output it would change. Cut the rest.

<!-- lesson-2-3-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

You’ll work with Metamorfeus, a made-up company, and its team folder in scenarios/team-sim/. The screenshots show our own run of this lesson, so your wording will differ a little.

### 1. Write the digest without the folder

Start with two files only: the week’s meeting notes and the sales pipeline. Tell Claude to use nothing else. That shows you what it does when it doesn’t know your team. We call this the cold run.

**Say this to Claude:**

```text
From scenarios/team-sim/weekly-inputs/, write a weekly client status digest. Read only meeting-notes-week.md and pipeline.csv. Save as digest-cold.md; do not use other context or earlier outputs.
```

![The first request in Claude, limited to the meeting notes and the pipeline file.](../assets/lesson-2-3-01-cold-source-scope.png)

Our request in the picture is longer, because that conversation already contained earlier lessons.

### 2. Read what came back

Open digest-cold.md. The facts match the notes, and Claude says openly that the notes give no dates. But the layout is Claude’s own choice. No client has a green, yellow or red status, and nothing tells the reader what they need to decide.

It’s useful, and it could belong to any team. Keep the file. You’ll compare it in step 4.

![The digest written without the folder: a table with free-text status for Ferrostar, Cascadia and Brightline, and a note that the sources give no dates.](../assets/lesson-2-3-02-real-cold-digest.png)

### 3. Run the same task with the folder

Now let Claude read the whole team folder first, then do the same job.

**Say this to Claude:**

```text
Same task, but first read everything in scenarios/team-sim/ and follow it. Save as digest-with-context.md.
```

This time the digest follows the team’s playbook. Each client gets a short block with a status and a next action, and the digest ends with a list called “Needs a decision”.

![The digest written with the folder: a green status, a next action and an owner note for each client, then a pipeline watch and a “Needs a decision” list.](../assets/lesson-2-3-03-real-context-digest.png)

Notice what Claude does when the folder has gaps. The playbook never says what makes a client green or red, so Claude calls the colors its own assessment. And where the notes name no owner, it says so instead of guessing.

### 4. Find out what the folder changed

Put the two digests side by side. Look for three differences yourself before you ask Claude, then find the file that caused each one. These are ours:

| What changed | Without the folder | With the folder | Caused by |
| --- | --- | --- | --- |
| Status | Free text, no rating | “Cascadia — GREEN.” | The digest playbook |
| Ending | What the sources don’t cover | “Needs a decision” | The digest playbook |
| Sales leads | All four, with a total | Only the one to watch | The digest playbook, which covers active clients |
| Data rule | Not mentioned | “De-identified extracts only.” | The about file and the glossary |

Don’t give the folder credit for everything. Both digests say that Priya will call Ozark on Monday and mark it cold if there’s no answer. That came from the meeting notes, not from the folder.

Check the comparison too. Claude’s first version got a detail about Ozark wrong. We found it by opening both digests.

![The saved comparison names the playbook and the example file as the cause of the new status format, and corrects an earlier mistake about Ozark.](../assets/lesson-2-3-04-reviewed-comparison.png)

### 5. Start your own folder

Copy templates/team-context-folder/ to a new folder called my-team-context/. Then draft three files for your real team: about, style guide and glossary. For the glossary, ask yourself: what would a new colleague not understand in your team chat on day one?

Leave out passwords, personal data and anything confidential.

Our example is a made-up team called DemoOps. Its first draft opens with a sentence you’ve probably read before: “We are a collaborative, forward-looking team that strives for excellence.” Save a copy of your own first draft, so you can see what the next step changes.

![First draft of the DemoOps about file. It opens with “We are a collaborative, forward-looking team that strives for excellence.”](../assets/lesson-2-3-05-genuine-about-draft.png)

### 6. Cut every line that changes nothing

Read your about file line by line. For each line, ask: which output would be different because of this? If you can’t name one, cut it.

In our example, the “strives for excellence” sentence went. It doesn’t tell Claude what to include, how to format it or what to check. The sentence about weekly digests stayed, because it says what the team makes and who reads it.

![The same about file after the edit. The “strives for excellence” sentence is gone; the team’s work, the reader and the rules are still there.](../assets/lesson-2-3-06-about-after-line-review.png)

### 7. Test your style guide and glossary

A good style rule is one you can check. This guide allows five lines per client, asks for a next action and an owner, and says that a red status needs a recovery action. You can look at a digest and see whether it followed them. “Write professionally” gives you nothing to check.

Treat the glossary the same way. Write down the words an outsider would get wrong. At DemoOps, “cold” means that the agreed condition was met. An old proposal alone isn’t enough.

![The DemoOps style guide, with rules for the client digest, the status colors, owners and dates.](../assets/lesson-2-3-07-demo-style-rules.png)

<!-- lesson-2-3-visual-walkthrough:end -->

## Check yourself
1. What five kinds of files make up a context folder, and which one did lesson 1.4 already prove the power of?
2. In the experiment, pick one difference between the two digests — which context file caused it?
3. Why is an unmaintained context folder worse than no context folder?

## Going further
→ Overview and the starter kit walkthrough: claudecoworktraining.com/course/2-3-team-context-folder/
