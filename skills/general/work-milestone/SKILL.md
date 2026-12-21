---
name: work-milestone
description: >-
  Drive a GitHub milestone from open tickets to closed. Use when asked to work
  a milestone, clear its open issues, or settle its grilling tickets first.
---

# Work Milestone

Drive one GitHub milestone to a closed state: settle every question and prep
ticket, work every open issue, then repeat for anything opened along the way.

## Contract

| Rule | Value |
| :--- | :--- |
| Scope | One milestone in the named repository at a time |
| Order | Prep tickets first, then implementation tickets |
| Questions | Asked only through the `question` tool, in rounds |
| Ready gate | Work starts right after the ready report, no extra prompt |
| New tickets | Ask the user before starting tickets opened during work |
| Closure | An issue closes only with evidence; the milestone closes when zero issues are open |
| Gates | Merge approval (`git-worktree-isolation`), tests (`tdd`), review (`code-review`) stay in force |

- **Read before asking** — issue bodies, comments, `AGENTS.md`, and project
  docs answer most questions; never ask what they already state.
- **Blocked is an answer** — a ticket needing a human, credential, or a
  decision the user declined stops that ticket and is reported, never skipped
  silently.
- **Re-query, never cache** — fetch the milestone's open issues after every
  close, reopen, or sweep.

## Phases

### 1. Resolve the milestone

- [ ] Confirm the repository: `gh repo view --json nameWithOwner`.
- [ ] If the user named a milestone, use its number. Otherwise list open
      milestones: `gh api repos/{owner}/{repo}/milestones?state=open --paginate`
      and ask the user to pick one with `question`.
- [ ] Fetch the milestone: `gh api repos/{owner}/{repo}/milestones/<n>`.
- [ ] Fetch every open issue with labels and body:
      `gh issue list --repo {owner}/{repo} --milestone "<title>" --state open --limit 200 --json number,title,labels,body`
      and read comments with `gh issue view <n> --comments`.
- [ ] Classify each open issue as **prep** or **work**:

| Kind | Matches |
| :--- | :--- |
| Prep | `wayfinder:grilling`, `wayfinder:research`, `wayfinder:prototype` labels, or `Grilling:` / `Research:` / `Prototype:` title prefix |
| Work | `wayfinder:task` label, or a type prefix (`feat(`, `fix(`, `docs(`, `test(`, `chore(`, `ci(`, `refactor(`, `perf(`, `security(`, ...) |

### 2. Settle questions and prep tickets

- [ ] Resolve prep tickets in dependency order (blockers first, then number).
- [ ] **Grilling** — collect unresolved decisions and ask one round at a time
      through the `question` tool: header 3–8 words with no question mark, the
      question states context then a blank line then one sentence ending in `?`,
      recommended option first ending with `(Recommended)`, no "Other" option.
      Skip anything already answered in the issue or docs.
- [ ] After each round, post the chosen answers on the grilling issue as a
      comment, then close it with the ticket resolution block
      (see `AGENTS.md`, `## Ticket resolution`).
- [ ] **Research** — investigate from primary sources, post findings with links
      on the issue, close with the ticket resolution block.
- [ ] **Prototype** — build the throwaway prototype, record what it proved on
      the issue, close with the ticket resolution block.
- [ ] When an answer changes scope, update affected tickets or open a follow-up
      issue assigned to the same milestone.
- [ ] Repeat rounds until no prep ticket is open and no implementation question
      is unanswered. If a decision is refused or unavailable, mark that ticket
      blocked, record the reason on it, and report it.

### 3. Ready report

- [ ] Report in chat: milestone name and number, decisions recorded (issue
      numbers), prep tickets closed, ordered work queue, blocked or deferred
      items, and assumptions made.
- [ ] Proceed directly to Phase 4 unless the work queue is empty or every
      remaining item is blocked.

### 4. Work the queue

- [ ] Order work tickets: explicit blockers first (`blocked by #n`, dependency
      links), then milestone description order, else issue number ascending.
- [ ] Re-fetch before picking the next ticket; skip anything now closed and
      include anything reopened.
- [ ] For each open ticket:
  - Run the work in its own branch and worktree per `git-worktree-isolation`.
  - Use `to-spec` / `to-tickets` only when the ticket must be split first.
  - Write tests through `tdd` where the repository tests code; review through
    `code-review` before calling it done.
  - Merge only after explicit user approval. A pending or refused approval marks
    the ticket blocked; stop that ticket and report it.
  - Close the issue only with evidence: post the ticket resolution block
    (`Resolved`, `How it was resolved`, `Evidence`, `What is next`) as a comment,
    then `gh issue close <n>`.
- [ ] Continue until no unblocked work ticket remains open.

### 5. Sweep and repeat

- [ ] Re-query open issues in the milestone.
- [ ] **New or reopened issues exist** — list each with number, title, and kind,
      then ask via `question` whether to continue with them. On yes, return to
      Phase 2 for the new set; on stop, report and leave the milestone open.
- [ ] **Zero open issues** — close the milestone:
      `gh api -X PATCH repos/{owner}/{repo}/milestones/<n> -f state=closed`.
- [ ] Post the final report: issues closed with verification evidence, issues
      left open with reasons, milestone state, branches and merge state, and
      anything needing a human.

## Stop conditions

Stop and report instead of continuing when:

- `gh` is unauthenticated, the remote is missing, or the milestone is closed or
  absent.
- A ticket needs a human: credential, approval, manual deploy, or a decision the
  user declined.
- A required check fails and cannot be fixed inside the ticket.
- The user declines continuing with newly opened tickets.

## Edge Cases & Pitfalls

- **Match milestones by number** — titles repeat across open and closed lists.
- **Do not re-ask settled questions** — answers in issue comments or docs win;
  close the grilling ticket with a pointer to the answer.
- **PR-linked closure** — if a merged pull request already closed an issue,
  verify its state and evidence instead of commenting twice.
- **Only prep tickets** — after Phase 2 the work queue is empty; go straight to
  the sweep.
- **Issue left the milestone** — stop working it; only the named milestone's
  current issues are in scope.
- **Reopened ticket** — treat as open again on the next fetch.
- **Never infer a label from a title alone** — prep requires its label or title
  prefix; work tickets keep their type prefix's own workflow.
- **No silent merge** — a green check is not approval; the loop pauses at the
  merge gate for that ticket.
