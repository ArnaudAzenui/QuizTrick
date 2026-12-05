# Legal, Ethical and Professional Considerations

CSC-4900 Capstone, Fall 2026 · QuizTrick · Hillary Agbele, Muhammad Fardin Islam, Arnaud Chenui Azenui, Isaiah Hammonds

This document explains how QuizTrick follows legal requirements, ethical principles and professional practice, and says plainly where it falls short. Each claim points to the code or document that backs it. The ethical framing follows the ACM Code of Ethics and Professional Conduct and the ACM/IEEE Software Engineering Code of Ethics.

## 1. Legal considerations

### 1.1 Privacy and student data

QuizTrick is used by students and stores what they give it. It collects only what the features need:

| Data | Why it is kept |
|---|---|
| Email address and password | To sign in. Passwords are handled by Supabase Auth and stored hashed; the app never sees or stores them in plain text. |
| Display name (optional) | Shown in the app |
| Study texts | The source for quizzes |
| Quizzes, answers and scores | Grading and score history |
| Study tasks and timer sessions | The task list and timer |
| Theme preference | Light or dark mode |

It does not collect a student ID, grades from any course, location, contacts or payment details, and it contains no advertising or analytics trackers.

How the data is protected:

- **Each account sees only its own rows.** Row-level security in the database enforces this on every table, not only in the application code (`supabase/migrations/0001`, `0002`). The schema tests check that one user cannot read, change or delete another user's data (`supabase/tests/01_schema.test.sql`).
- **Answer keys never reach the browser** before a quiz is submitted; grading happens on the server (`src/backend/services/grading.service.ts`, `attempt.service.ts`).
- **Secrets stay on the server.** The database service key and the AI key live only in environment variables, never in the repository (`.env.example`, `.gitignore`, `docs/SETUP.md`).
- **Transport and browser protections.** The site is served over HTTPS; session cookies are HttpOnly; a Content-Security-Policy, `X-Frame-Options: DENY` and `X-Content-Type-Options: nosniff` are set on every page (`next.config.mjs`).
- **Input is validated twice**, in the API (`src/backend/validation/schemas.ts`) and by database constraints.
- **Uploaded documents are not stored.** A Word, PDF or PowerPoint file is read in server memory to extract its text and then discarded (`docs/DOCUMENT-UPLOADS.md`).

**FERPA.** FERPA governs education records held by a school. QuizTrick is not run by the university, is not connected to its student information system, and holds no official records. Practice-quiz scores in QuizTrick are a student's private study data, not grades. We still treated the data with the same care: no sharing between users, no instructor or administrator view, and minimum collection.

**Third parties that process data.** Supabase hosts the database and authentication, Vercel hosts the application, and an AI provider (an OpenAI-compatible service, set by configuration) receives the study text when a quiz is generated. Only the study text and the instructions for writing questions are sent to the AI provider; no name, email or account identifier is sent (`src/backend/services/quiz-generator/prompt.ts`).

**Deletion.** A user can delete any study text, which removes its quizzes and scores, and can delete individual quizzes and tasks. Deleting an account in the database removes every row that belonged to it (checked by a schema test). *Limitation:* there is no delete-account button in the app; removal of a whole account is done by the team on request. A public release would need self-service deletion and a published privacy policy.

### 1.2 Copyright and course materials

Students may add material they did not write, such as an instructor's slides or a textbook passage. QuizTrick is designed so that this stays personal study use:

- A study text is visible only to the account that added it. There is no sharing, publishing or search across users.
- The original file is never stored or redistributed; only the extracted text is kept, for that student.
- Generated questions are shown only to that student.

The student remains responsible for having the right to use the material, as they would be when copying it into their own notes.

### 1.3 Canvas and the browser extension

The extension was built to stay inside what a student is already allowed to do:

- It uses no Canvas developer key and no institutional API access. It reads the page the student has open, with the student's own session, and only when the student clicks the extension icon (`activeTab` permission).
- It requests three browser permissions (`activeTab`, `scripting`, `storage`) and no blanket access to any website (`extension/manifest.json`).
- It cannot write to Canvas, and it never saves to QuizTrick without the student reviewing the text and clicking Save.
- Text waiting to be handed over is kept in the browser's local storage and is deleted once delivered, or after 10 minutes.
- It is not published in a browser store; it is loaded manually for the course demonstration.

### 1.4 Software licences

Every runtime and development dependency we rely on directly (Next.js, React, Supabase client libraries, Zod, officeparser, Tailwind CSS, Vitest, ESLint, TypeScript) is under a permissive open-source licence (MIT or Apache-2.0), which allows this use. The services are used within their free-tier terms. The repository is public for grading and deployment and does not yet carry a licence file, so the team keeps all rights to its own code by default.

### 1.5 Accessibility

