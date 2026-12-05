# Code review of #1480: rollback-aware eval lag and per-attempt loading

Post-merge review of [#1480](https://github.com/theschoolofai/era-v5-lab/pull/1480), squash-merged into `main` as `20f47d42` on Sat 5 Dec 2026. The review covers the PR's three commits (`4aa509cb`, `d705819e`, `5ed623b8`) against their merge-base `2b51a379`, and only `teams/08-monitoring/` (17 files, 1156 lines added, 34 removed).

It checks two things separately, and the findings stay in two lists:

- Standards: does the code follow this repo's written rules, plus a fixed list of code smells?
- Spec: does the code do what C13 in [#819](https://github.com/theschoolofai/era-v5-lab/pull/819), TSAI's merge conditions on #1480 and Team 8's request quoted in draft [#1479](https://github.com/theschoolofai/era-v5-lab/pull/1479) asked for?

Line numbers refer to `main` at `20f47d42`.

## Summary

| Axis | Findings | Worst |
|---|---|---|
| Standards | 1 judgement call on a written rule, 5 code smells | the attempt-block checks are written twice, once in the writer and once in the reader |
| Spec | 2 partial requirements, 2 wrong implementations | a second rollback to an earlier checkpoint is taken for a crash resume |

Both Spec bugs are in merged code. They need a follow-up PR with failing tests first.

Tests at review time: `PYTHONPATH=teams/08-monitoring uv run pytest teams/08-monitoring/ -q` gives 818 passed, 5 skipped (with the #575 test ignored).

## Standards

Sources: the root `README.md`, `teams/08-monitoring/README.md`, `clickhouse/README.md`, `grafana/README.md`, `docs/pr-hygiene-examples.md`, `.github/workflows/pr-guard.yml` and `.github/CODEOWNERS`. The repo has no `CONTRIBUTING.md`. Checks that pr-guard already runs are left out.

### Written rules

No hard violations. Every changed path sits in a topic folder under `teams/08-monitoring/`. The commits carry no personal data and no co-author trailers, and the new README headings use sentence case.

One judgement call on "one task, one PR". #1480 carries two tasks: #847/C13 in `4aa509cb`, and the #1479 attempt lineage in `d705819e` and `5ed623b8`. TSAI asked for the third commit in review and the PR body explains why they ship together, so this is defensible. The second commit could still have gone in its own PR.

### Code smells

All of these are judgement calls, not rule breaks.

1. **Duplicated checks.** The writer and the reader each validate the attempt block on their own:
   - `lineage_tags` in [g5_adapter.py:86-101](../metrics_logger/g5_adapter.py#L86-L101) and in [watch_jsonl.py:172-187](../clickhouse/watch_jsonl.py#L172-L187) run the same checks with different error types.
   - The reason list is the constant `REASONS` at [g5_adapter.py:83](../metrics_logger/g5_adapter.py#L83) and a literal tuple at [watch_jsonl.py:183](../clickhouse/watch_jsonl.py#L183).
   - The "non-negative int, not bool" check appears four times across the two files.
   - Both files also define an `attempt_tags` ([g5_adapter.py:61](../metrics_logger/g5_adapter.py#L61), [watch_jsonl.py:156](../clickhouse/watch_jsonl.py#L156)) with different arguments and return types.

   If one side changes and the other doesn't, the writer can emit lines the reader rejects. One shared validator would stop that.

2. **One change, four files.** The 8 tag names are typed out by hand in `NOT_METRICS` at [alarms.py:81-82](../alarms/alarms.py#L81-L82), in `skip_keys` at [load_jsonl.py:323-324](../clickhouse/load_jsonl.py#L323-L324), and again in the adapter and the watcher. Adding the 5 lineage fields in `d705819e` meant editing all four. One shared constant would make the next field a one-line change.

3. **Unnamed tuples.** `self.tags` in the watcher is a bare `(attempt, rollback_count, rollback_step)` tuple, indexed by position at [watch_jsonl.py:383](../clickhouse/watch_jsonl.py#L383). [eval_lag.py:320](../alarms/eval_lag.py#L320) picks the newest rollback with `key=lambda c: c[1]` on a `(step, count)` pair. A `NamedTuple` would name the fields.

4. **One value, three names.** The manifest's `id` is `written_by` on the g8 line and `attempt_id` in `run_attempts`. In `metrics_raw`, `attempt_id` holds the producer's ID, which on a replayed row is a different attempt from the row's `attempt` column. `branch` in ClickHouse is the same number as `rollback_count` on the line. A reader has to open the READMEs to keep these apart.

5. **Repeated panel JSON.** Panels 2 and 3 in `grafana/private_v1.json` repeat the same overrides block and SQL. Grafana JSON has no way to share overrides, and [test_private_rollback_panels.py:37](../grafana/test_private_rollback_panels.py#L37) checks both panels, so this one is acceptable as is.

## Spec

Requirements, quoted from the spec sources:

- Team 8's request in #1479: "our adapter copies these into every g8 line • the loader keeps both branches instead of dropping the new steps • Grafana shows the abandoned branch behind an on/off switch • the eval-lag alarm ignores scores from the abandoned branch". Also: "Old checkpoints with no IDs fall back to what we do today".
- TSAI on #1480: one field set agreed with #1479; the public dashboard stays off the new view; a note that the ALTER columns stay after a revert; G8 accepts a missing `reason`.

### Missing or partial

1. **Only the watcher keeps both branches.** Spec: "the loader keeps both branches instead of dropping the new steps."
   - `watch_jsonl.py` does this. `load_jsonl.py` only adds the tags to `skip_keys` ([load_jsonl.py:323-324](../clickhouse/load_jsonl.py#L323-L324)). It never writes `attempt`, `branch` or `attempt_id`, and never adds a `run_attempts` row.
   - A rollback file loaded with `load_jsonl.py` lands entirely on branch 0. `metrics_branches` then hides nothing and eval lag sees no rollback.
   - The adapter's docstring still points users at `load_jsonl.py` ([g5_adapter.py:22](../metrics_logger/g5_adapter.py#L22)).
   - Fix: either teach `load_jsonl.py` the branch columns, or make it refuse tagged lines and point to the watcher.

2. **Only two panels have the switch.** Spec: "Grafana shows the abandoned branch behind an on/off switch." Panels 2 and 3 obey it. The rollups, the learning-rate panel and the rest draw both branches. The PR body says so, so this gap is disclosed.

### Implemented but wrong

1. **A second rollback to an earlier checkpoint is taken for a crash resume.**
   - The adapter sets `rollback_count = len(events)` ([g5_adapter.py:77](../metrics_logger/g5_adapter.py#L77)). The trainer copies `events` from the restored checkpoint's own history ([train_week2.py:1030](../../05-architecture/harness/train_week2.py#L1030)).
   - Trace: the run trains to 1000 and rolls back to 500, which gives count 1. Branch 1 trains to 900. The run then rolls back to 500 again, or to 300. Both restore a branch-0 checkpoint, whose history holds one event, so the count is 1 again.
   - [watch_jsonl.py:293](../clickhouse/watch_jsonl.py#L293) asks whether `count > max(rollback_count)`. 1 > 1 is false, so `new_rollback` is 0.
   - The stored-step filter at [watch_jsonl.py:277](../clickhouse/watch_jsonl.py#L277) then keeps branch 1's steps 501 to 900. The watcher skips the new attempt's steps as repeats and marks nothing abandoned.
   - This is the failure #847 set out to fix. Each rollback event already carries Team 7's `branch` field, so the count could come from that instead of the list length.

2. **The eval-lag alarm can count scores from the abandoned branch.** Spec: "the eval-lag alarm ignores scores from the abandoned branch."
   - A late score passes. [eval_lag.py:466-468](../alarms/eval_lag.py#L466-L468) keeps any score above the rollback step if it was loaded after the surviving branch trained to that step. If the eval watcher is still working through a branch-0 backlog after the rollback, those scores count. This contradicts the PR's claim that "a late score from the abandoned branch can't pass it."
   - Only the newest cut applies. With a rollback to 500 and then one to 800, [eval_lag.py:320](../alarms/eval_lag.py#L320) uses only the cut at 800, and [eval_lag.py:463](../alarms/eval_lag.py#L463) keeps branch-0 scores at 501 to 800. Those scores can partly hide an eval watcher that died during branch 1.
   - `eval_mini` already has `checkpoint_branch` ([schema_v1.sql:93](../clickhouse/schema_v1.sql#L93)). If its values match the rollback events' `branch`, filtering on it would be exact. That match is not checked yet.

### Checked and correct

- A missing `reason` is left off the line and stored as `''`.
- A `reason` that is present but not fresh, resume or rollback raises in both the adapter and the watcher.
- A null `parent_id` is stored as `''`.
- A manifest with no attempt block gives lines with no lineage fields, as before.
- Replayed rows keep their producer's `attempt_id`.
- `public_v1.json` and `data_run_v1.json` do not read `metrics_branches`.
- The revert note on the ALTER columns is in the PR body, which is what TSAI asked for.

### Not asked for

Four small additions, each one disclosed in the PR and each one in service of the agreed field set:

- `watch_jsonl --run-id` waits for the file's first line before it starts.
- The watcher stops on a line whose tags differ from the first line's.
- `MetricsWriter` gains `tags` and `line_tags` options.
- `alarms.py` gains `NOT_METRICS`.

## Next steps

1. Write failing tests for the two Spec bugs: a second rollback to a branch-0 checkpoint, and a late branch-0 eval score after a rollback.
2. Fix both in one follow-up PR on `teams/08-monitoring/`.
3. Decide what `load_jsonl.py` does with tagged lines.
4. The Standards smells can wait for a cleanup PR. Start with the shared validator and the shared tag-name constant.
