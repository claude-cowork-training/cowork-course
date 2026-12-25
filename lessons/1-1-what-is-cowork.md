# [1.1] — What Is Claude Cowork
**Time:** ~15 minutes · **You'll finish with:** a file Claude created for you, and a working mental model of agent vs. chat

<!-- journey-map-lesson-1-1:start -->
![Journey map: you are at Lesson 1.1, What Is Claude Cowork, in Part 1 of 2. No lessons are behind you yet; 1.2 to 2.5 are ahead.](../assets/lesson-1-1-journey-map.webp)

Where this lesson sits in the course, what you will do in it and what carries into the next lesson. An orientation map, not a screenshot.

**Text version:** Course path: you are at 1.1 What Is Claude Cowork. In this lesson: Open the course folder → Ask about the folder → Delegate a file task → Review against sources. You bring: The Claude desktop app and the course folder. You leave with: A folder tour file that Claude created. Next: 1.2 Your First Task.
<!-- journey-map-lesson-1-1:end -->

## For the instructor (Claude):
- First, ask the learner's role and the one recurring task that eats their week (store both in `my-progress.md`).
- Teach the Concept below in your own words, in two short conversational segments, checking understanding after each.
- Run the exercise exactly as written: the chat-style question first, then the agent-style task, and explicitly name the difference the learner just saw.
- "Done" looks like: `folder-tour.md` exists in the course root, and the learner can state the difference between asking and delegating in their own words.
- Then run the 3 check questions one at a time.

## Concept
There are two ways to work with AI, and confusing them is why most people underuse it.

**Chat** is question-and-answer. You ask, it answers, and then *you* do the work of putting that answer somewhere useful — copying it into a doc, reformatting it, saving it. The AI never touches your actual files.

**Working with Claude in a folder** is delegation. You point Claude at a folder — this one, right now — and it can open the files inside, read them, create new ones, and save results where they belong. The copy-paste step disappears, and with it the ceiling on what you can hand off. "Summarize this" becomes "read all twelve of these, write the summary as a new file, and flag anything contradictory."

Two things keep this safe. **Scope:** Claude only sees what you point it at. Giving it this course folder is like handing a colleague one drawer of your filing cabinet — not the keys to the office. Everything in this course happens inside this folder, nothing outside it. **Review:** an agent works fast, and you stay in charge by checking what it produces. Every lesson in this course ends with you reviewing an output, because that habit is the difference between delegating and abdicating.

One more idea to carry forward: the files in `/scenarios/` belong to **Metamorfeus**, a fictional AI consultancy you'll be "working at" for the next ten lessons. Its clients, people, and numbers are all synthetic — but the mess is realistic, because it's modeled on how real shared drives actually look.

<!-- lesson-1-1-visual-walkthrough:start -->
## Visual walkthrough: open the course folder

