# N12 — Git Hooks, Triage & CI/CD

**Category:** Delivery & Operations · **Default:** on · **Depends on:** N2; N5/N6 for the test gate

## Enable when

The repository uses Git and GitHub automation. Skip for throwaway prototypes or
remotes without GitHub Actions.

## Questions

1. **Hooks** — enable `commit-msg` (Commitlint) and `pre-push`? What should the
   pre-push gate run: `test:all`, lint only, or nothing? Default: **`test:all`** —
   the pre-push hook is the only place the expensive test tier runs locally.
2. **Agent worktrees** — install the worktree helper
   (`agent-worktree.ps1` / `.sh`) and the isolated-branch approval/merge contract
   so implementation agents never write in the user's working tree and never
   merge before the user approves? Default: yes when N9 is enabled.
3. **Release automation** — Release Please for SemVer release PRs and changelogs?
4. **Container publishing** — multi-arch (AMD64 + ARM64) image publishing to
   GHCR? Requires N11.
5. **Triage** — issue forms (bug only, or bug + feature), PR template, and remote
   labels (`bug`, `agent-triage`, `self-repair`, `verified`)?

## Steps

1. `<pkg_mgr> add -D husky @commitlint/cli @commitlint/config-conventional`, then
   `pnpm exec husky init`.
2. Deploy [commitlint.config.mjs.template](../../resources/templates/commitlint.config.mjs.template)
   to `commitlint.config.mjs`; wire `.husky/commit-msg` to
   `pnpm exec commitlint --edit "$1"`.
3. Wire `.husky/pre-push` to the **expensive test tier** from question 1:
   ```bash
   <pm> run test:prepush
   ```
   It must run the full Jest project **and** Playwright. When N5/N6 are disabled,
   degrade to lint only and record the degradation in the report.
4. Deploy the worktree helper from [scripts/](../../scripts/) to `scripts/`:
   [agent-worktree.ps1](../../scripts/agent-worktree.ps1) and
   [agent-worktree.sh](../../scripts/agent-worktree.sh). Record the contract in
   `AGENTS.md` and `.agents/rules/agent-boundaries.md` when N9 is enabled.
5. Add the tier scripts from [testing-guide.md](../testing-guide.md#5-unified-packagejson-test-scripts):
   `test:fast`, `test:e2e`, `test:all`, `test:prepush`.
6. Run [init_triage_infra.ps1](../../scripts/init_triage_infra.ps1) to scaffold
   [bug_report.yml](../../resources/templates/bug_report.yml.template),
   [issue_config.yml](../../resources/templates/issue_config.yml.template), the PR
   template, and the remote labels when `gh` is authenticated.
7. Deploy the release automation:
   - [release-please-config.json.template](../../resources/templates/release-please-config.json.template)
     to `release-please-config.json` and
     [release-please-manifest.json.template](../../resources/templates/release-please-manifest.json.template)
     to `.release-please-manifest.json`. Keep `package-name: ""` while
     `include-component-in-tag` is `false`; a non-empty name makes Release Please
     refuse to tag the merged release PR (`PR component: undefined does not match
     configured component`), which silently blocks every later image.
   - Chain the pipeline as numbered, dispatch-linked stages — never one mixed
     workflow and never `workflow_run`:
     - `01 Tests` (the CI workflow) runs the gates (`quality`, plus browser and
       compose tiers when present) and ends with a tiny dispatch job that
       `needs` every gate, runs only on a `main` push or manual dispatch on
       `main`, and calls `gh workflow run release-please.yml --ref main` with
       `tested_sha` = the gated commit and `upstream_run_id` (retry the call
       three times; the job is skipped on pull requests).
     - [release-please.yml.template](../../resources/templates/release-please.yml.template)
       to `.github/workflows/release-please.yml`, named `02 Release Please`,
       triggered by `workflow_dispatch` only. It stands down with a warning and
       no side effects when the current `main` tip differs from `tested_sha`
       (a manual dispatch without the input is the operator retry path), then
       runs Release Please and dispatches each image workflow **by file name**
       once on the new tag, only when a release was created — so **only merging
       the release PR** produces images, exactly once per tag.
     - Number the image stages after it (`03a`, `03b`, `03c`, digests last as
       `06`); parallel checks (docs, weekly security scan, manual mirrors) carry
       no stage number. A separate `on: release` workflow would never fire:
       Release Please uses `GITHUB_TOKEN`, and GitHub suppresses runs for
       token-created tags and releases — the explicit dispatch is the chain.
   - Enable `.next/cache` build caching, the Playwright browser cache, and the
     native multi-arch matrix (`ubuntu-latest` + `ubuntu-24.04-arm`) only when
     selected. Build from the release tag, not the push SHA, so the
     baked `NEXT_PUBLIC_APP_VERSION` matches the version tag.
8. Record `ci_cd_provider` and `release_automation` in `docs/project.json`.

## Acceptance

- [ ] `.husky/commit-msg` and `.husky/pre-push` exist and are executable.
- [ ] A non-conventional commit message is rejected locally.
- [ ] `.husky/pre-push` invokes `test:prepush` (or the documented degraded
      equivalent) — the expensive tier, not a fast subset.
- [ ] `scripts/agent-worktree.ps1` and `.sh` exist when agent worktrees were
      selected, and `AGENTS.md` names the isolation + approval/merge contract.
- [ ] `.github/ISSUE_TEMPLATE/bug_report.yml` and `config.yml` exist; labels exist
      when `gh` is authenticated and a remote is present.
- [ ] `release-please-config.json` and `.release-please-manifest.json` exist;
      `package-name` is `""` whenever `include-component-in-tag` is `false`.
- [ ] `01 Tests` ends with a dispatch job that `needs` every gate, runs only on
      `main`, and passes `tested_sha`; `02 Release Please` is
      `workflow_dispatch`-only and stands down when `main` moved past
      `tested_sha`. No stage uses `workflow_run` or a duplicate trigger.
- [ ] Image workflows are dispatched by file name, once per tag, only when the
      release stage created a release; a release-PR-only push publishes
      nothing and does not move `latest`.
- [ ] When container publishing is enabled, `publish` builds `linux/amd64` and
      `linux/arm64` on native runners and `merge` pushes `<version>`,
      `<version>-sha-<short>`, `sha-<short>`, and `latest`.
- [ ] The pre-push gate references only scripts that exist.
- [ ] `triage` is named in `AGENTS.md` when the logging contract was
      installed.

## Notes

- Without `bootstrap-sha`, Release Please scans history from before the tooling
  existed. A red gate must never reach dispatch: the dispatch job `needs` every
  gate, and the release stage re-verifies the tested SHA is still the tip.
- `gh repo edit --enable-issues` is required before the forms appear on GitHub.
- The pre-push hook is the only local execution point for Playwright and the full
  Jest project; do not add a second full-suite gate to commit-time hooks.
- The release PR is the human gate: until the user merges it, no release is
  created, so no architecture builds and no tag is pushed. A merged release PR
  that stays on `autorelease: pending` means the component/branch mismatch above.
- Details: [cicd-and-release-automation-guide.md](../cicd-and-release-automation-guide.md).
