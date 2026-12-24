# Changelog

All notable changes to hachibu. Versions follow [semver](https://semver.org): patch = wording, minor = new playbook/principle/workflow/eval, major = memory layout or behaviour users rely on (with a migration note).

## [0.13.1] · 2026-12-24
- **One address for every agent:** BudgeBit's agent address is now `https://mcp.budgebit.com/mcp`. The setup guide shows it directly instead of placeholders. Older addresses keep working, so nobody needs to reconnect.
- **Current limits:** Pro is 1,500 requests a day (the docs still said 5,000), and Plus connects 4 agents with 3,000 a day.
- Why: Claude and Gemini used to need different, longer addresses, which was easy to get wrong.

## [0.13.0] · 2026-12-23
- **Comments on tasks:** new tool `add_comment` (`tasks` scope) writes a comment on a task as the user, marked with the connection's name. `list_tasks` with `task_id` now shows the task's open comments and the people on its list, and `get_context` returns `user_id`.
- Why: an agent can now answer a question or leave a finding where the people on a task will see it. Mentions notify people, so it comments only when the user asks.

## [0.12.2] · 2026-12-22
- **Bills on a shared pot:** `list_bills` now returns `shared_pot` and `owner`, and `propose_bill` takes `pot_id`. Anyone in the pot can pay or skip such a bill; only its owner edits it.
- Why: couples and housemates now keep one shared bill instead of a copy each, so agents should count it once and not suggest adding it again.

## [0.12.1] · 2026-12-22
- **Where to confirm drafts:** BudgeBit now has a **Drafts** button at the top of the screen that shows every waiting draft from every app (money, tasks, habits, notes) in one place. The skills and the tool list now point users there instead of **BudgeBit › Assistant**. Note drafts now show their whole text, rendered, before saving.
- Why: users confirmed drafts by hunting through each connection's chat or each app's home; one place is faster and is what BudgeBit shows now.

## [0.12.0] · 2026-12-12
- **Skills:** BudgeBit users can write their own recipes in Notes › Skills. New tools `list_skills`, `use_skill` (read), `propose_skill` (`draft`), `create_skill` and `update_skill` (`tasks`). `hachibu-memory` now checks `list_skills` when it loads memory and follows a matching skill inside hachibu's rules.
- **Memory:** `recall_memories` is now `recall_memory` (the Memory pages in Notes); new `update_memory` (`tasks` scope) adds one line right away, and `propose_memory` drafts one.
- Why: the user's own way of doing a review or a plan should win over a generic default, and "remember this" should land in the same Memory the BudgeBit assistant reads.

## [0.11.0] · 2026-12-11
- **Change a draft in place:** new tools `update_draft` and `list_drafts` (`draft` scope). Instead of drafting the same thing again, an agent re-runs the draft's `propose_*` tool with the full new input and BudgeBit replaces the card the user hasn't confirmed yet (own drafts, same kind, last 7 days). Works for money, task, note and habit drafts.
- **Timers on read-and-draft connections:** `start_timer` (Pro) and `stop_timer` now need only the `draft` scope, not `tasks`.
- Why: "make it 500 instead" should fix the waiting card, not leave two cards to choose from, and starting a timer is safe to do without full task access.

## [0.10.0] · 2026-12-07
- **Links:** `create_tasks`, `update_task`, `propose_task` and `propose_task_update` take `links` (transaction and Notes page ids, up to 20 each). `list_tasks` with `task_id` now shows what a task links and what links to it; `list_transactions` has a `linked` column.
- **Draft a task with its subtasks:** `propose_task` takes `subtasks` (up to 20). The user confirms one card; BudgeBit saves the parent first, then each subtask in order.
- Why: a plan step and the spend or note behind it belong together, and read-and-draft connections can now draft a whole small project in one card.

## [0.9.0] · 2026-12-05
- **Receipts from agents:** new tool `add_transaction_receipt` (`tasks` scope, now shown in BudgeBit as "Manage tasks, habits, notes and receipts") attaches a receipt photo or PDF to a transaction. It never changes the transaction.
- **File limits:** files from agents are checked before they're stored and count toward the user's storage, plus a daily cap per person (Free 10 files / 20 MB, Pro 100 / 200 MB, Plus 200 / 500 MB). New limit errors `API_FILES`, `API_FILE_MB` and `API_FILES_OFF` are handled like the other limits: stop, say what was reached and when it resets.
- Why: kakeibo reviews go faster when the receipt sits on the transaction, and the user's plan should decide how much an agent can upload.

## [0.8.0] · 2026-11-14
- **Habits in Top 3:** a day's Top 3 can now hold habits. `list_top_priorities` lists them (`kind: habit`, goal, done) and `set_top_priorities` takes `habit_ids` for a day (after the tasks, 3 in all; left out = the day's habit picks stay).
- **Draft a habit check-in:** new tool `propose_habit_log` (`draft` scope) drafts a check-in the user confirms in BudgeBit, for connections without the `tasks` scope. Eval `18-habits` covers both.
- Pro's habit limit is now stated as up to 100.
- Why: some days the one thing that must happen is a habit, and read-and-draft connections can now log habits with the user's OK.

## [0.7.0] · 2026-11-14
- **Habits:** BudgeBit now has a Habit Tracker (Check, Yes/No and Number habits, streaks, strength). New tools `list_habits` and `habit_history` (any connection) and `log_habit` (`tasks` scope; logs today or a past day, never creates or deletes habits). Day planning places open habits as anchors; weekly reviews add a habit line (this week %, strength). New eval `18-habits`.
- Why: habits are the user's daily anchors, and logging "I drank 2 more glasses" by voice keeps the tracker honest without opening the app.

