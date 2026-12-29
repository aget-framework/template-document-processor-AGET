# Changelog

## [3.41.1] - 2026-12-29

### Fixed

- Wind down and the close skill ask for open steps as bullets under `## Pending Work`, which wake-up shows, and for the reason of each decision; wind down also counts the person's own steps and uncommitted work.
- Wake-up lists the open goals of `governance/GOALS.md` (`scripts/wake_up.py`).
- `AGENTS.md` names the heading for open steps.

### Changed

- Advanced the template's framework version from v3.41.0 to v3.41.1.

For framework changes, see the [core v3.41.1 release notes](https://github.com/aget-framework/aget/blob/v3.41.1/release-notes/v3.41.1.md).

## [3.41.0] - 2026-12-28

### Changed

- The close skill (`aget-close-session` 1.1.0): `--time-box`, `--retro` and `--observations` have one written meaning.
- Advanced the template's framework version from v3.40.2 to v3.41.0.

For framework changes, see the [core v3.41.0 release notes](https://github.com/aget-framework/aget/blob/v3.41.0/release-notes/v3.41.0.md).

## [3.40.2] - 2026-12-24

### Changed

- `README.md`: the Quick Start names the packages the checks need.
- `.gitignore`: `.env` variants, common key files and the backups of the Claude settings are left out of Git.
- Advanced the template's framework version from v3.40.1 to v3.40.2.

### Fixed

- `scripts/permission_cleanup.py`: a second run on the same day keeps the first backup of your settings.

For framework changes, see the [core v3.40.2 release notes](https://github.com/aget-framework/aget/blob/v3.40.2/release-notes/v3.40.2.md).

## [3.40.1] - 2026-12-23

### Changed

- Advanced the template's framework version from v3.40.0 to v3.40.1.

No breaking change. For framework changes, see the [core v3.40.1 release notes](https://github.com/aget-framework/aget/blob/v3.40.1/release-notes/v3.40.1.md).

## [3.40.0] - 2026-12-22

### Fixed

- `scripts/fleet_scope.py`: the MD5 file fingerprint is marked `usedforsecurity=False`, so Bandit rule B324 no longer reports it. The fingerprint value is unchanged.

### Changed

- Advanced the template's framework version from v3.39.1 to v3.40.0.

No breaking change. For framework changes, see the [core v3.40.0 release notes](https://github.com/aget-framework/aget/blob/v3.40.0/release-notes/v3.40.0.md).

## [3.39.1] - 2026-12-18

### Fixed
- `scripts/friction_review_ext.py` (sha256 `999e88af8313bc8b1c23dce3919a0e57679eb2d9f7806ddc2bbfdb1bd92a199b`): the git blob id is a SHA-1 identifier, not a security hash; that call is now marked `usedforsecurity=False`, so the B324 finding on it is gone from a member's security scan.
- `scripts/capture_friction.py` (sha256 `3629cf550032dbd9413416385996ee3383c65827f50d33326c1b4a0f9f4a47a5`) and `scripts/friction_review_ext.py`: in a git repository, a retried capture whose first attempt left no recovery mark now repairs the missing mark, or is refused, instead of reporting success with the mark missing, and the hook reads one stable client event ID: an `event_id` that is non-blank text or an integer is used (an integer is read as its text; before, a non-zero integer ID such as 12345 made the hook report UNAVAILABLE and drop the capture); blank text and any other type are ignored, and then a valid `message_id` is used if present, else the report is captured with no usable ID.
- `scripts/wind_down.py` (sha256 `27654d2df23faa216b76efddd58657558cd826187dc2310d442dea892da3c219`): a second wind-down in the same minute no longer overwrites the earlier session record; it creates the next free `_2`, `_3` file.

No new capability and no breaking change. For framework changes, see the [core v3.39.1 release notes](https://github.com/aget-framework/aget/blob/v3.39.1/release-notes/v3.39.1.md).

## [3.39.0] - 2026-12-07

### Added
- `scripts/capture_friction.py` (sha256 `a2449eb77c68d6d3b9458ab75153ca6a896dfda3dbc9adbe8304ca27ece0e6ab`) records a marked friction report verbatim in `sessions/friction_captures.md` under a durable capture ID, and `scripts/friction_review_ext.py` (sha256 `cfb007060596ce42934b5e3ab1662126063b0f7321b6dc0dda73754691629aa2`) sorts a capture by its ID and ranks a supervisor's members. The two files are copied together.
- `.claude/settings.json` wires the capture hook (one `UserPromptSubmit` command) and `.claude/skills/aget-record-friction/SKILL.md` ships the sorting skill. This template's `.gitignore` does not list `.claude/settings.json` and is unchanged.
- Advanced the template's framework version (`.aget/version.json`, `AGENTS.md`, `README.md`) and migration history from v3.38.0 to v3.39.0.

For framework changes, see the [core v3.39.0 release notes](https://github.com/aget-framework/aget/blob/v3.39.0/release-notes/v3.39.0.md).

All notable changes to template-document-processor-AGET will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.38.0] - 2026-11-30

### Changed
- Updated `scripts/wind_down.py` (sha256 `e8342db21bed9c89ad1f3d76780b46b0b633e8d0cc59ed045790dcbf9b97050d`) to absorb the verified health-check denominator (`checks_total` excluding skipped checks, reported separately as `checks_skipped`), Markdown pending-work serialization, and UTC-offset session start-time handling while retaining the v3.37 health timeout and process-group cleanup.
- Advanced the template's framework identity, manifest, governance headers and migration history from v3.37.1 to v3.38.0.

For framework and migration-kit changes, see the [core v3.38.0 release notes](https://github.com/aget-framework/aget/blob/v3.38.0/release-notes/v3.38.0.md).

## [3.37.1] - 2026-11-04

### Changed
- Advanced the template's framework identity and migration history to v3.37.1. No template content changes: the fix in this patch (the migration kit's release-age default is now 0) is in the core framework's migration kit, which is not part of a template.
- Updated the template's version strings (configuration headers, governance documents, manifest and identity line) to 3.37.1.

## [3.37.0] - 2026-10-17

### Changed
- Wind-down health reports TIMEOUT separately from ERROR; set `AGET_WIND_DOWN_HEALTH_TIMEOUT` to an integer from 1 through 3600 seconds (default 120, with visible fallback for invalid values). TIMEOUT records an incomplete health observation and does not by itself fail session close.
- Tests clear inherited Git repository-location variables, including `GIT_CONFIG`, before collection and stop Git repository discovery at the temporary directory root. Regression tests cover both behaviors.
- Advanced the template's framework identity, canonical-specification reference, README version mentions and migration history to v3.37.0.

This template ships no CI workflow.

For framework changes, see the [core v3.37.0 release notes](https://github.com/aget-framework/aget/blob/v3.37.0/release-notes/v3.37.0.md).

Not in this release: The repaired close-authorization guard deferred from v3.36.0 is deferred again; see the core v3.37.0 release notes.

## [3.36.0] - 2026-10-10 - "Fleet migration kit for supervisors"

### Changed
- Round 2 reconciles the 3.36.0 updated/history dates to 2026-10-10 and replaces private producing-Aget authorship/provenance and internal fleet-upgrade references with public attribution and generic references. Runtime payload behaviour is unchanged.
- From v3.35.1, this template already carries the `scripts/study_topic.py` fix; it is unchanged in v3.36.0.
- The 2026-04-12 migration record under `.aget/evolution/` no longer carries the maintainer's local home path: the backup path it records now starts with `<framework-root>`.
- Version surfaces aligned to framework v3.36.0. The fleet migration kit that v3.36.0 adds lives in the core repository (`scripts/migration_kit/`) and is not a template payload: this template ships no kit files.
- Not in this release: the repaired `scripts/close_authorization_guard.py`. This template still ships the guard at its 3.34.0 version; the repair is deferred to the next release. See `handoffs/CORRECTIONS_v3.35.0.md` rows 4 and 5 in `aget-framework/aget` for what to do until then.

## [3.35.1] - 2026-10-04 - "Weekly train"

### Fixed
- `scripts/study_topic.py`: when the relevance floor suppresses every hit, the zero-result branch reports the suppressed count and `--no-floor` instead of "novel topic".

### Changed
- Advanced the template's framework identity and migration history to v3.35.1.

## [3.35.0] - 2026-09-26 - "Receiver correctness"

### Fixed
- The strict close gate runs: `scripts/close_gate_lifecycle.py` and `specs/AGET_PROJECT_PLAN_SPEC.md` now ship with `scripts/close_gate_check.py`, and `/aget-close-project` passes the phase and disposition the gate requires. It does not yet catch every unfinished-row wording.

### Changed
- `/aget-propose-actions` v1.9.0 with `scripts/propose_actions_handoff_scan.py` and the updated `scripts/propose_actions_classify.py` (outcome gating; on-disk deferral scan; configurable handoff locations) (`scripts/propose_actions_classify.py` is new in this template).

## [3.34.0] - 2026-09-13 - "Evidence that reaches its subject."

### Changed
- Synchronized canonical payload scripts with the v3.34.0 candidate.
- Repaired shipped-skill frontmatter so every SKILL.md carries a strictly-parseable description (C-34-01).

## [3.33.1] - 2026-08-30 - "Receiver-visible integrity"

### Fixed
- Added substantive Skill Routing and Write Scope guidance required by the Tier-1 template contract.
- Advanced framework identity, migration history, canonical references, and README surfaces to v3.33.1.

## [3.33.0] - 2026-08-30

### Changed
- Payload converged with canonical; version surfaces aligned. This bump crosses two releases: v3.32.0 never reached the template tier.

## [3.31.1] - 2026-08-18 - "Receiver-Safe Close Gates"

### Changed
- Version coherence bump to framework v3.31.1. The receiver-safe close-gate correction remains a
  core package and is not propagated into this template by this patch.

---

## [3.31.0] - 2026-08-15 - "Ship What Was Already Built"

### Changed
- Version coherence bump to framework v3.31.0. See the canonical
  [aget CHANGELOG](https://github.com/aget-framework/aget/blob/v3.31.0/CHANGELOG.md)
  for the release contents: five verification instruments promoted to canonical,
  routable skill descriptions, and the accumulated fixes.

---

## [3.30.0] - 2026-08-09 - "Portable Skills, Continuous Cadence"

### Added
- Added a bounded, digest-addressed Agent Skills package with a shipped conformance validator and documented manual cross-client use.

### Changed
- Changed Agent Skills frontmatter to the current specification shape for the packaged subset.

### Documentation
- Documented that hooks, permissions, release gates, and structural enforcement do not travel with the package.

## [3.29.0] - 2026-08-01 - "Repair release truth and reduce principal decision work"

### Added
- Added Codex-native discovery for wake-up, study-topic, and save-state with explicit recovery.
- Added exact Claude Code and Codex CLI control-conformance evidence plus a one-view release decision contract.

### Changed
- Changed study-topic ranking so purpose weighting is effective and recency, searched surfaces, and external omissions are disclosed.

### Fixed
- Fixed distribution evidence so producer, distribution point, received state, and downstream behavior remain independent predicates.

## [3.28.0] - 2026-07-26 - "Make the gates fire"

**Release class**: governance-hardening — inward-facing. Expect changed *gate behaviour*, not new features.

### Changed
- Theme: enforcement that fires without being invoked. The release-gate battery gains a forced firing point at the irreversible act (tag / `push --tags` / `push --follow-tags`), and the Phase 7.1.5 release-quality score must carry a resolvable **independent** verification leg — a producer-run score no longer settles its own gate. Triage freshness becomes a measured SLO whose rollup detects *rollup-without-triage*, so measuring the queue cannot substitute for working it.

### Fixed
- Release metadata dates were never bumped: `version_bump.py` moved version strings but left `codemeta.json:dateModified` and `CITATION.cff:date-released` stale (3.27.0 shipped 07-18 carrying 07-11 dates).
- `study_topic.py` advertised the specification tier in its printed search contract while never searching it — every study reported zero specs (*manufactured absence*, not omission).
- Release-metric issue counts saturated at a page cap and recorded `0` on API failure, making a failed count indistinguishable from zero.
- The contract suite could not pass its own 60s pre-release timeout (528s, with 81% of runtime in three tests that re-ran the whole battery).

### Governance
- Test-requirement traceability: the 80% figure was a never-met pilot aspiration; replaced by a ratified floor at the measured **39%**, rising +5pp per minor release — a bar that blocks regression rather than blocking everything.
- Release-gate scope made explicit: **release-integrity** failures block a tag absolutely; **codebase-quality** debt is reported with a named owner and does not block.

## [3.27.0] - 2026-07-18 - "Finish & Verify"

### Changed
- Theme: the portfolio learns to FINISH (EC tick-state maintained signal CIS-010; CIS-008 Achieve-only re-spec; NASCENT typing backfill; L-doc ID injectivity remediation L1200-L1209 + tombstone registry) and the release learns to VERIFY what it shipped runs (migration Rung-4 behavioral verification + mandatory Behavioral Smoke; 3-axis tag-payload coherence [14 origins x tagged-tree paths x executed-surface]; single Corrections-since-tag surface; DoD ID-axis row-completeness ratchet; public-graph coherence joins computed DoD; verify-before-claim coverage matrix). Also: Transactional Execution doctrine + workspace convention in all template AGENTS.md; universal-skill conformance 14/14 (core + document-processor backfilled); single-slash permission-rule detector; dual-status mask scanner; wind-down double-fire guard; delegated-prompt date contract; Filing_Candidate L-doc marker standard.

## [3.26.0] - 2026-07-11

**Theme**: Signals & Contracts

- `wake_up.py` release-currency signal — session start reports when the local framework version is behind the latest release; silent when current (fail-soft).
- `health_check_ext.py` + `study_topic_ext.py` extension hooks — instance customization without forking Framework_Artifacts.
- `study_topic.py` search contract: surface manifest in output, keyword hygiene, token-boundary matching, ranking floor, `inbox/` surface joined.
- `/aget-close-project`: C-CLOSE-007 (closer mutates scaffold in place) + C-CLOSE-008 (has-it-run gate — executable deliverables need execution evidence pre-COMPLETE).
- Three-state check contract (PASS / FAIL / UNREACHABLE) + terminal-state vocabulary + verify-before-claim coverage matrix (canonical `docs/CONVENTION_*.md`).
- Fixes: `wake_up.py` session-glob case-fold; `check_skill_reliance_manifest.py` archetype-index paths; `close_gate_check.py` independence-WARN restore.

## [3.25.0] - 2026-07-04

**Theme**: Grounded Entities & Trusted Releases

- aget-ask production v1.0.0 (SKILL-045 + spec) — entropy-reducing clarification/followup with altitude filter.
- `study_topic.py`: active-plan detection fixed (case-insensitive, Plan_Status-first — live plans no longer render inactive) + knowledge/+ontology/ search areas.
- `capture_friction.py`: ledger entries carry a value-class (`owed` pending-triage default, CAP-FRIC-006).
- `wake_up.py`/`health_check.py`: reliance self-attestation (R-BND-001-03) + permission-accumulation gate.
- `close_gate_check.py`: closure-substance detection + release-close DoD guard wiring.
- Conformance model: reliance-only (D-1) — canonical-specs reference line added to AGENTS.md; no spec copies shipped.

## [3.22.0] - 2026-06-13

**Theme**: Skill-Support Delivery + Verify-at-Point-of-Use + Hygiene

- Framework version sync to 3.22.0. `/aget-propose-actions` skill updated to **v1.8.0** (Step 3.5 Self-Critique 10-point checklist + Type column; also clears accumulated v1.7.x propagation lag). New framework gates (`deploy_skill.py`, `check_claim_freshness.py`, `check_skill_coherence.py`, `validate_spec_binding.py`) are available in canonical `aget/scripts/` — copy as needed. No breaking changes.

## [3.21.0] - 2026-06-06

**Theme**: Always-On Fleet Operations (governance-scoped)

- Framework version sync to 3.21.0. No template content change (governance scaffolding for unattended operation lands in the canonical framework; see aget/CHANGELOG.md).

## [3.20.3] - 2026-05-31

- C-P3 health-check correctness fix (`check_structural_skill_frontmatter`) propagated to template consumer surface.

## [3.20.2] - 2026-05-31

- Consumer-surface delivery: C-F1/C-P1/C-P3 health & config checks delivered to templates.

## [3.20.0] - 2026-05-30

- Framework version sync to 3.20.0.

## [3.19.0] - 2026-05-23

- Framework version sync to 3.19.0.

## [3.18.0] - 2026-05-16

**Theme**: Aligned with framework v3.18.0 (Substrate Hygiene + Memory-Layer Self-Application; Hybrid A primary + B-tagged streams)

### Changed

- Version bump: 3.17.0 → 3.18.0 (framework alignment)
- `.aget/version.json` `aget_version` updated to 3.18.0

### Framework v3.18.0 Highlights

- `AGET_MEMORY_SURFACE_SPEC v0.2.0` canonical promotion (T1.16 + T2.37) — harness-vs-KB taxonomy formalized
- Verb Registry Currency (T1.9 = prior authoring project) — 37 Active + 4 Reserved verbs + 11 §Hierarchy Decisions pairs
- `/aget-create-initiative` Strict promotion (T2.46) — D71 verb-pair gap closed
- Homepage Fork C Hybrid (T1.12) — L941-L944 cluster closed structurally
- L908 family memory-layer closure (L960 + L963 + L964 graduated)

See [framework v3.18.0 release notes](https://github.com/aget-framework/aget/releases/tag/v3.18.0) for full details + DEFECT-2/4 acknowledgment.

---

## [3.17.0] - 2026-05-09

**Theme**: Aligned with framework v3.17.0 (Theme C3 — Canonical Coherence + Structural Self-Conformance)

### Changed

- Version bump: 3.16.0 → 3.17.0 (framework alignment)
- `AGENTS.md` `@aget-version` updated to 3.17.0
- Inherits framework v3.17.0 deliverables: framework-manager archetype formalization (Q4=A.2 disposition); T2.18 SOP_scope_lock_ceremony LANDED v1.0.0; T2.19 AGET_SKILL_LIFECYCLE_SPEC LANDED v1.0.0 with full V-test authoring; T2.20 AGET_FLEET_UPGRADE_SPEC v0.1 DRAFT; T2.23 AGET_TASK_ROUTING_SPEC v0.1 DRAFT.
- CAP-REL-030 + CAP-REL-031 (post-release CHANGELOG + tag validators) IMPLEMENTED (closes v3.16 sleeping CAPs); CAP-REL-032 + CAP-REL-033 grace-extended to v3.18.0 per Q1=B disposition.

### Compatibility

- **No breaking changes** in v3.17. Existing instances upgrade by version-bump only.
- Optional adoption: `framework-manager` archetype field in `.aget/identity.json`; existing `archetype` values continue to function.

---

## [3.16.0] - 2026-05-02

**Theme**: Aligned with framework v3.16.0 (Framework-Discipline Closure + Wave-1A Spec Contracts + /aget-go Production)

### Changed

- Version bump: 3.15.0 → 3.16.0 (framework alignment)
- `AGENTS.md` `@aget-version` updated to 3.16.0
- No `.claude/skills/` baseline present (template lacks universal-skill deployment per L671 dormant classification; addressed at v3.17 grooming via #1121 lifecycle decision).

### Compatibility

- **No breaking changes** in v3.16. Existing instances upgrade by version-bump only.
- Optional adoption: `**Plan_Status**:` / `**Gate_Status:**` schema in new PROJECT_PLAN files (CAP-PP-003 disambiguation; backward-compatible).

---

## [3.15.0] - 2026-04-25

**Theme**: Aligned with framework v3.15.0 (Two-Level Model Coherence + Security Hardening)

### Changed

- Version bump: 3.14.0 → 3.15.0 (framework alignment)
- `AGENTS.md` `@aget-version` updated to 3.15.0

### Breaking

- **BC-001**: `.aget/version.json` old field names removed (e.g. `agent_name` → `aget_agent_name`). See `aget/docs/BREAKING_CHANGES_v3.15.md`.
- **BC-002**: `--fix` flag removed from `/aget-check-health` (SKILL-003). Use `/aget-enhance-health` instead.

---

## [3.14.0] - 2026-04-18

**Theme**: Aligned with framework v3.14.0 (v3.13 Loop Closure + Scope-Lock Discipline)

### Changed

- Version bump: 3.13.0 → 3.14.0 (framework alignment)
- `AGENTS.md` `@aget-version` updated to 3.14.0

### Notes

Per-template CHANGELOG entries for 3.12.0 and 3.13.0 were not individually maintained; template work in those cycles is captured in `aget-framework/aget/CHANGELOG.md`. Gap flagged for v3.14.x / v3.15 retrospective.

---

## [2.8.0] - 2025-11-02

**Note**: This release introduces dual versioning for specialized templates:
- **Template Version**: v2.8.0 (template-specific features, incremental from v2.7.0)
- **AGET Framework**: v2.7.0 (framework compliance)

See version.json for `template_version` and `aget_version` fields.

### Added
- **Format Preservation Framework**: Prevent L245-type catastrophic failures (100% Track Changes loss)
- **OOXML Verification Module** (`.aget/tools/format_verification/`):
  - `verification_framework.py` - Core verification logic with VerificationResult dataclass
  - `docx_verifier.py` - DOCX-specific OOXML inspection (Track Changes, comments)
  - `checkpoint_manager.py` - Multi-stage checkpoint system for pipeline verification
  - `verification_report.py` - Human-readable reporting (4 report types)
  - Complete API with simple and advanced usage patterns
- **Integration Tests** (15 tests with real DOCX files):
  - Programmatic DOCX creation with Track Changes markup
  - End-to-end L245 failure detection validation
  - Test coverage: Overall 53%, docx_verifier.py 68% (exceeds 60% target)
- **Documentation**:
  - `FORMAT_PRESERVING_DECISION_PROTOCOL.md` - 5-question architecture checklist
  - `FORMAT_PRESERVATION_GUIDE.md` - Simple-first implementation guide (59% Quick Start, 41% Advanced)
  - Integration example: `examples/verify_track_changes_example.py`
- **Test Fixtures**: Real DOCX files for integration testing (test_with_track_changes.docx, test_clean.docx)

### Changed
- **Versioning clarification**: Introduced dual versioning for specialized templates
  - `template_version`: 2.8.0 (template-specific features, incremental from v2.7.0)
  - `aget_version`: 2.7.0 (framework compliance)
  - `template_base`: "worker" (base template)
- README updated with format preservation capabilities and versioning clarification
- Protocol count updated (9 → 10 protocols)
- Contract tests updated to validate template versioning fields

### Fixed
- Integration example now uses test fixture paths (copy-paste ready, dogfooding feedback)

### Technical Details
- **Coverage Improvements**: docx_verifier.py 15% → 68% (+53 pts)
- **Test Suite**: 62 total tests (20 smoke + 10 integration + 15 format verification + 17 unit)
- **API Exports**: 18 functions/classes in format_verification module
- **Lines Added**: ~1,700 lines (verification framework + tests + docs)

### Validation
- **Dogfooding**: 3min 18sec pilot agent creation using Quick Start only
- **L245 Detection**: 100% format loss correctly detected with real DOCX files
- **Multi-Stage Verification**: Pattern 1 (verify after each stage) validated

### Impact
- **L245 Prevention**: Template now prevents catastrophic format loss that cost docx-AGET 10 hours
- **Decision Framework**: 5-question checklist helps agents choose text-only vs format-preserving architecture
- **Post-Release Validation**: v3.0.0 + 3 months user feedback will validate Option C (Hybrid) approach

### Related Learnings
- Based on L245_ooxml_round_trip_verification.md (originated in a private upstream agent; promoted to canonical reference)

---

## [2.7.0] - 2025-10-26

### Added
- Initial template release
- Based on L208: Document Processing Agent Template Pattern
- Core infrastructure (18 source modules):
  - `src/ingestion/` - Queue management, validation, batch processing
  - `src/processing/` - LLM providers, model routing, caching, schema validation
  - `src/output/` - Publishing, version management, rollback
  - `src/security/` - Input sanitization, content filtering, resource limiting
  - `src/pipeline/` - Task decomposition, orchestration, metrics
  - `src/wikitext/` - Wikitext parsing, MediaWiki integration
- Configuration framework (8 YAML files):
  - Document type configuration
  - External system integration
  - Validation rules
  - LLM provider settings
  - Approval gates
  - Model routing strategy
  - Security policy
  - Caching configuration
  - Metrics collection
  - Orchestration settings
- Operational protocols (9 documented):
  - Queue Management Protocol
  - Processing Authorization Protocol
  - Validation Pipeline Protocol
  - Rollback Protocol
  - Security Validation Protocol
  - Task Decomposition Protocol
  - Model Routing Protocol
  - Caching Implementation Protocol
  - Metrics Collection Protocol
- Scripts and tools (15 operational scripts + 2 helper tools)
- Contract tests (30+ tests)
- Wikitext support for GM-RKB format documents
- Example instantiations (PDF processor, Markdown enhancer)

### Analysis
- Analyzed production document processing agents (pattern analysis per L208)
- Extracted 30+ shared protocol elements
- Identified 5 major pattern categories
- Defined 7 customization points

### Impact
- Time savings: 60-70% reduction in new agent setup (3-5 hours → 1-2 hours)
- Consistency: 100% protocol alignment across fleet
- Quality: Pre-tested validation and security boundaries
- Maintenance: Single template to improve, all agents benefit

---

## Template Versioning

Template versions follow AGET framework versions:
- **2.7.0** - Includes portfolio governance, learning discovery, multi-tier routing
- Future updates will align with AGET framework releases

## Source Documentation

- **Learning Document**: L208_document_processing_template_pattern.md
- **Framework**: AGET v2.7.0
- **Standard**: AGENTS.md open-source configuration standard

[2.7.0]: https://github.com/aget-framework/template-document-processor-AGET/releases/tag/v2.7.0
