# QuizTrick User's Manual

QuizTrick turns your own study notes into practice quizzes. You add notes, QuizTrick writes questions from them, grades your answers, and keeps your scores. It also has a task list and a study timer so one study session stays in one place.

Open it at **https://quiztrick.vercel.app** in Chrome, Edge, Firefox or Safari on a laptop or desktop. There is nothing to install.

## Contents

1. [Getting started](#1-getting-started)
2. [Add study notes](#2-add-study-notes)
3. [Generate a quiz](#3-generate-a-quiz)
4. [Take a quiz](#4-take-a-quiz)
5. [Results and score history](#5-results-and-score-history)
6. [Study tasks](#6-study-tasks)
7. [Study timer](#7-study-timer)
8. [Dashboard, profile and theme](#8-dashboard-profile-and-theme)
9. [Send notes from Canvas (browser extension)](#9-send-notes-from-canvas-browser-extension)
10. [Limits at a glance](#10-limits-at-a-glance)
11. [Troubleshooting and FAQ](#11-troubleshooting-and-faq)

## 1. Getting started

### Create an account

1. On the home page, click **Create a free account**.
2. Enter your email and a password of 8 to 72 characters, then click **Create account**.
3. If you are asked to confirm your email, open the message from QuizTrick and click the link in it. You land on your dashboard.

### Log in and out

- Click **Log in**, enter your email and password. You stay signed in on that browser for up to 7 days.
- To sign out, use the log out button in the page header.

### Forgot your password

1. On the login page, click **Forgot password?**
2. Enter your email. QuizTrick sends a reset link.
3. Click the link, type a new password under **Choose a new password**, and save it.

To change your password while signed in, use the same reset link: sign out, then follow the steps above.

### Finding your way around

The menu at the top of every page has six entries:

| Menu | What is there |
|---|---|
| **Dashboard** | A snapshot of today: tasks, your last study session, your latest score |
| **Texts** | Your saved study notes, and the quizzes made from each |
| **Tasks** | Your study task list |
| **Timer** | The study timer |
| **History** | Every quiz you have taken, with scores |
| **Profile** | Your display name and email |

## 2. Add study notes

QuizTrick calls a set of notes a *study text*. Each quiz is written from one study text.

1. Go to **Texts** and click **Add study text**.
2. Give it a title (up to 120 characters).
3. Add the notes in one of two ways:
   - **Paste** them into the text box.
   - **Upload a file**: `.txt` (up to 100 KB), or Word `.docx`, PDF or PowerPoint `.pptx` (up to 4 MB). QuizTrick reads the text out of the file and shows it in the box. For PowerPoint files, speaker notes are included.
4. Read through the text and fix or trim anything you like. The character count under the box shows where you stand: a study text needs **200 to 20,000 characters**.
5. Click **Save study text**.

Things to know about uploads:

- Only the text is taken from a file. Pictures, diagrams and formatting are not imported, and the original file is not kept.
- Scanned PDFs and slides that are only images have no text to read. Type or paste the content instead.
- Older `.doc` and `.ppt` files are not accepted. Open them in Word or PowerPoint and save as `.docx` or `.pptx` first.
- If a document is longer than 20,000 characters, nothing is cut for you. Trim it down to the section you want to be quizzed on.
- You can upload up to 30 documents an hour. Pasting has no such limit.
- If QuizTrick warns that the text looks garbled or has too little content, read it over and fix it. Text that is clearly unusable is refused when you try to generate a quiz.

### View or delete a study text

Under **Texts**, click a text to open it. From there you can read it, generate quizzes from it, and see the quizzes already made. Deleting a text also deletes its quizzes and their scores; QuizTrick asks you to confirm first.

## 3. Generate a quiz

1. Open a study text from **Texts**.
2. In **Generate a quiz**, pick the **Number of questions**: 5, 10 or 15.
3. Optionally, under **Choose your question types**, set how many questions of each kind you want: **Multiple choice (A–D)**, **True or false**, **Short answer**. The three numbers must add up to the total. If you leave them alone you get about 70% multiple choice and 30% short answer.
4. Click **Generate quiz**. This usually takes a few seconds and never more than 30.

The new quiz appears in the list on that page. You can generate more quizzes from the same text at any time; earlier quizzes and scores are kept. You can generate up to 20 quizzes an hour.

To remove a quiz, use its delete button on the text's page. Its score history is deleted with it.

The questions are written by an AI model from your text only. They are usually good, but they can occasionally be wrong or oddly worded. If a question disagrees with your notes or your textbook, trust the notes and the textbook.

## 4. Take a quiz

Click a quiz to open it. Every quiz starts on the **Set up your quiz** screen.

- Leave **Multiple attempts and hints** off for a normal quiz: you answer everything, submit, and then see what you got right.
- Turn it on for practice mode: each answer is checked as you go, you can try again, and you can ask for a hint.

Click **Start quiz**.

### Answering

- Questions are shown one at a time. Use **Next** and the question numbers to move around. You can go back and change any answer before you submit.
- Multiple choice: click an option, or press **A**, **B**, **C** or **D** on the keyboard.
- Short answer: type your answer (up to 200 characters). Capital letters and a full stop at the end do not matter.
- **Flag for review** marks a question so you can find it again before submitting. Flags are only a reminder; they are not saved.
- The progress bar shows how many questions you have answered.

### Practice mode extras

- Multiple-choice and true/false answers are checked as soon as you pick one.
- For a short answer, type it and click **Check answer**.
- **Show hint** rules out one wrong option on a multiple-choice question, or gives the first letter and the number of words for a short answer.
- The score that is saved is based on your final answers, including ones you corrected after a hint. History does not record whether a quiz was taken in practice mode.

### Submitting

Click **Submit quiz** when you are done. Unanswered questions count as incorrect. QuizTrick grades the quiz and takes you to the results.

## 5. Results and score history

### Results

The **Quiz results** page shows your score as a percentage and, for each question, your answer, whether it was right, and the correct answer. From here you can click **Retake quiz** or **View score history**.

### History

**History** lists every quiz attempt, newest first, with the score and the date. Click an attempt to expand it and review the questions you got wrong. A **Best score** badge marks your highest score for each study text, across all the quizzes made from that text.

## 6. Study tasks

Use tasks to plan what you are going to study.

1. Go to **Tasks**. The **Add a task** form is at the top of the page.
2. Enter a **Subject** (for example "BIO-110 Chapter 4 review"), an optional description, and the **Estimated time** in minutes (1 to 600).
3. Save it. QuizTrick then offers to take you straight to **Add study text** for that task; click **Skip for now** to stay on the task list. The task is saved either way.

The list below the form shows today's tasks; switch to **All** to see finished ones too. Tick a task's checkbox to mark it done, or delete it.

## 7. Study timer

1. Go to **Timer**.
2. Choose the **Timer mode**:
   - **Stopwatch (until stopped)** counts up until you stop it.
   - **Countdown** runs for the number of minutes you enter and tells you when the time is up.
3. Optionally pick a task under **Task (optional)** to record what the session was for.
4. Click **Start**. You can move to other pages while it runs; a small indicator in the header shows the timer is still going.
5. Click **Stop** to end the session. It is saved to your account.

**Reset** throws away a session that has not been saved; QuizTrick asks you to confirm.

## 8. Dashboard, profile and theme

- **Dashboard** shows your study snapshot: today's tasks, your last study session and your latest quiz score, with shortcuts to each area.
- **Profile** lets you set a display name (up to 60 characters). Your email is shown but cannot be changed there.
- **Theme**: the button in the header switches between light and dark. Your choice is saved to your account, so it follows you to other browsers.

## 9. Send notes from Canvas (browser extension)

The *QuizTrick for Canvas* extension sends a Canvas page, a file on it, or text you highlighted straight into **Add study text**, so you do not have to copy and paste. It works in Chrome and Edge. It never saves anything by itself: you always review the text and click **Save study text**.

### Install it (once)

The extension is not in the Chrome Web Store. You load it from the project folder:

1. Download the project from GitHub (**Code → Download ZIP**) and unzip it.
2. Open `chrome://extensions` (in Edge: `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the `extension` folder inside the project.
5. Click the puzzle-piece icon in the toolbar and pin **QuizTrick for Canvas**.

### Send a page

1. Open a Canvas page, assignment or syllabus.
2. Click the QuizTrick icon. The popup shows the title, a preview of the text and the character count.
3. Click **Send to QuizTrick**. A new tab opens on **Add study text** with the title and text filled in and the note "Imported from Canvas. Review it below before saving." If you were signed out, sign in first and the text is waiting for you.
4. Review it, click **Save study text**, and generate a quiz as usual.

To send only part of a page, highlight that part before clicking the icon. This is the best choice on pages such as Modules or Grades, where the whole page contains a lot of menu text.

### Send a file

When the Canvas page is a Word, PDF or PowerPoint file, or links to some, the popup lists them under **Files on this page**. Click one. The extension downloads it from Canvas and QuizTrick reads it exactly as if you had uploaded it yourself. The same limits apply (4 MB, 30 documents an hour, no scanned PDFs). In a Modules list, open the file first so the popup can see it.

### What the popup tells you

| Message | Meaning | What to do |
|---|---|---|
| Ready | 200 to 20,000 characters found | Click Send |
| Too short | Fewer than 200 characters, or nothing readable | Highlight more text, or open a page with more content |
| Too long | More than 20,000 characters | Highlight a section, or send it all and trim it in the editor |
| Can't read this page | Browser settings pages, the Web Store, the built-in PDF viewer | Use a normal web page, or upload the file in QuizTrick |

## 10. Limits at a glance

| Item | Limit |
|---|---|
| Password | 8 to 72 characters |
| Study text | 200 to 20,000 characters; title up to 120 |
| `.txt` upload | 100 KB |
| `.docx`, `.pdf`, `.pptx` upload | 4 MB, 30 documents an hour |
| Questions per quiz | 5, 10 or 15 |
| Quiz generation | 20 an hour, at most 30 seconds each |
| Short answer | 200 characters |
| Task | subject up to 100 characters, description up to 500, 1 to 600 minutes |
| Staying signed in | up to 7 days |

## 11. Troubleshooting and FAQ

**I did not get the confirmation or reset email.** Check the spam folder and that you typed the address correctly. Wait a minute, then request it again.

**The Save button refuses my text.** Look at the character count. The text must be between 200 and 20,000 characters.

**"We couldn't read that document."** The file may be password-protected, damaged, a scanned PDF, or an old `.doc`/`.ppt`. Save it as `.docx`, `.pptx` or a text PDF, or paste the text.

**Quiz generation failed or says the text is unsuitable.** Click **Try again**. If it keeps failing, the text may have too little factual content for the number of questions: add more notes or ask for fewer questions.

**A message says I have reached an hourly limit.** You have generated 20 quizzes or uploaded 30 documents in the last hour. Wait a little; taking quizzes and pasting text still work.

**My short answer was marked wrong but it means the same thing.** Short answers are compared with the expected word or phrase, ignoring capitals and final punctuation. Synonyms and spelling mistakes count as wrong. Check the correct answer on the results page.

**A question is wrong.** Questions are AI-written and can contain mistakes. Go by your notes, and generate a new quiz if needed.

**Does QuizTrick see my Canvas grades or submit anything to Canvas?** No. The extension only reads the page you are looking at, and only when you click its icon. It cannot change anything in Canvas.

**Who can see my notes and scores?** Only you. Each account can read only its own texts, quizzes, scores, tasks and sessions. See [LEGAL-ETHICAL-PROFESSIONAL.md](LEGAL-ETHICAL-PROFESSIONAL.md) for how your data is handled.

**How do I delete my data?** Deleting a study text deletes its quizzes and scores. There is no delete-account button in the app; to have your whole account removed, contact the project team through the GitHub repository.

**Does it work on a phone?** QuizTrick was designed and tested for laptop and desktop screens. It opens on a phone, but that layout is not supported.
