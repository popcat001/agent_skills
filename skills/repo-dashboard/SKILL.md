---
name: repo-dashboard
description: Create or update a repo dashboard artifact with a changelog of major features and commit and PR activity charts. Use when the user asks to create, update, refresh, or republish a repo or project dashboard, or after a major feature ships in a project that already has one.
---

# Repo dashboard

A single-page dashboard for a repo, published as a Claude artifact and saved in the repo (default `docs/repo_overview/`, not `dashboard/`, so it is not confused with dashboards in the product itself). Its core is an **Updates** changelog of major features, with activity charts and headline stats above it.

## Create

Create a dashboard artifact for this repo. Look at the project first and choose sections that fit it, for example headline stats, activity charts, a list of its main components, and the Updates changelog. Save the file in the repo, publish it, and put the artifact link in an HTML comment at the top of the file so later runs can find it.

Updates requirements:
- Major changes only, judged by impact, not by type: a new feature, a big bug fix, a large refactor or a major UI redesign all qualify. The test: would someone who uses, runs or builds on the project still want to hear about it a month later, because it changes what they can do or how the product works? Small fixes, routine refactors, minor polish, doc or test commits and dependency bumps fail it, and so does a change that only switches a value, default, limit or version (a model switch, a timeout), even when users can see it. Before finishing, run the test on every new entry and drop the ones that fail.
- One sentence per entry, saying what changed for the user (for a fix, what now works; for a refactor, what it makes possible or better). Titles are plain words; avoid shorthand like "as you" (say "per user" or "as the signed-in user").
- Grouped by month, newest first, with a date and an area tag.
- Tag by what was built, not by what it touches: read how the existing entries use each tag and match it. A feature of the app itself (a page, an API, a publishing service, citations, links) is Platform even when it handles data; Data is for pipelines and ETL that load or reshape data. Before finishing, list each tag's entries and check that they read as one kind of work.
- Expandable and collapsible, with expand all and collapse all.
- Build it from the full git history, including any submodules, not a sample.

Activity and stats requirements:
- Two charts, stacked one above the other at full width (not side by side): **Commits per day** and **PRs merged per day**, both over the same last-6-months window.
- Each chart covers the repo and every submodule, as bars stacked by repo with one colour each, a legend with each repo's total, and the peak day. Each bar's tooltip shows the split.
- Count commits on the default branch (`main`) of each repo, merges included, from `git log --since=<window start> --date=short origin/main` after a fetch. Count PRs with `gh pr list --state merged --search "merged:>=<window start>"` per repo.
- Headline stats come from the same sources: commits on main across all repos, commits and PRs merged in the window, plus project counts (agents, skills, tests, source files) counted the same way as the previous snapshot so the numbers stay comparable.
- Header chips name the branch the stats describe (`branch main`) and the repos covered. Leave out values that change without a feature shipping, such as the model name or working-tree state.
- Keep the data inline as small `[date, n_repo1, n_repo2, ...]` arrays with a comment naming the command that produced them, so the next run can regenerate them.

## Update

Find the existing dashboard file and its artifact link. Add the new major changes to Updates under the right month, following the same requirements, including any major change from before the last snapshot that it missed. Regenerate the chart data and stats for a window ending today, and refresh any component lists the change affects. Render the page (for example with headless Chrome) and check that both charts draw and nothing wraps or clips before reporting. Republish to the same artifact link; if publishing isn't available in the session, say so instead of claiming it is published.

## Always

Do not commit the file without asking.
