# Changelog

All notable changes to the `dknauss/authorship` fork are documented in this file.

Scope notes:
- Baseline upstream branch: `humanmade/authorship` `develop`
- This file tracks fork-local delivery history and coordination milestones.

## Unreleased

### Changed
- README declares `Tested up to: WordPress 7.2`. Verified against 7.2 final (2026-12-18): PHPUnit passes single-site (224 tests) and multisite (240 tests), and in a browser the authors field adds a co-author, saves, and reloads in the DataForm post sidebar; the front end and feeds credit both authors.
- Unit Tests workflow adds a WordPress 7.2 lane on PHP 8.3 alongside the 6.6 matrix and the nightly lane.
- Verified against WordPress 7.2 Beta 1 (`7.2-beta1-64674`): PHPUnit passes single-site (224 tests) and multisite (240 tests), and the authors field renders, searches, saves, and reloads in 7.2's new DataForm post sidebar. Core's own Author field stays hidden there, because the REST `wp:action-assign-author` link is still removed.
- Unit Tests workflow adds a WordPress nightly lane on PHP 8.3, so pull requests catch upcoming-release breakage without waiting for the weekly nightly run.

## 2026-03-15

### Added
- Attribution lifecycle hook contract (Build-08):
  - `authorship_set_authors_before`, `authorship_set_authors_after`, `authorship_set_authors_failed` hooks in `set_authors()` with normalized `$context` array (`source`, `operation`, `actor_user_id`).
  - `authorship_deleted_user_sync_post_updated`, `authorship_deleted_user_sync_post_failed`, `authorship_deleted_user_sync_completed` hooks in user-deletion sync.
  - 13 contract tests across `test-post-saving.php` (7), `test-user-deletion.php` (4), `test-cli.php` (2).
  - Hook contract specification: `docs/audit/authorship-observability-hook-contract.md`.
- 15 hook/filter contract tests (`test-hook-filter-contracts.php`) covering:
  - `authorship_supported_post_types` filter (add/exclude)
  - `authorship_default_author` filter (override, empty array)
  - `authorship_author_assignment_failure` action (argument verification)
  - Comment notification/moderation recipient filters
  - `hide_quickedit_authors` quick edit suppression
  - Guest author role registration and zero-capability enforcement
  - `create_guest_authors` and `attribute_post_type` capability mapping
- Build-01 (multisite + hook/filter coverage) now complete.
- Guest author login blocking: `filter_authenticate_block_guest_authors()` in `inc/namespace.php` — returns `WP_Error` for pure guest-author accounts at priority 100, with 5 tests covering block, passthrough, null, error, and multi-role cases.
- 240 PHP tests, ~1,620 assertions total.

### Changed
- Coverage threshold ratcheting (Build-02): PHP 63% -> 67%, JS functions 70% -> 73%.
- Psalm baseline reduced from 339 to 328 lines (5 unnecessary annotations removed).
- Phase 04 complete: all builds (01, 02, 03-07, 08) delivered and locally verified.

### Fixed
- **Doc correction:** Guest author login blocking (`authenticate` filter) was never implemented but was erroneously marked "Resolved — Phase 01 Build-02" in `known-gaps.md` and `architecture.md` since `f05a756`. The misattribution occurred because all three adjacent security items were annotated by proximity rather than code verification. Now actually implemented and documented.

## 2026-03-13

### Added
- Test coverage expansion: 34 new tests across three areas:
  - `arrayMove.ts` utility (8 Jest tests)
  - `InsertPostHandler` class (9 PHPUnit tests)
  - Multisite workflow scenarios (8 PHPUnit tests, `@group ms-required`)
- Atom feed test (`test-feed-atom.php`) verifying multi-author name attribution.

