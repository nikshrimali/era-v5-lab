# Code review of teams/08-monitoring

Review of everything in `teams/08-monitoring/` on `main` at `20f47d42` (Sat 5 Dec 2026). That is about 19,500 lines of Python, SQL and dashboard JSON, tests included. Line numbers in this file refer to that commit.

The review has two parts:

1. The whole folder, split into three slices: `alarms/`; `clickhouse/` with `grafana/`; and `metrics_logger/` with `metrics/`, `cost/`, `data_run/`, `health-check/`, `tracker/`, `diagnosis-viewer/` and `jobs/`.
2. The latest change, [#1480](https://github.com/theschoolofai/era-v5-lab/pull/1480) (rollback-aware eval lag and per-attempt loading), checked against its own spec.

Each part checks two things separately, and the findings stay in two lists:

- **Spec.** Does the code do what its README, the team docs and the upstream contracts say it does?
- **Standards.** Does the code follow the repo's written rules, plus a fixed list of code smells?

Findings are marked CONFIRMED when a reviewer read the code path end to end or reproduced it with a test, a script or a ClickHouse query. PLAUSIBLE means the code reads that way but nobody ran it. I re-checked the top findings myself, marked "checked again" below.

Tests at review time, with `--ignore=teams/08-monitoring/alarms/test_alert_injection_murthyap63-a11y.py` (#575):

| Slice | Passed | Skipped |
|---|---|---|
| `alarms/` | 342 | 1 |
| `clickhouse/` and `grafana/` | 130 | 4 |
| `metrics_logger/` and the rest | 346 | 0 |
| whole folder | 818 | 5 |

The suites pass, but most of the bugs below have no test that would catch them.

## Fix first

These are the Spec findings with the largest effect on a live run. Standards findings are not ranked against them.

| # | Finding | Where | Effect |
|---|---|---|---|
| 1 | `node_lost` pages for live nodes | `alarms/r1_rules.py` | false pages to the rota on every healthy multi-node run |
| 2 | `*_agg` rollups grow on every reload | `clickhouse/rollups_v1.sql` | 7,680 rows counted for a run with 240 |
| 3 | a second rollback to an earlier checkpoint is taken for a crash resume | `clickhouse/watch_jsonl.py` | the abandoned branch stays on the charts (part 2) |
| 4 | the eval-lag alarm counts abandoned-branch scores | `alarms/eval_lag.py` | a dead eval watcher can go unreported (part 2) |
| 5 | the cost panel bills nothing for a run logged through `MetricsWriter` | `cost/cost_panel.py` | `steps: 0` for every G5 run |
| 6 | `notify.py --demo` without `--dry-run` sends live pages | `alarms/notify.py` | a fake NaN "stop" reaches the real rota |

## Part 1: the whole folder

### Spec

#### Alarms

1. **`node_lost` sends false pages on healthy multi-node runs.** CONFIRMED, checked again.
   - Spec, `alarms/r1_alarms.md`: "A node is named by its index (NODE_RANK...), never by hostname."
   - Team 7's `emit()` ([events.py:25-34](../../07-infrastructure/common/events.py#L25-L34)) writes `host` and no `node`. [r1_rules.py:168-176](../alarms/r1_rules.py#L168-L176) gives such a line the key `("host", name)`. [r1_rules.py:178-183](../alarms/r1_rules.py#L178-L183) numbers host keys from 0, so they collide with the real node indices.
   - Trace: two hosts send beacons every 60 s with `NODE_RANK` set, and each writes one checkpoint line at t=1000. `check(1660)` pages "node 0" and "node 1", each "no event line for 660 s while 2 other node(s) did". Both nodes are alive, and every later checkpoint line re-arms the page.
   - [tests/test_r1_alarms.py:45-152](../alarms/tests/test_r1_alarms.py#L45-L152) never mixes beacon lines with host-only lines.

2. **The R1 watcher can't be told how often expert load is logged.** CONFIRMED, checked again.
   - Spec, `alarms/README.md`: "a run that logs expert_load every N steps needs --moe-gap N".
   - [r1_rules.py:401](../alarms/r1_rules.py#L401) builds `AlarmMonitor()` with its defaults and has no flag to change them. Team 5 samples expert load every `--expert-load-every` steps.
   - Trace: expert load every 10 steps, one dead expert on every snapshot. Each snapshot resets the streak, so `moe_routing` never fires. The reviewer reproduced 0 hits.
   - `val_regression` and `static_bound` can't be turned on in the R1 watcher either.

3. **Steps missing inside a redo segment are never reported.** CONFIRMED.
   - Spec: "A jump forward (step > last + 1) means rows are missing: page."
   - [continuity_rules.py:59-68](../alarms/continuity_rules.py#L59-L68) keeps `_last` at the newest step seen before the restore.
   - Trace: steps 0 to 690, a restore, then 609, 610 and 620 to 699. The rule emits one `repeated` warn at 609 and no page for the missing 611 to 619.

4. **`notify.py --demo` without `--dry-run` routes the demo alarms through the live senders.** CONFIRMED, checked again.
   - [notify.py:372-395](../alarms/notify.py#L372-L395) builds the router with `dry_run=args.dry_run`. One of the four demo alarms is a fake NaN "stop" page, and it would reach the real Saturday rota and the G8 channel.
   - Every documented use is `--dry-run --demo`. Make `--demo` imply `--dry-run`.

5. **The spike cooldown drops a second, separate incident.** PLAUSIBLE.
   - [notify.py:307-312](../alarms/notify.py#L307-L312) keys the 30-minute cooldown on (run, rule, metric). The spec gives the reason as "spike_score can fire on every row of one incident".
   - Trace: dry run 1's gradient-norm spikes at steps 468 and 505 are about 70 s apart. Only the first would be sent.

6. **A dry run reports "sent 1" for a rota handle with no contact.** PLAUSIBLE. [notify.py:269-279](../alarms/notify.py#L269-L279) never checks `ALARM_CONTACTS` in dry-run mode, so a dry run can't show that the live send would fail with `NotConfigured`.

7. **Docs and code disagree.**
   - The docstring at [alarms.py:8](../alarms/alarms.py#L8) says `ema_z` fires when the z-score "exceeds 2.5". The code default is `None` (off), which matches the README.
   - `alarms_dryrun1.md` says a spike fires at z "> 7.0". The code at [alarms.py:391](../alarms/alarms.py#L391) and the README use `>=`.

8. **Tests that can't fail.** Seven per-person injection tests assert `in_harness_ms >= 0` and `jsonl_flush_to_alert_ms >= 0`, for example [test_alert_injection_raghav.py:157-158](../alarms/test_alert_injection_raghav.py#L157-L158). The other asserts in those tests do the real checking.

These checked out correctly: eval-lag run matching (it filters on `checkpoint_run` by equality); epoch-ms time comparison; non-finite and NumPy value handling in `AlarmMonitor`; the `static_bound` and `indic_share` latches; the `throughput_drop` streak; and the `--once` exit codes.

#### ClickHouse and Grafana

1. **The `*_agg` rollups add a full copy on every reload.** CONFIRMED, checked again on live ClickHouse.
   - Spec, `clickhouse/README.md:62`: "Reloading the same `run_id` is idempotent".
   - `load_jsonl.load_source` runs `ALTER TABLE metrics_raw DELETE` before a reload. The materialized views in [rollups_v1.sql:8-249](../clickhouse/rollups_v1.sql#L8-L249) have already copied the old rows into the `_agg` tables, and that delete never reaches them.
   - For `run_a`: `metrics_raw` holds 240 rows, `metrics_rollup_10` counts 240, and `countMerge(count_state)` on `metrics_rollup_10_agg` counts 7,680.
   - No panel reads the `_agg` tables today. Either drop them or delete from them on reload.

2. **`check_rows.py` fails every node-log file.** CONFIRMED.
   - Spec, README:66: `check_rows` checks "every loaded file" against `ingest_manifest`.
   - [load_node_logs.py:373](../clickhouse/load_node_logs.py#L373) counts the `node_health` rows in the manifest's `metric_rows`. [check_rows.py:105](../clickhouse/check_rows.py#L105) re-parses the file with `load_jsonl.parse_source`, which reads `health_sample_v5.json` as a Team 6 run JSON. That gives 2 rows against the manifest's 11.

3. **A `gpu_sample` line with `step: 0` is stored at its line number.** CONFIRMED, checked again. [load_node_logs.py:284](../clickhouse/load_node_logs.py#L284) reads `int(rec.get("step") or idx)`, so 0 falls through to the line index. Three lines at step 0 land at steps 0, 1 and 2.

4. **The two loaders name `gpu_sample` metrics differently.** CONFIRMED.
   - `load_jsonl.py` ([268-286](../clickhouse/load_jsonl.py#L268-L286)) keeps `gpu_util_pct`, adds `gpu_utilization`, and adds `gpu_memory_used` in bytes.
   - `load_node_logs.py` ([290-302](../clickhouse/load_node_logs.py#L290-L302)) renames `gpu_util_pct` to `gpu_utilization` and never writes `gpu_memory_used`.
   - Panel 26 reads `gpu_memory_used` (grafana/README.md:11), so telemetry loaded through `load_node_logs.py` never shows there.

5. **A telemetry load can delete a run's training metrics.** PLAUSIBLE. [load_node_logs.py:356-360](../clickhouse/load_node_logs.py#L356-L360) deletes `metrics_raw WHERE run_id = X`. Loading node logs with `--run-id v5main`, to line them up with the training curves, would leave only `temp_c` and `gpus_seen` for that run.

6. **`node_health` duplicates on reload.** CONFIRMED by reading. [schema_v1.sql:44-65](../clickhouse/schema_v1.sql#L44-L65) makes it a plain MergeTree. [load_node_logs.py:351](../clickhouse/load_node_logs.py#L351) inserts without a delete. No panel reads it yet.

7. **A pack dropped from a corrected composition load stays on the public panel.** CONFIRMED by reading.
   - `shard_composition` ([shard_composition.sql:20](../clickhouse/shard_composition.sql#L20)) is a ReplacingMergeTree on `(dataset_version, stage, pack_id)`, and the loader never deletes.
   - Load corpus-v1 with 39 packs, then a corrected file with 38. `FINAL` still returns the 39th, and public panel 31 shows it.

8. **`--reconcile` is optional.** CONFIRMED. README:323 says "Always pass the production run's reconciliation summary with `--reconcile`". [adapt_team1_composition.py:74](../clickhouse/adapt_team1_composition.py#L74) accepts `--dataset-version corpus-v1` without it.

9. **A `drop_rate` under 1 is taken as a fraction.** PLAUSIBLE. [load_shard_composition.py:84](../clickhouse/load_shard_composition.py#L84) multiplies any value between 0 and 1 by 100, so `0.5` meant as 0.5% is stored as 50%.

10. **The one-attempt check skips files whose first line has no tags.** PLAUSIBLE.
    - README:177: "A line with another block than the first line stops the watcher."
    - [watch_jsonl.py:316](../clickhouse/watch_jsonl.py#L316) runs the check only when the first line has tags. If later lines carry tags, they load on branch 0 with `attempt` set to `''`.

11. **`replay_latency.py` matches by step where the docstring says line index.** PLAUSIBLE.
    - [replay_latency.py:53](../clickhouse/replay_latency.py#L53) indexes `step_seconds[int(step)]`. A file whose steps don't start at 0 gets wrong pause figures or an `IndexError`.
    - [replay_latency.py:92](../clickhouse/replay_latency.py#L92) selects batches by `run_id` only. A run with two files has overlapping offsets, so a log row can match more than one batch.

12. **Doc drift.** README:94 lists the `gpu_telemetry_1s` metrics without `gpu_temp_c`, which the SQL includes and panel 12 reads.

These checked out correctly: the `metrics_branches` join for runs with no rollback; `run_events` idempotency through its keys and `FINAL`; panel 32's blank-versus-0 logic; panel 28's `argMax` dedup on `eval_mini`; public panels read only allowed tables; and `data_run_v1` uses `FINAL` throughout.

#### Logger, cost, data run, health check, tracker

1. **The cost panel bills nothing for a run logged through `MetricsWriter`.** CONFIRMED, checked again.
   - Spec, `cost/README.md:19-20`: "a run that logs through [MetricsWriter] is billed on the wall clock".
   - `G5_ONLY` in [g5_adapter.py:42-45](../metrics_logger/g5_adapter.py#L42-L45) drops `perf/step_ms`, `train/input_positions` and `train/scored_tokens`. [cost_panel.py:38-40](../cost/cost_panel.py#L38-L40) bills from exactly those fields, so `_steps` skips every row.
   - Trace: 50 dry run 2 rows through `G5Writer`, then `summary()`, returned `steps: 0`.

2. **The cost panel bills replayed time.** CONFIRMED.
   - Spec, docstring at [cost_panel.py:18-20](../cost/cost_panel.py#L18-L20): "the replay's time is not billed".
   - Trace: steps 1 to 100, a replay of 51 to 100, then step 101. The 150 s gap is billed at step 101.
   - #1480 added per-attempt rows, but the cost code ignores `attempt` and the README still says "until per-attempt ingestion". The README also says a stop over 1,800 s counts as nodes not rented, but the formula still bills 1,800 s for it: a 10 h stop bills 1,801 s.

3. **The per-token recorder latches on a level shift.** CONFIRMED.
   - Spec, `docs/per_token_records.md` §5.2: record the trigger step "plus subsequent 10 steps".
   - [per_token_parquet.py:150-162](../metrics_logger/per_token_parquet.py#L150-L162) stops updating the EMA on any 3-sigma hit. If the loss steps down from 3.0 to 2.0 at step 30, every later step records while the EMA stays at 3.016.
   - [Lines 277-279](../metrics_logger/per_token_parquet.py#L277-L279) tag each of those files `INCIDENT_RETAIN=true`, so pruning never removes them.
   - Nothing calls this module yet. The spec's `--record-tokens` hook in Team 5's trainer and the `ingest_manifest` indexing don't exist.

4. **A `warn` ECC check with non-zero errors still admits training.** CONFIRMED.
   - Spec, `health-check/README.md:69`: "Any GPU has uncorrectable ECC > 0" is a fail.
   - [health_check.py:168-174](../health-check/health_check.py#L168-L174) validates the check's status, not its values. Values `[0,0,2,0,...]` with status `warn` give no problems and `admit_training: true`.
   - Collective checks at `warn` skip validation the same way ([line 175](../health-check/health_check.py#L175)), PLAUSIBLE. [Line 249](../health-check/health_check.py#L249) allows admission on `warn` in every mode, while README:48 names only `prolog`.

5. **NumPy integers in `expert_load` are dropped.** CONFIRMED, checked again.
   - The docstring at [metrics_writer.py:116](../metrics_logger/metrics_writer.py#L116) promises "plain Python, NumPy or torch values".
   - `_number` at [metrics_writer.py:182-183](../metrics_logger/metrics_writer.py#L182-L183) accepts only `int` and `float`. For `list(np.array([10,0,5,5]))`, `router_max_vio` is 1.0 but `expert_load_stats` and `expert_load_imbalance` return `None`.

6. **A data-run retry is counted as downloaded before it downloads.** CONFIRMED against Team 2's `stream_v1.py:1297`.
   - A retry carries the old `downloaded` time into a `downloading` state. [load_data_run.py:96](../data_run/load_data_run.py#L96) and [101](../data_run/load_data_run.py#L101) then count `bytes_in` early, and `downloaded_at` lands before `claimed_at`.
   - data_run/README.md:24 says "once its download finished".

7. **`gpu_thermal` reads the wrong GPU under `CUDA_VISIBLE_DEVICES`.** PLAUSIBLE.
   - NVML numbers physical GPUs. With `CUDA_VISIBLE_DEVICES=4,5`, `LOCAL_RANK` 0 reads GPU 0 ([gpu_thermal.py:60](../metrics_logger/gpu_thermal.py#L60)). The docstring says "each rank reads its own GPU".
   - `int("")` also sits outside the `try`, against "It never raises".

8. **`data_docs_seen` is never written.** CONFIRMED. [composition.py:111](../metrics_logger/composition.py#L111) hard-codes `docs` to `None`, though `docs/composition_w5.md:24` lists the metric.

9. **DEAD-node detection is missing.** PLAUSIBLE. `health-check/README.md:110` promises it after 3 missed periodic rows. Nothing in `alarms/` or `grafana/` implements it.

10. **`METRICS` and the metric list disagree.** The docstring at [metrics_writer.py:8](../metrics_logger/metrics_writer.py#L8) says "Only metrics from the metric list". `METRICS` has 18 names that `metric_list_v1.yaml` lacks, among them `router_max_vio`, `tokens_per_byte`, `data_*`, `gpu_temp_c` and `dead_experts_*`.

11. **Smaller items.**
    - [metrics_writer.py:542](../metrics_logger/metrics_writer.py#L542) stores a NaN `gradient_clipping_applied` as 1.
    - [build_tracker.py:159](../tracker/build_tracker.py#L159) shows a merged PR as `closed`: it computes `merged` and never uses it.
    - The spec (§3.1) asks for `FixedSizeList[...,2]`, but `per_token_parquet.py` stores a plain list. Only a code comment explains why.

These checked out correctly: flush plus fsync and append-on-reopen in `MetricsWriter`; validation bpb as nats/(ln 2 × bytes); `tokens_per_byte` counting tokens and bytes by the same mask; the `check_bpb` maths; the health verdict rules; and the data-run status mapping.

### Standards

Sources: the root `README.md` and `.gitignore`, `teams/08-monitoring/README.md`, the README in each folder, `docs/pr-hygiene-examples.md`, `.github/workflows/pr-guard.yml` and `.github/CODEOWNERS`. The repo has no `CONTRIBUTING.md`. Checks that pr-guard already runs are left out.

#### Written rules

1. **Tracked bytecode.** The root `.gitignore` lists `__pycache__/` and `*.py[cod]`. Yet 35 `.pyc` files are tracked across the folder. Every test run rewrites them and dirties the tree. Remove them with `git rm --cached`.
2. **Temp paths.** `docs/pr-hygiene-examples.md` defines the `TEMP_PATH` rule. `EVIDENCE_W5.md:106-107` uses `/tmp/dr2/...` and `alarms_dryrun1.md:76-80` uses `/tmp/live/...`. pr-guard only warns on these. Use `./out/...` as `EVIDENCE_W5.md:20` already does.
3. **Per-person files.** `teams/08-monitoring/README.md:4` says "Do not make personal folders". The folder holds eight `test_alert_injection_<handle>.py`, seven `rotation_<handle>.md` and `core_nikshrimali.md`. They are files, not folders, but they break the same idea. `teams/11-release/records/public_repo_scrub_list.md:324-343` already lists them for cleanup.
4. **First names in docs.** `clickhouse/README.md:125` ("Sandeep's full load") and `alarms_dryrun1.md:69` ("OK'd by Sandeep") use a first name. Use the handle `sandeepkunkunuru`, as the rest of the folder does.

#### House style

G8's writing conventions aren't written down in the repo, so these are low priority:

- Em dashes in [alarms.py:6](../alarms/alarms.py#L6), `alarms_murthyap63_a11y.py:6`, `rotation_murthyap63-a11y.md:1`, the first line of `rollups_v1.sql`, `schema_v1.sql` and `shard_composition.sql`, `schema_v1.sql:68`, `metrics_writer.py:397`, `health_check.py:509`, `metric_list_v0.yaml:79`, `metric_list_v1.yaml:81`, `jobs/2026-11-26-dryrun2-live-monitoring.md:31` and `:40`, and `alarms_dryrun1.md:3`.
- Title-case headings in `clickhouse/README.md` (lines 1, 46, 64, 84, 96), `alarms_dryrun1.md` (1, 8, 22, 42, 51, 60) and `rotation_murthyap63-a11y.md:1`.
- A wrong comment: [metrics_writer.py:590](../metrics_logger/metrics_writer.py#L590) says "store null", but `_clean` stores the strings `"nan"`, `"inf"` and `"-inf"`.

#### Code smells

All judgement calls, largest first.

1. **A stale fork of `alarms.py`.** `alarms_murthyap63_a11y.py` shares 504 of its 639 lines with `alarms.py`.
   - It adds `thermal_temp_c`, `clipping_rate_*` and `update_ratio_bounds`, but lacks every rule added since: moe_gap, val_regression, indic_share, coverage and `NOT_METRICS`.
   - Only `test_alert_injection_murthyap63_a11y.py` imports it, and that is the test #575 already breaks. No watcher runs the thermal or clipping rules.
   - `rotation_murthyap63-a11y.md:22` says "`AlarmMonitor` exposes the telemetry rules", which the real `AlarmMonitor` doesn't.
   - Either port the three rules into `alarms.py` or delete the fork.

2. **Four ClickHouse clients.**
   - [load_jsonl.py:39](../clickhouse/load_jsonl.py#L39) has `ch_Exec`, [load_node_logs.py:39](../clickhouse/load_node_logs.py#L39) has `ch_exec`, and [load_run_events.py:280](../clickhouse/load_run_events.py#L280) and [load_shard_composition.py:138](../clickhouse/load_shard_composition.py#L138) each have a `_ch_post`. The two `_ch_post` copies hard-code `http://127.0.0.1:8123` and ignore `CLICKHOUSE_URL`.
   - The schema-file splitter has four copies too.
   - Copies have already drifted. `_to_nullable_float` in `load_jsonl.py:103` turns "infinity" into NULL and the copy in `load_node_logs.py:90` doesn't. The two `_parse_time` copies return a datetime in one file and a string in the other.
   - One `ch_http.py` module would fix all of this.

3. **Two SQL quoting rules.**
   - [check_rows.py:35](../clickhouse/check_rows.py#L35), [load_jsonl.py:802-803](../clickhouse/load_jsonl.py#L802-L803) and [load_node_logs.py:347-348](../clickhouse/load_node_logs.py#L347-L348) escape only `'`. A value ending in `\` escapes the closing quote.
   - `sql_str` in [watch_jsonl.py:123](../clickhouse/watch_jsonl.py#L123) also escapes backslashes, and `eval_lag.py` uses it.
   - [check_rows.py:254-262](../clickhouse/check_rows.py#L254-L262) puts `test_run_id` into `ALTER ... DELETE` with no escaping at all.
   - ClickHouse HTTP query parameters (`{run:String}`) would remove the question.

4. **Hand-copied lists that must stay in step.**
   - `RULES` in `alarms.py:47` is copied into `ALL_RULES` in `replay_dryrun2_all_alarms.py:52-62`, and partly into `REPEAT_RULES` in `notify.py:59` and the README table.
   - The `METRICS` frozenset in `metrics_writer.py:80-92` copies `metric_list_v1.yaml`.
   - `NOT_METRICS` in `alarms.py` and `skip_keys` in `load_jsonl.py` repeat the 8 attempt tags (part 2).
   - `_FALLBACK_SOURCES` in `load_jsonl.py:124-160` is a 37-line inline copy of Team 6's `h200_v1.json`.

5. **Repeated logic.**
   - Nine `JsonlTail` classes: one in each of the eight injection tests, and a longer one in `r1_rules.py:342`.
   - Three float helpers: `_to_float` (`alarms.py:57`), `_float` (`continuity_rules.py:28`) and `_finite` (`r1_rules.py:84`).
   - Three expert-load layer splitters in `metrics_writer.py` (113-128, 150-176, 186-210), and the same body in `validation_loss` and `validation_bpb` (282-321).
   - The bits-per-byte formula appears in `private_v1.json` (twice), `check_bpb.py:17` and `per_token_parquet.py:190`. `IGNORE_INDEX = -100` is defined twice.
   - Five panel queries are byte-identical between `private_v1.json` and `public_v1.json`.
   - The torn-line JSONL reader appears in `cost_panel.py`, `dryrun2_composition.py` and `load_data_run.py`.

6. **Long functions that change for many reasons.** `AlarmMonitor.step` ([alarms.py:349-630](../alarms/alarms.py#L349-L630)) is 280 lines with eight rule blocks. `_parse_jsonl_content` ([load_jsonl.py:215-437](../clickhouse/load_jsonl.py#L215-L437)) is 220 lines and parses the Team 5, Team 6 and Team 9 formats.

7. **Tests that run twice or not at all.**
   - `alarms/test_alarms.py` copies every test from `alarms/tests/test_alarms.py`, so pytest collects all 65 twice.
   - `health_check.py:355-473` holds 17 checks in `selftest()`, which pytest never collects.
   - The grafana tests have no `conftest.py`, so five files each re-declare `_dash`, `_panels`, `_sql` and `_ch`.

8. **A stub coupled to private methods.** `_StubbedEvalLagMonitor` in [replay_dryrun2_all_alarms.py:65-97](../alarms/replay_dryrun2_all_alarms.py#L65-L97) overrides three private methods of `EvalLagMonitor`. It doesn't override `_rollbacks` or `_scores_since_rollback`, which #1480 added. Those two stay quiet only because the stub's exec returns `""`.

9. **Dead code.** `CONTAINED_XIDS` and `WARN_XIDS` in `health_check.py:40-49` are never read. `continuity_rules.py` runs only from `test_alert_injection_pratik.py`, and no watcher uses it.

10. **Names.**
    - `ch_Exec` is mixed case next to its twin `ch_exec`, and three modules import it under that name.
    - The argparse result is named `a` in five scripts, and `l` appears as a variable in two.
    - `cost_panel.py:48` and `load_data_run.py:68` both define `_time`, returning different things.
    - `composition.py:131` has a parameter named `bytes`, which shadows the builtin.

11. **Smaller style points.**
    - Files are opened and never closed in `review_server.py`, `build_tracker.py` and `health_check.py`.
    - `review_server.py` joins statements with `;`.
    - `dryrun2_composition.py:29` and `load_data_run.py:143` change `sys.path` at run time, the second to reach into Team 2's folder.
    - Folder names mix hyphens (`health-check`) and underscores (`data_run`).

## Part 2: #1480

Post-merge review of [#1480](https://github.com/theschoolofai/era-v5-lab/pull/1480), squash-merged into `main` as `20f47d42`. It covers the PR's three commits (`4aa509cb`, `d705819e`, `5ed623b8`) against their merge-base `2b51a379`: 17 files, 1156 lines added, 34 removed.

The spec is C13 in [#819](https://github.com/theschoolofai/era-v5-lab/pull/819), TSAI's merge conditions on #1480, and Team 8's request quoted in draft [#1479](https://github.com/theschoolofai/era-v5-lab/pull/1479):

- Team 8's request in #1479: "our adapter copies these into every g8 line • the loader keeps both branches instead of dropping the new steps • Grafana shows the abandoned branch behind an on/off switch • the eval-lag alarm ignores scores from the abandoned branch". Also: "Old checkpoints with no IDs fall back to what we do today".
- TSAI on #1480: one field set agreed with #1479; the public dashboard stays off the new view; a note that the ALTER columns stay after a revert; G8 accepts a missing `reason`.

### Spec

#### Missing or partial

1. **Only the watcher keeps both branches.** Spec: "the loader keeps both branches instead of dropping the new steps."
   - `watch_jsonl.py` does this. `load_jsonl.py` only adds the tags to `skip_keys` ([load_jsonl.py:323-324](../clickhouse/load_jsonl.py#L323-L324)). It never writes `attempt`, `branch` or `attempt_id`, and never adds a `run_attempts` row.
   - A rollback file loaded with `load_jsonl.py` lands entirely on branch 0. `metrics_branches` then hides nothing and eval lag sees no rollback.
   - The adapter's docstring still points users at `load_jsonl.py` ([g5_adapter.py:22](../metrics_logger/g5_adapter.py#L22)).
   - Fix: either teach `load_jsonl.py` the branch columns, or make it refuse tagged lines and point to the watcher.

2. **Only two panels have the switch.** Spec: "Grafana shows the abandoned branch behind an on/off switch." Panels 2 and 3 obey it. The rollups, the learning-rate panel and the rest draw both branches. The PR body says so, so this gap is disclosed.

#### Implemented but wrong

1. **A second rollback to an earlier checkpoint is taken for a crash resume.** CONFIRMED, checked again.
   - The adapter sets `rollback_count = len(events)` ([g5_adapter.py:77](../metrics_logger/g5_adapter.py#L77)). The trainer copies `events` from the restored checkpoint's own history ([train_week2.py:1030](../../05-architecture/harness/train_week2.py#L1030)).
   - Trace: the run trains to 1000 and rolls back to 500, which gives count 1. Branch 1 trains to 900. The run then rolls back to 500 again, or to 300. Both restore a branch-0 checkpoint, whose history holds one event, so the count is 1 again.
   - [watch_jsonl.py:293](../clickhouse/watch_jsonl.py#L293) asks whether `count > max(rollback_count)`. 1 > 1 is false, so `new_rollback` is 0.
   - The stored-step filter at [watch_jsonl.py:277](../clickhouse/watch_jsonl.py#L277) then keeps branch 1's steps 501 to 900. The watcher skips the new attempt's steps as repeats and marks nothing abandoned.
   - This is the failure #847 set out to fix. Each rollback event already carries Team 7's `branch` field, so the count could come from that instead of the list length.

2. **The eval-lag alarm can count scores from the abandoned branch.** Spec: "the eval-lag alarm ignores scores from the abandoned branch."
   - **A late score passes.** CONFIRMED. [eval_lag.py:466-468](../alarms/eval_lag.py#L466-L468) keeps any score above the rollback step if it was loaded after the surviving branch trained to that step. If the eval watcher is still working through a branch-0 backlog after the rollback, those scores count. This contradicts the PR's claim that "a late score from the abandoned branch can't pass it."
   - **Only the newest cut applies.** CONFIRMED. With a rollback to 500 and then one to 800, [eval_lag.py:320](../alarms/eval_lag.py#L320) uses only the cut at 800, and [eval_lag.py:463](../alarms/eval_lag.py#L463) keeps branch-0 scores at 501 to 800. Those scores can partly hide an eval watcher that died during branch 1.
   - `eval_mini` already has `checkpoint_branch` ([schema_v1.sql:93](../clickhouse/schema_v1.sql#L93)). If its values match the rollback events' `branch`, filtering on it would be exact. That match is not checked yet.

#### Checked and correct

- A missing `reason` is left off the line and stored as `''`.
- A `reason` that is present but not fresh, resume or rollback raises in both the adapter and the watcher.
- A null `parent_id` is stored as `''`.
- A manifest with no attempt block gives lines with no lineage fields, as before.
- Replayed rows keep their producer's `attempt_id`.
- `public_v1.json` and `data_run_v1.json` do not read `metrics_branches`.
- The revert note on the ALTER columns is in the PR body, which is what TSAI asked for.

#### Not asked for

Four small additions, each disclosed in the PR and each in service of the agreed field set:

- `watch_jsonl --run-id` waits for the file's first line before it starts.
- The watcher stops on a line whose tags differ from the first line's.
- `MetricsWriter` gains `tags` and `line_tags` options.
- `alarms.py` gains `NOT_METRICS`.

### Standards

No hard violations. Every changed path sits in a topic folder, the commits carry no personal data and no co-author trailers, and the new README headings use sentence case.

There is one judgement call on "one task, one PR". #1480 carries two tasks: #847/C13 in `4aa509cb`, and the #1479 attempt lineage in `d705819e` and `5ed623b8`. TSAI asked for the third commit in review and the PR body explains why they ship together. The second commit could still have gone in its own PR.

Code smells, all judgement calls:

1. **Duplicated checks.** The writer and the reader each validate the attempt block on their own.
   - `lineage_tags` in [g5_adapter.py:86-101](../metrics_logger/g5_adapter.py#L86-L101) and in [watch_jsonl.py:172-187](../clickhouse/watch_jsonl.py#L172-L187) run the same checks with different error types.
   - The reason list is the constant `REASONS` at [g5_adapter.py:83](../metrics_logger/g5_adapter.py#L83) and a literal tuple at [watch_jsonl.py:183](../clickhouse/watch_jsonl.py#L183).
   - Both files also define an `attempt_tags` with different arguments and return types.
   - If one side changes and the other doesn't, the writer can emit lines the reader rejects.
2. **One change, four files.** The 8 tag names are typed out by hand in `NOT_METRICS` at [alarms.py:81-82](../alarms/alarms.py#L81-L82), in `skip_keys` at [load_jsonl.py:323-324](../clickhouse/load_jsonl.py#L323-L324), and in the adapter and the watcher. Adding the 5 lineage fields in `d705819e` meant editing all four.
3. **Unnamed tuples.** `self.tags` in the watcher is a bare `(attempt, rollback_count, rollback_step)` tuple, indexed by position at [watch_jsonl.py:383](../clickhouse/watch_jsonl.py#L383). [eval_lag.py:320](../alarms/eval_lag.py#L320) picks the newest rollback with `key=lambda c: c[1]`.
4. **One value, three names.**
   - The manifest's `id` is `written_by` on the g8 line and `attempt_id` in `run_attempts`.
   - In `metrics_raw`, `attempt_id` holds the producer's ID, which on a replayed row is a different attempt from the row's `attempt` column.
   - `branch` in ClickHouse is the same number as `rollback_count` on the line.
5. **Repeated panel JSON.** Panels 2 and 3 in `private_v1.json` repeat the same overrides block and SQL. Grafana JSON can't share overrides, and [test_private_rollback_panels.py:37](../grafana/test_private_rollback_panels.py#L37) checks both panels, so this is acceptable as is.

## Next steps

1. Fix the six "fix first" items, each with a failing test written first. The two #1480 bugs can share one PR. The others touch separate files and can go in separate PRs.
2. Remove the tracked `.pyc` files and delete or port `alarms_murthyap63_a11y.py`. Both are small and stop tests from dirtying the tree.
3. Put one ClickHouse HTTP client with query parameters in `clickhouse/`, and move every loader onto it.
4. Decide what `load_jsonl.py` does with rollback-tagged lines, and whether the `*_agg` rollups stay.
5. Leave the remaining smells for cleanup PRs.
