# Schema versions and migrations

Storage builds its database with numbered, forward-only SQL scripts, and SQLite's
`user_version` records the version a file is at. Opening a `StorageEngine` brings
the file to the latest version before anything else runs. The scripts live in
`src/storage/migrations/`; the runner is `StorageEngine._initialize_schema` in
`db.py` ([ADR-193](adr/foundations.md#adr-193)).

## The scripts

`NNNN_<name>.sql` takes a database from version `NNNN - 1` to `NNNN`. They are
numbered from `0001` with no gap; `load_migrations` refuses a gap, and ignores a
file outside the naming.

| Version | Script | What it changes |
| --- | --- | --- |
| 1 | `0001_initial.sql` | The eleven tables of the run hierarchy and the contract cache. |
| 2 | `0002_finding_explanations_and_fixes.sql` | `analyses.repo_root`; the tables `finding_explanations` and `finding_fixes`. |
| 3 | `0003_finding_fix_applied.sql` | `finding_fixes.applied_at`. |
| 4 | `0004_endpoint_phase_breakdown.sql` | The four phase maps of `run_endpoint_stats`. |
| 5 | `0005_finding_evidence.sql` | The ten evidence columns of `findings`, without `stack_trace`; `run_metrics.findings_refuted`. |
| 6 | `0006_strategy_canonical.sql` | The canonical strategy names; `analyses.examples_per_endpoint`. |
| 7 | `0007_finding_server_logs.sql` | The table `finding_server_logs`. |
| 8 | `0008_finding_fix_build_failure.sql` | `finding_fixes.build_output` and `build_failed_at`. |
| 9 | `0009_finding_notes.sql` | The table `finding_notes`. |
| 10 | `0010_finding_resolutions.sql` | The table `finding_resolutions`. |
| 11 | `0011_strategy_column_and_cut_without_endpoint.sql` | `analyses.strategy_mode` renamed `strategy`; `runs` rebuilt so a `flaky_generation` cut records no endpoint. |
| 12 | `0012_replay_defect_verdicts.sql` | The table `replay_defect_verdicts`; `runs.replay_recorded_defects`. |
| 13 | `0013_finding_replay_request_recorded.sql` | `findings.replay_request_recorded` and `replay_matcher_version`. |
| 14 | `0014_producer_notes.sql` | The table `run_producer_notes`; `inferred_contracts.notes_json`. |
| 15 | `0015_finding_request_origin.sql` | `findings.request_origin`, `seed_case_id` and `seed_case_description`. |
| 16 | `0016_finding_rule_grounds.sql` | `findings.rule_basis` and `rule_grounds`; `findings_llm_suspicions` in `run_metrics` and `run_endpoint_stats`. |
| 17 | `0017_producer_notes_on_grounds.sql` | `run_producer_notes` rebuilt so its `kind` CHECK admits `assumed_over_declared` and `unverified_quote`. |
| 18 | `0018_endpoint_report_and_stateful_replay.sql` | `run_endpoint_stats.requests_shrink`, `contract_usage` and `consumer_values`; `run_metrics.stateful_chains`; `findings.reproducer_steps`. |
| 19 | `0019_finding_observed_request.sql` | `findings.observed_payload` and `observed_headers`. |
| 20 | `0020_endpoint_requests_refused.sql` | `run_endpoint_stats.requests_refused`. |
| 21 | `0021_user_presets.sql` | The table `user_presets`. |
| 22 | `0022_analysis_preset_and_options.sql` | `analyses.preset_json`, `deadline_ms`, `max_cost_usd` and `base_url_override`. |
| 23 | `0023_producer_note_contradicted_by_spec.sql` | `run_producer_notes` rebuilt so its `kind` CHECK admits `contradicted_by_spec`. |
| 24 | `0024_run_identity_sessions.sql` | The table `run_identity_sessions`. |
| 25 | `0025_endpoint_session_ending.sql` | `run_endpoint_stats.session_ending_disposition` and `session_ending_source`. |
| 26 | `0026_producer_note_declared_login_unseeded.sql` | `run_producer_notes` rebuilt so its `kind` CHECK admits `declared_login_unseeded`. |
| 27 | `0027_replay_inconclusive_reason.sql` | `replay_defect_verdicts.inconclusive_reason`. |
| 28 | `0028_producer_note_seed_case_rule.sql` | `run_producer_notes` rebuilt so its `kind` CHECK admits `unresolved_rule` and `contradicted_by_its_rule`. |
| 29 | `0029_finding_resend.sql` | `findings.resend`. |
| 30 | `0030_producer_note_union_refinement.sql` | `run_producer_notes` rebuilt so its `kind` CHECK admits `union_refinement_dropped`. |
| 31 | `0031_finding_untried_reason.sql` | `findings.untried`, with a CHECK in its reasons. |
| 32 | `0032_finding_untried_target_down_again.sql` | `findings.untried` added back, its values carried over, so its CHECK admits `target_down_again`. |
| 33 | `0033_endpoint_tenant_probe_skipped.sql` | `run_endpoint_stats.tenant_probe_skipped`, with a CHECK in its two values. |

The tables and their columns, as the latest version leaves them, are on
[Data model](data-model.md) and [Finding follow-up records](finding-records.md).

## Opening a file

| The file | What opening it does |
| --- | --- |
| No tables yet, or `:memory:` | Runs every script. |
| At an older version | Runs the scripts it is missing. |
| At the latest version | Runs nothing. |
| At a version above the latest | Raises `SchemaTooNewError` (`db_path`, `found_version`, `supported_version`) and leaves the file untouched: the release that wrote it still opens it. |
| A stamp no version matches | Built before versioned migrations from another shape: the file and its `-wal` and `-shm` companions are renamed `<name>.old-<UTC timestamp>` beside it, never deleted, and a fresh database takes its place. `StorageEngine.set_aside_path` says where it went. |

The missing scripts run in one write transaction, with foreign keys off so a
script can rebuild a table, and the version is read again once the write lock is
held, since another process may have migrated the file meanwhile. A foreign-key
check runs before the commit; a failure rolls everything back and leaves the file
at the version it had. `StorageEngine.schema_version` reads the version without
changing anything, and `storage.inspection` reports a file's state (`missing`,
`current`, `older`, `newer`, `unrecognized`) for diagnostics.

Version 1 is stamped with the checksum releases before versioned migrations
wrote, so a file from then opens with its rows and migrates
on, and those releases still open a file at version 1. Any version above it is
stamped with its own number.

## Adding a migration

1. Add `src/storage/migrations/NNNN_<what_it_does>.sql`, the next number. Start it
   with a comment saying what the version changes; a column's meaning goes in a
   comment beside it.
2. Change the record DTOs in `src/storage/models/` to the new shape, one field per
   column in table order.
3. Run the storage suite. `tests/test_schema_parity.py` compares the migrated
   schema with the records; `tests/test_migrations.py` checks that a file at every
   released version reaches the shape of a fresh one, and that no released script
   changed.

**A released script is never edited.** A change of shape is a new script, so a
database built by any earlier release reaches the current shape by running the
scripts it lacks. SQLite cannot alter a CHECK: a script that changes one rebuilds
the table, as `0011` rebuilds `runs`.
