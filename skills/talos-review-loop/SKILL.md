---
name: talos-review-loop
description: Clear Talos AI review findings on a rtb_v3 or agent_framework (framework submodule) PR by looping fix → resolve conflicts → reply → `/talos` until Talos itself adds the `ai-reviewed` label. Use when asked to address, fix or respond to review comments on a PR, to "run the Talos loop", or to get a PR AI-reviewed.
---

# Talos review loop

Talos is the AI PR reviewer on the rtb_v3 and agent_framework repos. It re-reviews a PR when someone comments `/talos`, and when it finds nothing left it adds the `ai-reviewed` label ("AI reviewed") itself. That label is Talos's sign-off and the loop's only stop signal.

## Rules

- Never add the `ai-reviewed` label yourself; it must come from Talos.
- Resolve a review thread yourself only when its finding is verified fixed in the current code (see "When to stop without the label"); never resolve one you can't point to a verified fix for.
- Being asked to address review comments counts as approval to commit and push those fixes (on `xianwu-dev`, in both repos). Bump the `framework` pointer in rtb_v3 after a framework push.
- Track each PR separately; one PR's label says nothing about another.
- If new framework commits land on an agent_framework PR that already has `ai-reviewed`, tell the user the label predates them.

## Loop

Run `gh` escalated (outside the sandbox) so it can read the macOS keyring; check `gh auth status` first.

1. **Read the open findings.** List the unresolved review threads and Talos's latest summary comment:

   ```bash
   gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{id isResolved path line comments(first:20){nodes{author{login} body url}}}}}}}' -F o=<owner> -F r=<repo> -F n=<pr> \
     --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved|not)'
   gh pr view <pr> -R <owner>/<repo> --comments
   ```

2. **Fix each finding** at its root cause, update or add tests, and run `uv run pytest test/tests_by_claude -q` (or the affected area). If a finding is wrong, don't change code; explain why in the reply.
3. **Resolve branch conflicts, if any.** Check every round, since the base branch can move while you wait on Talos:

   ```bash
   gh pr view <pr> -R <owner>/<repo> --json mergeable,baseRefName --jq '{mergeable, base: .baseRefName}'
   ```

   If `mergeable` is `CONFLICTING`, commit your fixes, then `git fetch origin && git merge origin/<base>` (merge, not rebase, so the push needs no force), resolve each conflict keeping both sides' intent, rerun the tests, and commit the merge. In rtb_v3, a conflict on the `framework` pointer means picking a framework commit that contains both sides: merge the framework's base into its own branch first if needed, push it, then stage that commit (`git add framework`). If a conflict needs a judgment call you can't settle from the code, stop and ask the user.
4. **Commit and push** the fixes (framework first, then bump the pointer in rtb_v3 if the framework changed). When an rtb_v3 PR bumps the `framework` pointer and the fix belongs in the framework, fix and push the framework branch first, then bump the pointer.
5. **Reply on each thread** saying what changed (with the commit SHA) or why no change is needed:

   ```bash
   gh api graphql -f query='mutation($t:ID!,$b:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$t,body:$b}){comment{url}}}' -F t=<thread_id> -f b='Fixed in <sha>: ...'
   ```

6. **Re-trigger Talos:** `gh pr comment <pr> -R <owner>/<repo> --body '/talos'`
7. **Wait for the new review: check every 2 minutes, for at most 15 minutes.** Run the loop below as one background command (never long foreground sleeps or scheduled wakeups); it checks at once, then every 2 minutes, 8 checks in all, and exits on the first hit. Set `T` to the time the `/talos` comment was posted (`date -u +%Y-%m-%dT%H:%M:%SZ` right after posting) and `H` to the PR's head SHA. Read its first output line a few seconds after starting it to confirm the check runs; if it prints `ERR`, fix the command at once instead of retrying it unchanged.

   ```bash
   bash -c 'R=<owner>/<repo> N=<pr> H=<head_sha> T=<posted_at>
   for i in 1 2 3 4 5 6 7 8; do
     r=$(gh pr view "$N" -R "$R" --json labels,reviews --jq "{labeled: ([.labels[].name] | index(\"ai-reviewed\") != null), reviewed: ([.reviews[] | select((.author.login | test(\"talos\"; \"i\")) and .commit.oid == \"$H\" and .submittedAt > \"$T\")] | length > 0)} | .done = (.labeled or .reviewed)") || { echo "ERR $r"; exit 1; }
     echo "$(date -u +%H:%M:%S) $r"
     case "$r" in *"\"done\":true"*) echo DONE; exit 0;; esac
     [ $i -lt 8 ] && sleep 120
   done; echo TIMEOUT'
   ```

   Why it is written this way: it runs under `bash -c` and does every comparison inside jq, because the default shell may be zsh, where `set -- $var` doesn't word-split and a shell-side check silently never matches. It waits for a Talos *review* of the head commit submitted after `/talos`, not any Talos comment: Talos answers `/talos` within seconds with a "Review queued." comment, which isn't the review.

   `DONE` with `labeled: true` → stop and report. `DONE` with `reviewed: true` but no label → go back to step 1 with the new findings, first applying "When to stop without the label" below. `TIMEOUT` → stop waiting and tell the user Talos hasn't responded; don't re-post `/talos`.

## When to stop without the label

Before fixing anything in a round, check each finding Talos still calls unaddressed against the current code. Talos keeps some threads open even after the fix lands; the known case is rtb_v3 threads pinned to the `framework` submodule pointer (e.g. `framework` line 1), since Talos doesn't verify code inside the submodule. If every remaining finding is in fact already fixed (you can point to the commit and file:line):

1. Reply once on each such thread with the evidence (commit SHA, file:line), using the step 5 command. Skip the reply if the thread already has one with that evidence.
2. Resolve each such thread:

   ```bash
   gh api graphql -f query='mutation($t:ID!){resolveReviewThread(input:{threadId:$t}){thread{id isResolved}}}' -F t=<thread_id>
   ```

3. After all of them are resolved, post `/talos` exactly once (step 6) so Talos can add `ai-reviewed`, then wait per step 7. If no new commits were pushed since Talos's last review, post `/talos --force` instead (plain `/talos` is a no-op on an already-reviewed head; `--force` re-reviews it and adds the label when all clear), still exactly once. Don't post `/talos` or `/talos --force` again after that: if Talos answers with new findings, report them to the user; if it doesn't add the label, tell the user the PR is done except for the label, listing the resolved threads and their evidence.

Leave open any thread whose fix you can't verify in the current code, and report it to the user.

If only some findings are false-open, fix the real ones, reply on and resolve the false-open ones (steps 1–2 above), and continue the loop.

## Report

Open the report with the label status as its own first line, so the user can't miss it: **"✅ PR #<n> has the `ai-reviewed` label"** (added by Talos at <time>, on head `<sha>`), or **"❌ PR #<n> does not have `ai-reviewed` yet"** plus what's blocking it. Do this the moment the wait loop sees the label, before anything else.

Then, for each PR: its URL, how many rounds ran, and what was fixed vs. pushed back on.