## [0.6.0] · 2026-11-11
- **Top 3 priorities:** BudgeBit now has a Top 3 for the day and for the week (on its Dashboard and Calendar). New tools `list_top_priorities` (any connection) and `set_top_priorities` (`tasks` scope; replaces a period's Top 3, never changes the tasks). Day and week planning read the user's Top 3 first and build around it; when it's empty the coach suggests 3 and, with the user's OK, saves them. Weekly reviews count how many Top 3 picks got done. New eval `17-top-3`.
- Why: the user's own picks are the best signal of what matters today, and a saved Top 3 stays visible in BudgeBit all day.

## [0.5.0] · 2026-11-10
- **Custom fields:** the tools reference covers BudgeBit's custom fields: `list_task_lists` shows each list's fields, `list_tasks` shows values and filters with `field` + `field_value`, and `create_tasks` / `update_task` take `custom_fields` by field name and option label.
- **Task timer:** new tools `start_timer` and `stop_timer` (Pro only, one timer at a time) and `time_tracked` (actual time by task and day). Weekly reviews use `time_tracked` for the priority balance when it has entries. New eval `16-timer-and-fields`.
- Why: the coach can compare planned time with real time, and keep a list's fields up to date without guessing.

## [0.4.0] · 2026-11-08
- **Works on BudgeBit Free:** agent connections are no longer Pro-only. Free connects 1 agent with 100 requests a day; Pro connects 2 with 5,000. Setup docs, the getting-BudgeBit steps and the tools reference say so.
- **Limit errors:** the tools reference explains BudgeBit's structured limit errors (`API_DAILY`, `API_RATE`, `API_DRAFTS`, `API_WRITES`, paused connections) and how the coach handles them: stop, say what was reached and when it resets in local time, mention the upgrade once. New eval `15-limit-reached`.
- Why: anyone can try hachibu for free, and the coach stays calm and honest when a daily budget runs out.

## [0.3.1] · 2026-11-08
- BudgeBit tools reference catches up with the server: `list_tasks` takes `assigned_to_me`; `create_tasks` takes `assignee_id` and `repeat` + `repeat_every`; `update_task` takes `assignee_id`; daily caps for drafts (~200) and direct task writes (~300) are listed.
- Why: the coach can filter to your own tasks, set up repeating tasks and plan around the real limits.

## [0.3.0] · 2026-11-08
- **Works with any AI agent:** setup steps for Claude, Claude Code, Gemini app and CLI, Hermes, Codex, Cursor, Windsurf, VS Code and plain HTTP are in `docs/connect-agents.md`. They match BudgeBit's own Connections page.
- `AGENTS.md` is now the single source of instructions. `CLAUDE.md` and `GEMINI.md` load it, and `.agents/skills` mirrors the skills for agents that look there.
- The BudgeBit tools reference now covers connection scopes (read, draft, tasks), the direct task tools (`create_task_list`, `create_tasks`, `update_task` with `append_description`), and rate limits. Drafts are confirmed in BudgeBit › Assistant.
- Onboarding can save Coach Memory directly when the connection has the tasks scope, after one OK from the user.
- Why: anyone can plug hachibu into the agent they already use, with the same rules everywhere.

## [0.2.0] · 2026-11-08
- **Update checks:** hachibu now tells you when a newer version is out, with one line on what's new and the update steps for your setup. It never updates by itself. It checks during onboarding, at the weekly review, or when you ask.
- **First-run priorities:** onboarding opens by asking your top 3 life priorities (health, money, relationships and so on). Plans, weekly reviews and money goals use them to pick what matters most and to flag a priority that got no time.
- **BudgeBit growth:** when BudgeBit adds tools, the coach notices and suggests an update. Maintainers have a documented path for adding new tools.
- **Getting BudgeBit:** if BudgeBit isn't connected, the coach explains how to connect it instead of guessing. After onboarding, it makes one friendly suggestion for organising life in BudgeBit.
- 3 new eval cases (first-run priorities, no BudgeBit, update check), `AGENTS.md` for any AI agent, a `VERSION` file, tagged releases with Claude.ai zips, and CI that checks the versions match.
- Why: installed copies stay current as hachibu and BudgeBit grow, and every new user starts from what matters to them.

## [0.1.0] · 2026-11-08
First release.
- **hachibu**: plan my day, plan my week, overdue triage, energy check-ins, "when should I do X", focus help. Energy model (Peak, Creative, Shallow, Recovery), 10 planning rules, kami and neutral zone themes, 9 playbooks, `energy_stats.py`.
- **hachibu-money**: kakeibo quick checks, spending analysis, next month's budget, afford-it checks, bills and subscriptions, savings goals, transaction logging, shared pots.
- **hachibu-review**: weekly and monthly hansei + kaizen reviews with a coach self-check that recalibrates capacity.
- **hachibu-memory**: onboarding from the user's own data, Coach Memory stored in BudgeBit (parent task + 5 subtasks), templates, optional local mode for Claude Code.
- **hachibu-improve**: the skill loop: anonymised changes, eval-first, versioned PRs.
- Evals (11 cases), CI checks (frontmatter, links, shared-file sync, personal-data scan), issue templates, plugin marketplace entry.
- Why: one coach that plans time, energy and money together, grounded only in BudgeBit data, and shareable with anyone.