The target is WCAG 2.1 level AA. What is in place: colour tokens chosen for AA contrast in both themes and contrast fixes from an Iteration 3 pass, a "Skip to content" link, labelled form fields with error messages tied to them, full keyboard operation of the quiz (including A–D shortcuts), visible focus states and `aria` attributes on navigation and status messages. *Limitation:* a formal screen-by-screen WCAG audit report has not been completed, so we do not claim certified conformance.

## 2. Ethical considerations

### 2.1 Honest use of AI

- **Transparency.** The home page states that quizzes are AI-generated and may contain errors, and the user manual repeats it.
- **Accuracy.** AI output can be wrong. The model is instructed to write questions answerable from the student's text alone and not from outside knowledge; every reply is validated for structure before it is saved; unusable text is refused instead of producing invented questions. This reduces errors but cannot guarantee factual accuracy, and the manual tells students to trust their notes over a questionable question.
- **Prompt injection.** The student's text is passed to the model as fenced source material with an instruction never to follow commands inside it, so a pasted document cannot redirect the model.
- **No training use by us.** We do not use student text to train anything. What the AI provider does with requests is governed by that provider's API terms.

### 2.2 Academic integrity

QuizTrick is a self-study tool. It makes practice questions from a student's own material and grades only its own practice quizzes. It does not answer graded coursework, does not interact with Canvas quizzes or assignments, and submits nothing to any course. The extension copies text the student can already see and could copy by hand. As with any study aid, using it on material an instructor has restricted would be the student's violation of course policy, not something the tool is designed to enable.

### 2.3 Fairness and avoiding harm

- The service is free, needs only an email address, and runs in any modern browser, so cost and hardware are not barriers.
- Grading is by fixed rules (exact option, or the expected short answer ignoring case and final punctuation), applied the same way to every user. The manual states that synonyms and misspellings are marked wrong, so a score is not mistaken for more than it is.
- The quiz generator accepts any language and technical or non-English material, and does not judge content by English word lists.
- Practice scores are private and feed nothing else. A score does not record whether hints were used, and we say so.
- Rate limits (20 generations and 30 document reads per user per hour) keep one user from exhausting the shared free quota for everyone.

### 2.4 Honest reporting

We report what was built and tested as it is. Features added beyond the Statement of Work (true/false questions, custom question mix, practice mode, document uploads, the Canvas extension) are labelled as additions. Testing that was planned but not completed is listed as not completed in `docs/TEST-REPORT.md`, not left out.

## 3. Professional considerations

| Practice | How the project follows it |
|---|---|
| Requirements-driven work | Features trace to the SOW, WBS, SRS and SDD; requirement IDs (FR, SEC, NFR) appear in code comments and tests |
| Code review | No direct pushes to `main`. Every change is a pull request reviewed by a teammate; `CODEOWNERS` routes each folder to its owners and branch protection requires an owner's approval |
| Continuous integration | Every pull request runs lint, type checking, the unit tests, a production build and the database schema tests (`.github/workflows/ci.yml`) |
| Testing | 548 unit tests and 86 schema checks, plus manual security, integration and usability checklists (`docs/TEST-REPORT.md`) |
| Security by design | Least privilege in the database, server-only secrets, validation at two layers, rate limiting, security headers |
| Maintainability | Routes, services, validation and shared constants are separated; limits are defined once in `src/shared/constants.ts`; the AI vendor is behind a swappable provider interface |
| Documentation | README, setup guide, API contract, user manual, test report and this document are kept in the repository beside the code |
| Credit and teamwork | Work was divided by area and recorded per person in `docs/PROGRESS.md`; third-party libraries are listed in `package.json` |
| Working within competence and scope | The team chose a browser extension over the Canvas API because the API needs administrator approval we did not have, and declined features (OCR, analytics, account-level sharing) that could not be done properly in the time |

### Mapping to the ACM Code of Ethics

| Principle | In QuizTrick |
|---|---|
| 1.1 Contribute to society and human well-being | A free tool that helps students study from their own material |
| 1.2 Avoid harm | Private data by default, rate limits, no silent saving or truncation, AI limits disclosed |
| 1.3 Be honest and trustworthy | AI use disclosed; scope additions and untested areas reported |
| 1.5 Respect the work of others | Licensed dependencies; uploaded material stays private to the student |
| 1.6 Respect privacy | Minimum collection, per-user isolation, no trackers, nothing personal sent to the AI provider |
| 2.1, 2.2 High quality and professional competence | Reviews, CI, tests, typed code |
| 2.5 Thorough evaluation of systems and risks | Security checklist, schema tests of isolation, documented limitations |
| 2.9 Design systems that are robustly secure | Row-level security, server-side grading, CSP, validated input |
| 3.1 Public good as the central concern | No monetisation, no data resale, accessibility as a design goal |

## 4. Known limitations

- No self-service account deletion and no published privacy policy or terms of use.
- No formal WCAG audit report.
- AI-written questions can be wrong; correctness is not verified by a human.
- Study text is processed by a third-party AI provider under that provider's terms.
- The extension is unpublished and loaded manually, so it has had no store review.
