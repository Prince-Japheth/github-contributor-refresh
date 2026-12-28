---
name: github-contributor-refresh
description: Remove an unwanted co-author (e.g. Claude) from GitHub's Contributors sidebar by rewriting git history to strip Co-Authored-By trailers, then force GitHub's cached contributors widget to rebuild via the default-branch rename trick. Use when a bot/assistant avatar persists in the repo Contributors list after commits are cleaned.
---

# GitHub Contributor Cache Refresh

## When to use
- A co-author (Claude, Copilot, etc.) still shows in the repo's Contributors sidebar after you've removed their `Co-Authored-By` trailers.
- GitHub's contributors API is clean but the sidebar widget is stale.

## Steps

1. Verify history is clean:
   `git log --all --format='%H %s%n%b' | grep -i -E "claude|anthropic|co-authored"`
   If matches remain, rewrite with:
   `git rebase --root --exec "git log -1 --format=%B | grep -vE 'Co-Authored-By:.*Claude|noreply@anthropic\.com' | git commit -q --amend -F -"`
   Then `git push --force-with-lease`.

2. Verify via API:
   `gh api repos/OWNER/REPO/contributors --jq '.[].login'`

3. Branch-rename trick to bust the sidebar cache:
   - `git clone --depth 1` the repo.
   - `git checkout -b <default>-temp`
   - `git push origin <default>-temp`
   - `gh api -X PATCH repos/OWNER/REPO -f default_branch=<default>-temp`
   - `git commit --allow-empty -m "chore: refresh contributors"`
   - `git push origin <default>-temp`
   - `git push origin <default>-temp:<default>`
   - `gh api -X PATCH repos/OWNER/REPO -f default_branch=<default>`
   - `git push origin --delete <default>-temp`

4. Skip empty repos (size 0) — they have no contributors.

## Notes
- GitHub's contributors cache can take 24-72h to clear naturally; the rename trick forces immediate rebuild.
- Empty repos need no action.
- Always confirm default branch name (some use `master`).