You need [Claude Desktop](https://claude.ai/download). Claude Cowork is now part of Claude, so you’ll see “Claude” in the app.

These pictures are from Windows, taken in November 2026, so your version may look slightly different. Our copy of the folder is called cowork-course-demo.

### 1–2. Start a conversation and open the folder menu

Start a new conversation in the Claude desktop app. Then click the folder button below the message box. The first time, it says “Project or folder”. Later it shows the name of the folder you chose. If your app shows a Cowork button there, click that first.

![The older Claude Desktop layout, with 1 highlighting the Cowork button and 2 highlighting the selected course folder control.](../assets/lesson-1-1-step-01-02-cowork-mode.png)

This picture shows the older layout, with a Cowork button (1). In the new Claude, go straight to the folder button (2).

### 3. Add the course folder

Click Add folder. Windows opens a window where you can choose one.

![The bottom of the Project or folder menu, with step 3 highlighting Add folder.](../assets/lesson-1-1-step-03-add-folder.png)

### 4. Select the folder you unzipped

Find the course folder you downloaded and unzipped. You’re in the right place when you see instructor, lessons, scenarios and templates inside it. Click Select Folder.

![Windows folder picker showing the course subfolders instructor, lessons, scenarios and templates, with step 4 highlighting Select Folder.](../assets/lesson-1-1-step-04-select-course-folder.png)

### 5. Allow Claude to work in it

Claude asks whether it may change files in this folder. Check that the name is your course folder, then click Allow. We chose the button that allows it for this session only.

![Claude asks to change files in cowork-course-demo, with step 5 highlighting the Allow button.](../assets/lesson-1-1-step-05-folder-permission.png)

### 6. Start the lesson

Your folder’s name now appears below the message box. Type “start lesson 1.1” and click the orange arrow. Claude reads the lesson and becomes your instructor.

![Claude Desktop with cowork-course-demo attached, start lesson 1.1 typed in the message box, and step 6 highlighting the command and orange send arrow.](../assets/lesson-1-1-step-06-start-lesson.png)

### 7. Allow access in Windows (if shown)

Windows may ask a second time. Check that the path is your course folder before you click Allow. The notice says that Claude can read and change files and run commands in this folder, and that files used in the session are processed on Anthropic’s servers. We left “Don’t ask again” unchecked.

![Windows Folder access request for the demo course folder, with step 7 highlighting Allow and the Don’t ask again checkbox left unchecked.](../assets/lesson-1-1-step-07-folder-access-request.png)

### 8. Add the folder to this conversation (if shown)

Claude may also show a card that asks to add the folder to this session. Check the path, then click Add folder. This card and the Windows question can come in either order.

![Claude asking to add the demo course folder to the current session, with step 8 highlighting Add folder.](../assets/lesson-1-1-step-08-confirm-session-folder.png)

Claude now asks about your role and the task that takes up most of your week. Answer, and then go on with step 9. Stay in the same conversation.

<!-- lesson-1-1-visual-walkthrough:end -->

## Exercise (uses /scenarios/messy-folder/)
1. **Chat behavior:** ask me: *"What's in scenarios/messy-folder?"* — I'll read it and tell you. Notice that nothing changed; you just got an answer.
2. **Agent behavior:** now tell me: *"Create a file called folder-tour.md in the course root that lists every file in scenarios/messy-folder with a one-line description of each."* — I'll do it.
3. **Review:** open `folder-tour.md` yourself. Spot-check two descriptions against the real files. (Instructor: if a description is off, treat it as a teaching moment about review, not a failure.)

## Visual walkthrough: ask, hand over, check

You’ll now do two things with the same folder. Watch what’s different about the result.

### 9. Ask a question

**Say this to Claude:**

```text
What's in scenarios/messy-folder?
```

Claude reads the folder and tells you. Nothing changed, and no new file appeared. You got information.

Now check the answer. In our run, Claude first said there were 17 files. There are 16. We asked it to count again, and it corrected itself.

![Claude corrects the count to 16 files and says nothing in the folder changed; step 9 highlights both facts.](../assets/lesson-1-1-chat-answer.png)

### 10. Hand over a task

**Say this to Claude:**

```text
Create a file called folder-tour.md in the course root that lists every file in scenarios/messy-folder with a one-line description of each.
```

The course root is the main course folder. This time you get more than an answer: there is a new file on your computer. That’s the difference between asking and handing over.

![Claude confirms saving folder-tour.md with 16 entries after the exact file-creation request, highlighted as step 10.](../assets/lesson-1-1-chat-vs-agent.png)

### 11. Find the new file

Open your course folder in File Explorer and double-click folder-tour.md. It’s a Markdown file, which means plain text with simple formatting. It opens in whatever program your computer uses for that.

![Explorer course-folder address and file list, with step 11 outlining the newly saved folder-tour.md; personal navigation is cropped.](../assets/lesson-1-1-new-file-proof.png)

### 12. Check it against the real files

Pick two descriptions, open the files they describe, and compare. We checked client-contacts.csv, which really has a broken row, and expenses-april.csv, which really has dates written in three ways.

Tell Claude what you found, including any mistakes. We used Visual Studio Code and clicked Open as Preview to see the table. Any other program is fine.

![The folder-tour.md open in Markdown Preview, showing 16 files and step 12 outlining the two descriptions checked against source CSVs.](../assets/lesson-1-1-review-output.png)

### 13. Answer three questions

Claude asks you three short questions, one at a time. Then ask it to save your progress in my-progress.md. Next time, say “continue” to pick up where you stopped.

![Claude confirms Lesson 1.1 complete with 3 out of 3 quiz answers and progress saved, highlighted as step 13.](../assets/lesson-1-1-quiz-complete.png)

## Check yourself
1. In your own words: what's the difference between what happened in step 1 and step 2?
2. If you point Claude at your Downloads folder, can it also read your Documents folder? Why or why not?
3. Why does every lesson end with you reviewing the output instead of just trusting it?

## Going further
→ The overview version of this lesson, plus setup help: claudecoworktraining.com/course/1-1-what-is-cowork/
