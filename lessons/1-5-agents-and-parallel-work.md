# [1.5] — Agents and Parallel Work
**Time:** ~20 minutes · **You'll finish with:** a three-track research project run in parallel and synthesized into one recommendation memo

<!-- journey-map-lesson-1-5:start -->
![Journey map: you are at Lesson 1.5, Agents and Parallel Work, in Part 1 of 2. Lessons 1.1, 1.2, 1.3, 1.4 are done; 2.1 to 2.5 are ahead.](../assets/lesson-1-5-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 1.5 Agents and Parallel Work. In this lesson: Split into three tracks → Research in parallel → Review each track → Synthesize the memo. You bring: Briefs (1.2) and source labels (1.3). You leave with: Three track files and a recommendation memo. Next: 2.1 Connectors (Part 2 begins).
<!-- journey-map-lesson-1-5:end -->

## For the instructor (Claude):
- The teaching pivot: lessons 1.1–1.4 were one task at a time; real work is several at once. Teach decomposition (independent tracks) → parallel execution → synthesis.
- Run the three research tracks from `brief.md` as parallel workstreams where the environment supports it; if running them concurrently isn't possible in the learner's setup, run them as three cleanly separated sequential tracks and say so honestly — the *decomposition and synthesis* skill is the lesson, parallelism is the accelerator.
- Guard the evidence rules: the Ferrostar outcome is client-stated, the market-size figure is a fictional estimate — the memo must carry those labels through. If your synthesis drops a label, that's the review-step teaching moment.
- "Done" looks like: three track files in the course root (`track-1-ferrostar.md`, `track-2-competitors.md`, `track-3-market.md`) plus `recommendation-memo.md` that cites all three and keeps every uncertainty label.
- Quiz, update progress. This completes Part 1 — mark the milestone in `my-progress.md` and preview Part 2 in one sentence (from features to team systems).

## Concept
The tasks so far had one thread: read inputs, produce output. But the work that actually eats weeks — "should we launch this?", "what happened in Q2?", "which vendor?" — is really three or four *independent* questions wearing a trenchcoat. The skill is seeing the seams.

**Decompose** by asking: which parts of this need each other's answers, and which don't? In today's brief, summarizing the Ferrostar build, assessing competitors, and reading market signals share nothing — none needs another's output. Independent tracks can run in parallel; dependent ones can't. (Writing the final memo depends on all three, so it comes last, alone.)

**Parallelize** the independent tracks. Each track gets its own mini-brief — goal, inputs, output file — exactly the 4-line format from lesson 1.2, just three of them at once. Each track writes its findings to its *own file*, which matters for the next step.

**Synthesize** as a separate, final task whose inputs are the three track files. Keeping synthesis separate does two things: it forces each track's output to stand on its own (reviewable one at a time), and it makes the final memo's reasoning traceable — every claim points back to a track file, every track file points back to sources.

One discipline carries the whole thing: **uncertainty labels survive every hop**. The source file says the Ferrostar result is "client-stated, not independently measured" — so the track file says it, so the memo says it. The moment a hedged number becomes a bare fact, your research is fiction.


<!-- lesson-1-5-research-concept-map:start -->
## How the lesson works

1. **Three research tasks:** Past project, competitors and market, each in its own file.
2. **Check all three:** Is every claim really in the source?
3. **Write the recommendation:** Only from the files you’ve checked.
4. **Follow claims back:** From the memo to the research file to the source.

<!-- lesson-1-5-research-concept-map:end -->

## Exercise (uses /scenarios/research-brief/)
1. **Read the brief:** open `brief.md` — Dana wants a productization recommendation by Friday.
2. **Decompose:** tell me which of the three research tasks depend on each other. (They don't — say why.)
3. **Launch the tracks:** *"Run the three research tasks from brief.md in parallel. Each writes its own file: track-1-ferrostar.md, track-2-competitors.md, track-3-market.md. Findings only, with source labels — no recommendations yet."*
4. **Review the tracks** one at a time — this is why they're separate files. Check track 1 kept the "client-stated" label and track 3 kept the "fictional estimate" label.
5. **Synthesize:** *"From the three track files only, write recommendation-memo.md per the brief: one recommendation, three reasons, biggest risk, one page. Every claim cites its track file."*
6. **Review the memo:** trace one claim from memo → track file → source. Did the labels survive both hops?

<!-- lesson-1-5-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

Metamorfeus built a system that sorts machine alarms for a manufacturer called Ferrostar. Could it sell the same thing to others? All companies and figures here are made up.

### 1. Split the question

Read scenarios/research-brief/brief.md. Then ask of each part: does it need another part’s answer? If not, it can run on its own.

![Claude explanation of decomposition, parallel research and separate synthesis, with the uncertainty-label rule highlighted.](../assets/lesson-1-5-01-decompose.png)

### 2. Start all three

**Say this to Claude:**

```text
Run the three research tasks from brief.md in parallel. Each writes its own file: track-1-ferrostar.md, track-2-competitors.md, track-3-market.md. Findings only, with source labels — no recommendations yet.
```

In our run, Claude used three agents at the same time. If your version can’t do that, it works through the tasks one after another. Either way, you get three separate files.

![Claude activity summary reading Ran 3 agents, used 2 tools, ran a command, above a table of three completed independent research files.](../assets/lesson-1-5-02-three-agents.png)

### 3. Check the past project

Open track-1-ferrostar.md. The client says its team now looks at about 120 alarms a week instead of 1,400. That’s impressive, but nobody measured it independently, and the file says so. It also says that nobody explained how the “about 70% reusable” figure was worked out.

![Ferrostar research file in Claude's viewer, with the client-stated outcome and missing independent measurement method in red and the approximate reusable percentage caveat in yellow.](../assets/lesson-1-5-03-ferrostar-label.png)

### 4. Check the competitors

Open track-2-competitors.md. The notes on SentinelOps don’t say where the information came from. The claim that PlantPulse doesn’t sort alarms rests on two user reviews. Both limits belong in the recommendation too.

![Competitor findings in Claude's viewer: no provenance for Competitor A and fictional PlantPulse heading in yellow, with the two-user-review basis for PlantPulse's no-triage claim in red.](../assets/lesson-1-5-04-competitor-review.png)

### 5. Check the market

Compare track-3-market.md with its source, industry-snippets.md. We found two statements that went further than the source, and asked Claude to take them out.

**Say this to Claude:**

```text
Review track-3-market.md against industry-snippets.md. Remove unsupported interpretations from findings, preserve the source citations and fictional estimate label, then show the actual saved revised file. Do not synthesize yet.
```

The file says there are about 14,000 US plants of this size, and that the number is an estimate invented for this course. It also counts plants, not buyers.

![Revised market findings in the viewer: the fictional US plant estimate is highlighted red and the weak anecdotal buying-pattern basis yellow.](../assets/lesson-1-5-05-market-caveats.png)

### 6. Write the recommendation

**Say this to Claude:**

```text
From the three reviewed track files only, write recommendation-memo.md: one recommendation, three reasons, biggest risk, one page. Every factual claim cites its track file. Keep all uncertainty labels and distinguish evidence from inference.
```

Each fact names its file, and Claude’s own reasoning is marked as inference. The memo doesn’t simply say “launch it”. It says: measure the results first, and try it with a second paying client.

![Recommendation memo showing its three-track input list, an inference-labelled recommendation, and evidence with track-file citations.](../assets/lesson-1-5-06-synthesis-memo.png)

### 7. Follow two claims back

Start in the memo, open the research file it names, then the source behind that.

| Claim | The warning | Research file | Source |
| --- | --- | --- | --- |
| 120 alarms, not 1,400 | “Client-stated, not independently measured” | track-1-ferrostar.md | ferrostar-engagement-summary.md |
| About 14,000 plants | “Fictional estimate for course purposes” | track-3-market.md | industry-snippets.md |

Both warnings made it all the way into the memo.

![Memo's risk paragraph retains client-stated, not independently measured in red, while its market evidence retains fictional estimate for course purposes in yellow, with track citations visible.](../assets/lesson-1-5-07-labels-survive.png)

### 8. Finish Part 1

Claude asks which tasks can run at the same time, why each has its own file, and what goes wrong when a warning disappears. Then ask it to save your progress. Part 1 is done.

![Claude completion summary confirms Lesson 1.5 quiz 3/3 and Part 1 complete in red, with the saved milestone and unchanged earlier and Part 2 rows highlighted yellow.](../assets/lesson-1-5-08-quiz-complete.png)

<!-- lesson-1-5-visual-walkthrough:end -->

## Check yourself
1. What test tells you whether two tasks can run in parallel?
2. Why write each track to its own file instead of one combined file?
3. A track file says "client-stated, not independently measured" but the memo says "reduced alarm review by 91%." What went wrong, and why does it matter?

## Going further
→ Overview and more decomposition patterns: claudecoworktraining.com/course/1-5-agents-and-parallel-work/
