# ClaudeCert progress

Short hand-off file. Read it at the start of a ClaudeCert study session. Update it at the end of each day ("wrap up"). Keep it under 60 lines.

## Start of a session

1. Read `_project/README-FIRST.md`, this file, then the Day block Prash names in `learn/claudecert/developer.md` (or `start.md` for Days 1 to 3).
2. Ask for folder access if not connected: the site repo (`C:\Users\ipras\workspace\iprash.github.io`) and CertLab (`C:\Users\ipras\workspace\CertLab`). Test deletes (`touch _rmtest; rm _rmtest`) before any commit; request the delete grant if it fails.
3. Before editing a hand-written file (TPM, ea-prep-01), check `git log -3 -- <file>` to see whether another chat changed it.

## State (11 Dec 2026)

- Exam: Developer Foundations, moved to **Thu 24 Dec 2026** (Prash, 11 Dec). Earlier dates (5 Dec, site's 10 Nov) are gone. Do NOT change the dates on the site. Reschedule or cancel up to 24 hours before (R1, check R6). Free-exam window ends 31 Dec; his tier is still unconfirmed.
- Done: Days 1 to 7 (Day 5 was rest). Day 7 files `01_API/models_compare.py` and `notes.md` (commit 4400aeb in CertLab). Drills in the bank: Day 4 (Q2.4, Q2.5, Q5.4), Day 6 (Q4.4, Q5.5, Q6.4), Day 7 (Q2.6, Q5.6, Q5.7). Day 8 onward not started.
- CertLab repo: `C:\Users\ipras\workspace\CertLab` (private, GitHub iPrash). Delete grant must be requested each session; if git leaves `.lock` files, request it or `mv` them to a stale name.
- Weak areas from baseline: Claude API Mechanics, Agent Construction, Agent Patterns and Frameworks. Domains 7 and 8 all rated 1.
- Never record or discuss exam question content (NDA, R1 section 13). The repo is public.

## Crunch plan (set 11 Dec, 13 days to the exam)

This is a personal route through the site for the next two weeks. The site itself stays the full 28-day course: no day, bullet or date was removed or changed (Prash, 11 Dec: he may push the exam date again). Do not edit the site to match this plan.

One session of about 90 minutes a day: build or read 60 min with a script Claude supplies and runs, then 20 min Drill. Weights: D2 33.1, D5 16.8, D1 14.7, D6 11.0, D8 10.6, D7 8.1, D3 3.1, D4 2.6. For him only, this fortnight, skip: rest days, Also bullets, optional courses, the Day 9 vision build.

| Date | Plan day | Domains |
|---|---|---|
| 12 Dec | 8 errors, streaming, retries | D2, D4 |
| 13 Dec | 10 caching and 11 batches | D2, D5 |
| 14 Dec | 15 tool use by hand | D8, D1 |
| 15 Dec | 16 tool choice and 17 workflow or agent | D8, D1 |
| 16 Dec | 18 Agent SDK and hooks, 20 context engineering | D1, D6, D7 |
| 17 Dec | 13 prompting and 14 structured output | D6, D2 |
| 18 Dec | 21 MCP and 23 security | D8, D7 |
| 19 Dec | 22 Claude Code and Skills, Day 9 skim | D3, D2 |
| 20 Dec | 24 evals and 27 software engineering gaps | D4, D2 |
| 21 Dec | Timed mock from the bank (about 30 questions) | all |
| 22 Dec | Fix the two weakest domains from the mock | |
| 23 Dec | Light recall only, no new topics | |

If the 21 Dec mock is weak across the board, discuss moving the exam before the 24-hour cutoff.

## Decisions

- Python tooling is `uv` (not venv). Run scripts with `uv run python <file>`.
- Names: `CertLab` repo and workspace, `CertLabDev` key, folders `01_API`, `02_Prompts`, `03_Agent`, `04_MCP`. CamelCase, acronyms in capitals, underscore after the number. Python files lowercase.
- IDE: VS Code, opened on the CertLab folder. No other IDE.
- Since 25 Nov, to save time, Claude writes and runs the build script (test data stays real), and Prash reads the output, records findings and answers the Drill. He can ask to write code himself again. Earlier rule: Prash wrote the build code. Drill questions have always been Claude's. Drill procedure (developer.md "Drill." blocks, since 28 Oct): Claude asks each question with no options; Prash answers cold, no docs; Claude marks and corrects him and holds him to a correct answer; only then does Claude add the multiple-choice version (own wording, never from the exam guide) to `drills.md`. Review his files against the day's checkbox only when he asks.
- Never copy exam-guide sample questions into any file or chat.
- Git: before any commit in any repo, check `git config user.email`. In CertLab and in iprash.github.io it must be `136493+iPrash@users.noreply.github.com`. Prash's global identity is CoachPrash, so repo-level config is required. Claude commits, Prash pushes.
- Commands go in separate code blocks, one command per block.

- Site links: external links on all learning sites open in a new tab with a ↗ arrow. Generated sites use `external_links_new_tab` in `_site.json`; hand-written TPM and ea-prep-01 have it in the HTML. A chat in 25 Oct overwrote ea-prep-01 and removed it; restored in 3c04666. Never save a whole hand-written file from an older copy.
- Every course with a Partner Academy (Skilljar) copy links there so progress records for his organisation. Path courses use `/path/claude-developer/...`; R17, R20, R21, R22 use the catalog copy (R17 = `/claude-with-the-anthropic-api`). Only R108 and the tutorials R109 to R113 stay on Claude Academy (no partner copy; checked 28 Oct).
- Day 4 lessons: `stop_reason` has seven documented values; `output_tokens` includes thinking (`output_tokens_details.thinking_tokens`); `max_tokens` caps thinking plus text; the matched stop sequence is in `msg.stop_sequence` and is not in the text.

- Day 6 lessons: token counting is free and returns a number only; text costs about 2.8 characters per token on Haiku 5.5 (count with the exact model); image cost follows pixel size, not file size; identical requests vary in wording, so test facts, never exact strings; the context window holds input plus the reply (thinking included).

## Next

- 12 Dec: Day 8 per the crunch plan. Start with Recall (5 bank questions, mix Q2.6, Q5.6, Q5.7 and Q5.4), then the script, then the Drill. Wait for his output after every command.
