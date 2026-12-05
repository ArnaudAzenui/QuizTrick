# QuizTrick Test Report

Commit tested: `113b220` (`main`) · Automated run: December 4, 2026 · Node 22.23.2, macOS 27.2, Vitest 3.2.7, Next.js 15.5

## 1. Summary

| Level | What | Result |
|---|---|---|
| Static checks | ESLint, TypeScript (`tsc --noEmit`) | Pass, no errors or warnings |
| Unit and component tests | 548 tests in 40 files (Vitest) | **548 passed, 0 failed**, 1.9 s |
| Database schema tests | 86 checks, run on a fresh database and again with every migration applied twice | **Pass** in CI on this commit (Nov 24) |
| Production build | `next build` | Pass |
| Extension integration | Code checklist (29 rows) and real-Canvas run (25 rows) | 28 of 29 code-checklist rows pass, 1 not recorded; 3 of 25 real-Canvas rows recorded, all pass |
| Manual system tests | Live setup, timings, security (37 rows) | Checklist written; results not recorded in the repository |
| External tester sessions, load test, cross-browser matrix, WCAG audit | Planned in WBS 1.7 | No results recorded in the repository |

The automated levels are complete and green. The manual system-test levels have written procedures, but most of their results are not yet recorded here; section 5 lists exactly what is outstanding.

## 2. How to reproduce

```bash
npm install
npm run lint         # ESLint
npm run typecheck    # TypeScript
npm test             # 548 unit and component tests
npm run build        # production build
npm run test:db      # 86 schema checks, needs Docker
```

`npm run check` runs typecheck, tests and build together. The same steps run in GitHub Actions on every pull request and every push to `main` (`.github/workflows/ci.yml`, jobs `check` and `schema`); a pull request cannot merge unless both pass.

## 3. Unit and component tests

Tests live in `tests/unit/`, one file per module. Services are tested against a mocked database client, React components are rendered and exercised, and the extension is tested in jsdom against saved Canvas pages (`tests/fixtures/canvas/`) and real `.docx`, `.pdf` and `.pptx` files (`tests/fixtures/documents/`).

| Area | Test files | Tests | What is covered |
|---|---|---|---|
| Accounts and sessions | `auth`, `auth-service`, `auth-callback`, `auth-pages`, `auth-redirect`, `middleware`, `session-cookies`, `profile-service` | 78 | Register, login, logout, password reset, email-link callback, protected-route redirects, cookie settings, profile updates |
| Study texts and uploads | `text-validation`, `text-service`, `study-text-ui`, `document-extraction`, `document-upload-route`, `content-quality` | 62 | Length and file limits, save/list/delete, editor behaviour, reading real Word/PDF/PowerPoint files, bad and oversized files, garbled-text detection |
| Quiz generation | `quiz-generator`, `generate-quiz`, `ai-provider`, `question-mix` | 59 | Prompt building, validation of the AI reply, retries and timeout, rate limit, custom question mix, provider errors |
| Quiz taking and grading | `grading-service`, `attempt-service`, `quiz-for-taking`, `quiz-runner`, `delete-quiz`, `results-timer` | 106 | Answer normalisation and scoring, attempt submission, answer keys withheld from the browser, navigation, flags, keyboard shortcuts, quiz deletion, results screen |
| Study tasks | `task-service`, `task-ui` | 27 | Create, list, complete, delete, form validation |
| Study timer | `session-service`, `timer-modes` | 22 | Saving sessions, time validation and clock skew, stopwatch and countdown |
| Score history | `history` | 11 | Attempt list, best-score flag, incorrect-answer review |
| Theme preference | `preference-service` | 18 | Read and save the theme, invalid values |
| API and shared code | `api-envelope`, `validation-schemas`, `format` | 51 | Error envelope, every input schema, formatting helpers |
| Canvas extension | `extension-handoff`, `extension-popup`, `extension-popup-dom`, `extension-extract`, `extension-files`, `extension-import`, `extension-import-editor` | 114 | Page reading on Canvas fixtures, popup states, file listing and download checks, handoff to the editor, message validation, limits kept equal to the app's |
| **Total** | **40** | **548** | |

Result on December 4, 2026: 40 of 40 files passed, 548 of 548 tests passed, none skipped.

## 4. Database schema tests

`supabase/tests/01_schema.test.sql` applies the four migrations to a throwaway PostgreSQL 16 container and runs 86 checks. The suite runs twice: on a fresh database, and on one where every migration was applied twice, because re-running a migration is normal on a shared Supabase project.

What the checks cover:

- **Ownership isolation**: a user cannot read, insert, update or delete another user's texts, quizzes, questions, attempts, tasks, sessions or preferences.
- **Answer keys**: question rows with answers are not readable by the browser role.
- **Atomic operations**: saving a quiz with its questions and submitting an attempt either complete fully or not at all.
- **Constraints**: every length, range and format limit that the API validates is also enforced by the database.
- **Rate limiting**: generation and document-extraction counters.
- **Cascades**: deleting a text removes its quizzes and attempts; deleting an account removes every row it owned.

Result: all 86 checks passed in both passes in GitHub Actions on commit `113b220` (run of November 24, 2026). The suite was not re-run locally on December 4 because it needs Docker; the commit is unchanged since that run.

## 5. Manual and system testing

### 5.1 Extension integration (`docs/EXTENSION-INTEGRATION.md`)

| Part | Rows | Recorded |
|---|---|---|
| A. Review of each piece against its contract | 24 | 24 pass |
| B. Wiring the pieces together | 5 | 4 pass, 1 not recorded (B5) |
| C. Run on real Canvas pages | 25 | 3 pass (C17, C18, C20: a PowerPoint, a PDF and a Word file sent from canvas.uncp.edu in Chrome and read by the editor, against a local build, Nov 23); 22 not recorded |

### 5.2 Live setup, timings and security (`docs/ITERATION3-VERIFICATION.md`)

The checklist has 37 rows: 6 on the live Supabase and Vercel setup, 5 timing measurements against the 2-second page-load and 30-second generation ceilings, and 26 security checks (protected routes, cross-user isolation, input validation, secrets, rate limits, upload and practice-check routes). **No results are recorded in the repository for these rows.** The behaviours behind most of the security rows are covered by the automated tests in sections 3 and 4, but they have not been confirmed by hand against the deployed site in this document.

### 5.3 Not recorded in the repository

| Planned test (WBS) | Status |
|---|---|
| Acceptance test cases, pass/fail sheet (1.7.1.2) | No results in the repository |
| Load test with 20 concurrent users (1.7.1.3) | No results in the repository |
| Cross-browser matrix: Chrome, Firefox, Safari, Edge (1.7.1.4) | No results in the repository |
| External tester sessions, at least two students (1.7.2) | Session sheet prepared (`docs/TESTER-SESSION.md`); findings not recorded |
| WCAG AA contrast audit report (1.6.2.4) | Contrast fixes merged; no written report |

## 6. Defects

No test is failing and there are no open pull requests. Problems found during development were fixed in the pull request that found them, each with a test; the history is in the merged pull requests on GitHub. No defect list from system testing exists yet, because the results in section 5 are outstanding.

## 7. Known limits of the testing

- Unit tests use a mocked database and a mocked AI provider. Real AI replies are validated at run time, but their quality is not something an automated test can assert.
- The browser extension's download step depends on Canvas's file server; it was confirmed on one Canvas instance (canvas.uncp.edu).
- There are no automated end-to-end browser tests; end-to-end behaviour relies on the manual checklists above.
