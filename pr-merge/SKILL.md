---
name: pr-merge
description: >-
  Create a pull/merge request, wait for CI status checks to pass (GitHub or
  GitLab), and merge into the default branch. Invoke only when explicitly
  requested by the user; do not invoke automatically.
disable-model-invocation: true
---

# Create PR/MR, wait for checks, and merge

Run this workflow only when the user explicitly requests creating a PR/MR and
merging. Stop and ask for confirmation before the actual merge once status
checks pass, since provider rules or branch protections may block merging. Stop
immediately for any genuine blocker, required user decision, or permission gate.

## Preflight

1. Inspect the current repository, branch, working tree, remotes, and
   requested change. Detect the hosting platform (GitHub via `gh` or GitLab
   via `glab`), the default branch, configured merge methods, and any branch
   protection or ruleset requirements. Do not assume protections or reviews
   that are not configured.
2. Preserve all unrelated and uncommitted work. Do not reset, discard, amend,
   or commit changes that are not part of the requested change. If local
   changes cannot be safely separated from the requested change, stop and ask
   how to proceed.
3. Check applicable contribution requirements, PR/MR templates, and repository
   instructions (`AGENTS.md`, `CONTRIBUTING.md`, etc.) before proceeding. Ask
   for human-authored submission text if a policy or template requires it.

## Open PR/MR and verify

1. Review the exact diff and ensure no generated or unrelated files are
   included.
2. Run relevant local checks defined by the repository, proportionate to the
   change.
3. Always use a pull/merge request targeting the default branch. If one does
   not exist, push the branch and create one:
   - GitHub: `gh pr create --base <default-branch> --head <branch> ...`
   - GitLab: `glab mr create --target-branch <default-branch> --source-branch <branch> ...`
   Keep the description accurate and based only on information supplied by the
   user or present in the change. When an issue number is provided, reference
   it in the PR/MR description (for example, `Closes #<number>` or following
   the repository template).
4. Wait until all required status checks / CI pipelines complete for the
   latest PR/MR head:
   - GitHub: `gh pr checks <number> --watch`
   - GitLab: `glab ci status --watch` (or `glab mr view <number>` / polling
     the MR pipeline until finished)
   Verify the head SHA matches the revision being merged. Stop and report if
   any required check fails, is cancelled, stale, or unverifiable. Do not
   infer success from starting checks, a partial green result, or an earlier
   revision.
5. Confirm any required review or discussion conditions from current branch
   rules and repository policy. Do not bypass protections.

## Conflicts and merge

- Resolve conflicts automatically only when the intended result is clear from
  the change and surrounding code. Preserve unrelated work and re-run relevant
  checks and CI on the resolved result. If intent is ambiguous, resolution
  risks unrelated changes, or checks fail, stop and ask the user.
- Once all required checks pass and the head SHA is unchanged, summarize the
  check results and ask the user to confirm merging (noting that provider rules
  or branch protections may still block the merge). After confirmation, merge
  using the repository's configured merge method (prefer squash merge when
  configured/allowed):
  - GitHub: `gh pr merge <number> --squash` (or configured method)
  - GitLab: `glab mr merge <number> --squash --yes` (or configured method)
- Do not merge directly into the default branch, force-push, bypass
  protections, or use a disallowed merge method.

## Confirm completion

After merging, verify GitHub or GitLab reports the PR/MR as merged into the
default branch, and record the resulting merge commit or URL. If any blocker
prevents the merge, leave it unmerged and report the specific blocker.
