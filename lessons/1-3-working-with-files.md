# [1.3] — Working With Files
**Time:** ~25 minutes · **You'll finish with:** the messy folder audited, organized into a clean copy, and two data problems caught

<!-- journey-map-lesson-1-3:start -->
![Journey map: you are at Lesson 1.3, Working With Files, in Part 1 of 2. Lessons 1.1, 1.2 are done; 1.4 to 2.5 are ahead.](../assets/lesson-1-3-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 1.3 Working With Files. In this lesson: Audit, read-only → Compare duplicates → Copy and organize → Extract and cite. You bring: The brief format and the messy practice folder. You leave with: Audit notes, organized copies, cited receivables. Next: 1.4 Documents and Decks.
<!-- journey-map-lesson-1-3:end -->

## For the instructor (Claude):
- This is the lesson the messy-folder was built for. Every flaw in it is deliberate: three inconsistently named invoices, two near-duplicate meeting notes (one contains a phase-2 detail the other lacks), a broken CSV row (semicolons in Jordan Pike's row), inconsistent expense dates, a superseded proposal, an internal-only pricing file, and two junk files.
- Sequence: audit first (read-only), then organize into a *copy* (never move originals in this lesson — teach the non-destructive habit), then the extraction task.
- Make sure the near-duplicate discovery lands: the two May 12 notes differ in one important way. Ask the learner to find what before telling them.
- "Done" looks like: `audit.md` exists, an `organized/` folder exists with a sensible structure and the originals untouched, and the learner caught the CSV problem.
- Quiz, update progress, offer 1.4.

## Concept
Real work lives in folders that look exactly like `scenarios/messy-folder`: three naming conventions for the same client's invoices, a "FINAL" file that isn't, near-duplicate notes, a CSV someone broke, and a pricing sheet that should never leave the building sitting next to the team-photo logistics.

Claude's file skills come in three escalating levels, and this lesson runs all three.

**Audit** — read everything, change nothing. "Tell me what's here, what's duplicated, what's outdated, what looks broken." This is safe on any folder and is always the right first move on unfamiliar territory.

**Organize** — impose structure. The professional habit is *non-destructive first*: build the clean structure as a copy, review it, and only then (outside this course, on your real files) replace the original. Folders are cheap; deleted originals are not.

**Extract** — pull structured facts out of unstructured mess. "Every dollar amount owed to us, by client, with source file cited." This is where file access beats chat decisively: no copy-pasting sixteen files into a conversation.

One habit ties it together: **make Claude cite the file** for every claim it extracts. "Total invoiced: $21,960; payment status unknown (invoice_brightline_march.txt, INV-2026-04-Brightline.txt)" is checkable; a bare number is not.


<!-- lesson-1-3-files-concept-map:start -->
## How the lesson works

1. **Look at everything:** Find duplicates, old versions and broken data. Change nothing.
2. **Compare similar files:** Read what’s in them before you choose.
3. **Make a clean copy:** New names and folders. The originals stay where they are.
4. **Pull out the facts:** Each one with the file it came from.

<!-- lesson-1-3-files-concept-map:end -->

## Exercise (uses /scenarios/messy-folder/)
1. **Audit:** *"Read everything in scenarios/messy-folder and write audit.md in the course root: what each file is, plus a 'problems found' section — duplicates, outdated versions, broken data, files that don't belong."* Review the problems list. Did it catch the CSV row? The two meeting notes?
2. **The duplicate question:** the two May 12 meeting-notes files aren't identical. Ask me to diff them and tell me which one Dana should keep — then decide if you agree. (Instructor: the informal one contains the phase-2 billing-codes signal; the right answer is *merge*, not pick.)
3. **Organize, non-destructively:** *"Create organized/ in the course root with subfolders by client plus internal/, and copy every file into the right place with consistent names like 2026-03-invoice-brightline.txt. Don't touch the originals. Add a note listing files you weren't sure about."*
4. **Extract:** *"From the originals, extract every outstanding amount owed to Metamorfeus into receivables.md — invoice, client, amount, source file — and flag uncertain items."*
5. **Review:** spot-check `organized/` against the originals, and verify one receivable back to its source file.

<!-- lesson-1-3-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

You’ll work in scenarios/messy-folder, which belongs to our made-up company, Metamorfeus. Not sure how to open the course folder? [Lesson 1.1 shows you](https://claudecoworktraining.com/course/1-1-what-is-cowork/).

### 1. Look at the mess

In last time’s conversation, type **start lesson 1.3** and send it. Claude explains the three kinds of file work and gives you the first request.

Open the course folder in File Explorer, then scenarios, then messy-folder. There are 16 files. Three invoices are named in three different ways, two sets of notes come from the same meeting, and one file is called “FINAL”. Don’t fix anything yet.

![File Explorer shows the original filenames and 16-item count. The two May 12 meeting notes need comparison.](../assets/lesson-1-3-messy-before.png)

### 2. Ask what’s in it

Claude reads all 16 files and writes a report. It doesn’t change them.

**Say this to Claude:**

```text
Read everything in scenarios/messy-folder and write audit.md in the course root: what each file is, plus a 'problems found' section — duplicates, outdated versions, broken data, files that don't belong.
```

Claude may word its suggestion a little differently. Either one works.

Open audit.md and check a few of its findings. In the contact list, the row for Jordan Pike uses semicolons where the others use commas. In the April expenses, the dates are written in three ways.

![Claude’s reply lists the main problems it found: broken data, near-duplicates, misleading or old versions, conflicting dates and files to handle carefully. A red box marks the broken data.](../assets/lesson-1-3-audit-findings.png)

**2. Check a finding.** Pick one problem from the list and look at the file yourself. Here it’s the broken row in client-contacts.csv.

### 3. Compare before you choose

There are two sets of notes from the May 12 meeting. Claude asks you to compare them yourself first. Open both. What does each one have that the other doesn’t? Which one would you keep? Tell Claude what you found. If you’re not sure, say so.

**For example:**

```text
Only the informal notes mention a possible phase 2 for billing codes, and I'm not sure which one Dana should keep.
```

Claude answers with a table of what each one has. It’s a trap. Only the informal notes mention billing codes for a possible second phase. Only the tidy notes give the exact dates: July 15 for the go-live and May 20 for the sample review. Throw either one away and you lose something, so keep both.

![Claude’s table compares the informal and the structured meeting notes. Phase 2 is only in the informal notes. July 15 and May 20 are only in the structured notes. Claude recommends keeping both.](../assets/lesson-1-3-compare-notes.png)

**3. See what each one has.** Only the informal notes have the possible phase 2, in red. Only the structured, tidy notes have the exact dates, in yellow.

### 4. Ask for a clean copy

Say where the copy goes, how to name the files, and that the originals must not change. Ask for a list that shows which old file became which new one.

**Say this to Claude:**

```text
Create organized/ in the course root with subfolders by client plus internal/, and copy every file into the right place with consistent names like 2026-03-invoice-brightline.txt. Do not touch the originals. Add a note listing files you were not sure about, plus a source-to-copy mapping for all 16 originals. Preserve both meeting notes byte-for-byte as separate copies; do not create a merged derivative yet. Stop after organizing.
```

![The request for a clean copy, as it looks in the conversation after it was sent.](../assets/lesson-1-3-copy-request.png)

**4. Send the whole request.** It says where the copy goes, how to name the files, and that the originals must not change.

### 5. Check the copy

Open the new organized folder and read ORGANIZING-NOTES.md. It lists every file, its new name, and the ones Claude wasn’t sure about. In our run there were six. One was the May invoice. Claude changed “FINAL” in its name to “unconfirmed”, because nothing in the file confirms that it was sent. Compare a few copies with their originals. In our run, all 16 matched exactly. Then tell Claude what you found. It waits for your answer before going on.

One warning: a folder called “internal” doesn’t protect anything. Whoever can open the main folder can open that one too.

![Claude’s reply shows four folders, brightline, cascadia, ferrostar and internal, with 16 files in all. A red box marks the renamed May invoice.](../assets/lesson-1-3-organized-after.png)

**5. Look at what Claude changed.** The May invoice is now called “unconfirmed” instead of “FINAL”. In yellow are the four new folders.

### 6. Ask what has been billed

“What are we owed?” sounds simple. But the files show what was invoiced, not what was paid. So ask Claude to keep the two apart.

**Say this to Claude:**

```text
From the originals, extract every outstanding amount owed to Metamorfeus into receivables.md — invoice, client, amount, source file — and flag uncertain items. Distinguish documented invoiced amounts from confirmed unpaid balances. Keep the May $6,000 rough note separate, and separate proposals or contract values from issued invoices. Cite original source paths. Stop for review after saving.
```

Open receivables.md. It starts with a warning: these are invoiced amounts, and none of the files confirms that money is still owed. Claude also noticed that Ferrostar’s contract is signed, but the folder has no Ferrostar invoices. They may be kept somewhere else.

![The saved receivables.md states that documented invoiced amounts do not confirm an unpaid balance.](../assets/lesson-1-3-extract-review.png)

### 7. Follow a number to its source

Open the file named next to each amount and do the sum yourself.

| Invoice | Source file | Calculation |
| --- | --- | --- |
| March | invoice_brightline_march.txt | 62 × $185 = $11,470 |
| April | INV-2026-04-Brightline.txt | 54 × $185 + $500 = $10,490 |

Together that’s $21,960 invoiced. The $6,000 for May stays out, because nothing confirms that it was sent. Ferrostar’s contract and Cascadia’s proposals stay out too. Neither is an invoice.

![The invoice table cites both original paths and totals $21,960 invoiced; payment status remains unknown.](../assets/lesson-1-3-receivables-citations.png)

### 8. Answer three questions

Claude asks why you look before you organize, why you compare similar files by what’s in them, and why every number needs a source. Then it saves your score in my-progress.md. If it doesn’t say so, ask it to.

![Claude says Lesson 1.3 is complete with 3 out of 3, lists what was made and checked, and says the result is saved in my-progress.md.](../assets/lesson-1-3-quiz-complete.png)

**8. See your score.** All three answers are right. In yellow, Claude says where it saved the result.

<!-- lesson-1-3-visual-walkthrough:end -->

## Check yourself
1. Why audit before organizing, and organize into a copy before ever moving originals?
2. What was the danger in the two May 12 meeting notes — and why was "keep the newer one" the wrong rule?
3. Why insist on source-file citations in the extraction step?

## Going further
→ Overview and folder-cleanup patterns for real drives: claudecoworktraining.com/course/1-3-working-with-files/
