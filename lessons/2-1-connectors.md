# [2.1] — Connectors
**Time:** ~20 minutes · **You'll finish with:** one connected tool (or the fallback drill), a cross-boundary task completed, and a written connection policy for yourself

<!-- journey-map-lesson-2-1:start -->
![Journey map: you are at Lesson 2.1, Connectors, in Part 2 of 2. Lessons 1.1, 1.2, 1.3, 1.4, 1.5 are done; 2.2 to 2.5 are ahead.](../assets/lesson-2-1-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 2.1 Connectors. In this lesson: Permissions first → Pick one source → Cross the boundary → Write your policy. You bring: Part 1 skills: briefs, review, source checks. You leave with: Meeting prep notes and a connection policy. Next: 2.2 Plugins and Skills.
<!-- journey-map-lesson-2-1:end -->

## For the instructor (Claude):
- Teach the permission model FIRST, before anything gets connected — deliberate beats maximal.
- Then guide connecting one real tool (calendar or file storage is the easiest win). You cannot connect it for them; walk them through their client's connector settings and verify by reading something trivial from the connected tool.
- If the learner can't or won't connect a real tool, run the full exercise on /scenarios/connector-fallback/ instead and say plainly that it's simulated — the decision skills transfer, the setup steps they'll do later.
- Cross-boundary rule for this course: connected data may come IN, but every output still lands in this course folder. Never write into their connected tools during the course.
- "Done" looks like: `meeting-prep.md` exists (from real or fallback calendar) and `my-connection-policy.md` exists with their three answers.
- Quiz, update progress, offer 2.2.

## Concept
Everything so far ran on files you handed over. Connectors remove the handing-over: Claude can read your calendar, search your messages, pull documents from cloud storage — the systems your job actually runs on.

The skill of this lesson isn't clicking "connect." It's the **permission model**, three facts that should shape every connection decision. First, *connectors are scoped*: connecting your calendar grants calendar access, nothing else — each tool is its own decision, like the folder-scoping rule from 1.1 extended outward. Second, *access is not authorship*: reading your inbox and sending mail as you are wildly different grants; know which one you're giving. Third, *connected doesn't mean consulted*: Claude uses connected tools when a task calls for them, but your brief still controls what's in scope — which is why briefs now need a line they never needed before: *which sources to use*.

The selection rule: connect the one tool that would save you the most time **this week**, and add others only when a real task demands them. People who connect everything on day one create a review surface they can't manage; people who connect one tool per real need always know what Claude can see and why.

And a course rule that's also a good starter policy: data flows in, outputs land locally. Writing back into live systems — sending the email, updating the CRM — is a bigger grant with a bigger review burden. Earn it one direction at a time.


<!-- lesson-2-1-permissions-concept-map:start -->
## How the lesson works

1. **Choose the task:** What do you need to know, and where is it?
2. **Read the permissions:** What can Claude see? Can it change anything?
3. **Connect, or practice first:** Use your own tool, or the practice calendar in the course.
4. **Check the result:** Compare it with the source before you act on it.

<!-- lesson-2-1-permissions-concept-map:end -->

## Exercise
1. **Pick one:** which single tool would save you the most time this week? Say it and why.
2. **Connect it** (I'll walk you through your client's connector settings), then verify: ask me to read one trivial thing from it. *No connection today? Say "use the fallback" and we run steps 3–4 on /scenarios/connector-fallback/.*
3. **Cross the boundary:** *"Read tomorrow's calendar and write meeting-prep.md in the course root: for each meeting, what it's about, what I should have ready, and one question I should ask."* (Fallback: same brief against tomorrows-calendar.md — note how the Cascadia check-in prep should pull in what you learned about extracts in earlier lessons.)
4. **Review** the prep doc against the actual calendar. Did anything get misread?
5. **Write your policy:** create `my-connection-policy.md` answering: which tools will I connect and in what order? what will I never connect? what outputs am I comfortable having written back, eventually?

<!-- lesson-2-1-visual-walkthrough:start -->
## Visual walkthrough: follow the steps

We use the practice calendar, so you can follow along without connecting anything. If you connect your own calendar, use that one from step 4 on.

### 1. Learn what access means

Claude explains the rules before you connect anything. For every tool, ask the same question: can Claude only read it, or can it change it too? Changes need much more checking.

![Claude teaching about per-connection scopes, read versus write access, source selection and local outputs, highlighted before the simulated exercise.](../assets/lesson-2-1-01-permission-model.png)

### 2. Look at the connectors

In Claude Desktop, open Customize, then Connectors, then Discover. You’ll see tools such as Google Calendar. Looking doesn’t connect anything, and we didn’t click Add. If you do, read the permissions before you agree.

![Connector directory shows the Google Calendar listing in red and its unused Add control in yellow; no account grant or permission scope is demonstrated.](../assets/lesson-2-1-02-connector-directory.png)

### 3. Open the practice calendar

Open scenarios/connector-fallback/tomorrows-calendar.md. It has five meetings, from a team standup at 09:00 to a one-to-one at 16:00. Read it now, so you can check Claude’s work later.

![Source-code view of the simulated calendar, with the simulation heading in red and all five original meeting entries in yellow.](../assets/lesson-2-1-03-simulated-calendar.png)

### 4. Ask for meeting notes

**Say this to Claude:**

```text
Use the fallback calendar to write meeting-prep.md locally. For all five entries, preserve times, people and agendas; add suggested preparation and one question. Cite any explicitly allowed local context. Label simulation, preserve uncertainty, and do not contact anyone or write back.
```

Claude writes meeting-prep.md. Facts show where they came from, and ideas are listed as suggestions. The calendar only says “tomorrow”, so Claude doesn’t invent a date.

![Local meeting-prep document states SIMULATED calendar exercise, identifies the fallback source and distinguishes facts from suggestions.](../assets/lesson-2-1-04-local-simulated-prep.png)

### 5. Check one meeting closely

Take the 10:00 meeting with Cascadia. Does patient data really stay on Cascadia’s own systems? Yes. Both sets of notes from the first meeting say so.

Did Tomás check the sample by May 20? Nobody knows. The notes only show that it was planned. Claude writes it that way too, instead of reporting it as done.

![Cascadia prep retains participants and July 15 agenda in yellow; PHI restrictions, historical extract-review action and unknown readiness are highlighted red.](../assets/lesson-2-1-05-cascadia-source-review.png)

### 6. Check the rest

Read all five entries with two questions in mind.

- Does the page state anything the sources don’t say? One client’s bill is mentioned, for example, but nothing shows that it’s unpaid.
- Is this meeting really yours? The one at 16:00 is between Dana and Priya, so those notes are only background.

![Meeting-prep entry highlights that Dana–Priya's meeting is not necessarily Alex's in red, and payment uncertainty in yellow.](../assets/lesson-2-1-06-review-attendance-and-evidence.png)

### 7. Write your own rules

Create my-connection-policy.md and answer three questions:

- Which tools will I connect, and in what order?
- What will I never connect?
- What might Claude change for me one day, and who approves it?

Our example starts with a work calendar that Claude can only read. Personal messages, banking and health data stay out. Nothing in a live tool changes without approval first.

These are rules on paper. They don’t change any settings. You do that in the tool itself.

![Learner policy shows read-only tool order and exclusions in yellow, with local outputs and future per-action approval in red.](../assets/lesson-2-1-07-local-connection-policy.png)

### 8. Answer three questions

Claude asks how reading differs from changing, why you connect one tool at a time, and why the results stay in your folder. Then ask it to save your progress in my-progress.md.

![Claude completion summary confirms quiz 3/3 and Lesson 2.1 complete in red, with simulated fallback and the two saved local outputs highlighted yellow.](../assets/lesson-2-1-08-quiz-simulated-complete.png)

<!-- lesson-2-1-visual-walkthrough:end -->

## Check yourself
1. What's the difference between read access and write access to a connected tool, and why does it change your review burden?
2. Why "one tool per real need" instead of connecting everything up front?
3. Why does the course keep all outputs local even once real tools are connected?

## Going further
→ Overview, supported connectors, and security considerations: claudecoworktraining.com/course/2-1-connectors/
