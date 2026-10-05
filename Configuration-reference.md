# Configuration reference

`/etc/sjp/sjp.toml` (or `-c FILE`, `$SJP_CONFIG`). Unset keys take the defaults below;
`python3 -m sjp.daemon --print-config` prints them all. Restart `sjpd` after changes.
Partitions, nodes, `PriorityTier` and QOS caps come from Slurm.

## [general]

| setting | default | |
|---|---|---|
| `mode` | `"observe"` | `observe`: log only. `advise`: + choose partitions. `enforce`: + pins, rechecks, widening, QOS limits |
| `state_dir` | `"/run/sjp"` | `policy.lua`, `status.json` |
| `log_file` | `"/var/log/sjp/decisions.jsonl"` | JSON lines |
| `text_log` | `"/var/log/sjp/sjp.log"` | readable log; `""` = off |
| `disable_file` | `"/etc/sjp/disable"` | present → `sjp.place()` returns `false` |

## [cadence]

| setting | default | |
|---|---|---|
| `score_interval` | `1.0` | s, table updates |
| `node_poll_interval` | `1.0` | s, node reads |
| `queue_poll_interval` | `8.0` | s, queue reads |
| `act_interval` | `15.0` | s, QOS limit checks |
| `policy_max_age` | `300.0` | s, max table age |

## [topology]

| setting | default | |
|---|---|---|
| `batch_partitions` | `[]` | empty = all |
| `exclude_partitions` | `[]` | |
| `exclude_interactive` | `true` | skip partitions named `interactive` |
| `exclude_gpu_nodes` | `true` | skip GPU nodes |

## [policy]

| setting | default | |
|---|---|---|
| `demand` | six `[MB per CPU, weight]` pairs | typical memory per CPU; `python3 -m sjp.fit --since <date>` |
| `demand_median` | `4267` | MB/CPU, log statistic only |
| `tolerance` | `0.25` | extra partitions allowed, CPUs of phi per job CPU |
| `buckets.mem_per_cpu` | `[1024, 2048, 4096, 6144, 8192, 12288, 24576]` | MB/CPU |
| `buckets.cpus` | `[1, 4, 8, 16, 32, 64, 128]` | |
| `buckets.walltime_h` | `[1, 6, 24, 72]` | hours |

See [[Decision making]].

## [pin]

| setting | default | |
|---|---|---|
| `enabled` | `true` | `enforce` only |
| `min_gain` | `1.0` | CPUs of phi counted as equal |
| `min_ratio_gain` | `0.1` | \|log ratio\| difference needed to pin (0.1 ≈ 10%) |
| `release_after` | `60.0` | s before an unstarted pin is removed |
| `max_age` | `10.0` | s, max node data age |
| `time_aware` | `false` | weigh time limits in node choice |

## [starvation]

| setting | default | |
|---|---|---|
| `enabled` | `true` | `enforce` only |
| `budget_hours` | `{fat = 1.0, slim = 4.0}` | max wait for *Resources*/*Priority* |
| `fat_ratio_threshold` | `6000` | MB/CPU |

## [recheck]

| setting | default | |
|---|---|---|
| `interval` | `60` | seconds; `enforce` only; `0` = off |

## [limits]

| setting | default | |
|---|---|---|
| `mode` | `"off"` | `off`, `global`, `flex`: [[QOS limits and flex]] |
| `state_file` | `"/var/lib/sjp/limits.json"` | `global`: base caps during a pulse (crash recovery) |
| `ceiling` | `2.0` | `global`: raised caps × base |
| `min_idle_share` | `0.25` | min idle share of phi to act (was `raise_above`, still accepted) |
| `lower_below` | `0.10` | `global`: end pulse early below |
| `hysteresis` | `5` | `global`: consecutive checks |
| `pulse_seconds` | `60.0` | `global`: s |
| `cooldown_seconds` | `300.0` | s between pulses / moves of one job |
| `flex_qos_name` | `"flex"` | `flex`: target QOS |
| `flex_revert_after` | `60.0` | `flex`: s before an unstarted job moves back |

## Command line

```
python3 -m sjp.daemon [-c FILE] [--mode MODE] [--dry-run] [--state-dir DIR]
                      [--log-file FILE] [--text-log FILE] [--once] [--print-config]
```

`--dry-run` forces `observe`. `--state-dir` also moves the logs unless `--log-file`/
`--text-log` are given. `--once`: one pass to stdout.