### Changed
- **Editor UX:** Replaced oversized author avatar cards with compact chip/pill design in block editor sidebar.
- **Atom feed fix:** `filter_the_author_for_rss` now handles all feed formats (`is_feed()`) instead of only RSS2 (`is_feed('rss2')`).
- **Byline-feed separation:** Extracted `inc/byline-feed.php` to standalone `byline-feed` branch. Fork focuses on core multi-author data; structured feed output (Byline spec namespace) moves to a companion plugin consuming Authorship through an adapter pattern.
- Updated planning docs to reflect byline-feed extraction:
  - `.planning/byline-spec-plan.md` — reclassified as companion plugin design doc
  - `.planning/known-gaps.md` — feed section updated (RSS2 ✅, Atom ✅, structured output → companion)
  - `.planning/README.md` — "Planned enhancements" → "Companion project plans"
  - `.planning/STATE.md` — current build state and recent work
  - `04-execution-board.md` — reconciled PR/merge statuses for Builds 05-07
  - `README.md` — Atom feeds marked complete

### Coordination
- Reviewed upstream draft PRs #175, #176, #177 — all solid.
- Cleaned up 25 stale local branches; retained 3 active upstream PR branches + develop.
- Pushed `byline-feed` branch to remote for companion plugin development.

## 2026-03-08

### Added
- Frontend modernization across Phase 03 Builds 01-12:
  - migrated JS toolchain to `@wordpress/scripts` and Node 20 baseline
  - replaced `react-sortable-hoc` with `@dnd-kit/*`
  - upgraded `react-select` to v5
  - migrated `AuthorsSelect` data wiring from HOCs to `useSelect`/`useDispatch`
  - expanded JS test coverage for init/reorder/selection/accessibility behavior
- Accessibility verification artifacts:
  - `docs/audit/accessibility-author-selector.md`
  - `docs/manual-testing-checklist.md`
  - Build-12 AT evidence artifacts and transcript ledger structure
- Coverage and analysis hardening:
  - JS coverage threshold command (`npm run test:js:coverage`)
  - fork-local Psalm advisory tooling (`composer analyse:psalm`)

### Changed
- Updated fork documentation to reflect current execution state and quality gates:
  - `README.md`
  - `docs/audit/roadmap-global.md`
  - `docs/audit/roadmap-01.md`
  - `.planning/phases/03-frontend-modernization-authorship/*`
- Scoped style linting target to SCSS files in CI workflow docs/config context.

### Fixed
- Selector remove-control accessibility label now includes author name context (`Remove author <name>`).
- Added `.playwright-cli/` to `.gitignore` to avoid local tool artifact noise.

### Coordination
- Merged fork PRs:
  - #9 `Phase 03 Build-12: AT evidence and remove-label a11y fix`
  - #10 `Docs: align README with fork workflow and quality gates`
- Pruned stale local/remote phase-chain branches no longer needed after merge.

## 2026-03-07

### Added
- Completed Phase 02 Build sequence and closeout planning/docs:
  - deterministic CLI migration controls and coverage expansion
  - PHPStan baseline reduction to zero ignored errors
  - coverage gate ratcheting policy and CI parity
- Added global roadmap and phase execution docs:
  - `docs/audit/roadmap-global.md`
  - `docs/audit/roadmap-01.md`
  - `.planning/phases/02-fork-first-delivery-authorship/*`
  - `.planning/phases/03-frontend-modernization-authorship/*`

### Changed
- Shifted to fork-first completion criteria:
  - phase completion decoupled from upstream merge acceptance
  - upstream submission treated as coordination, not delivery gating

### Coordination
- Opened upstream HM packaging wave:
  - #162 Tooling/CI modernization
  - #163 Guest author + observability hardening
  - #164 CLI migration reliability
  - #165 Editor asset fix
- Opened upstream Phase 03 PR set:
  - #167 Build-01, #168 Build-02, #169 Build-03, #170 Build-04, #171 docs, #172 Build-11
- Tagged submission checkpoint: `phase-02-submission-2026-03-07`.

## 2026-03-06

### Added
- Initial fork audit/planning baseline and build queue scaffolding.
- Early audit evidence expansion and roadmap initialization for Phase 01 work.

## Follow-up status

- Assistive-tech matrix: manual VoiceOver pass is recorded; NVDA transcript capture remains an open follow-up item in `docs/manual-testing-checklist.md` (`UI-06`).

## See also

- `docs/audit/roadmap-global.md`
- `docs/audit/roadmap-01.md`
- `.planning/phases/`
