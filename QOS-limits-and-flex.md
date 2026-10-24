# QOS limits and flex

With `[limits] mode` set (and `enforce`), sjp helps jobs pending **only** on
`QOSMaxCpuPerUserLimit` or `MaxCpuPerAccount` when:

- the job fits one node's free CPUs and memory now, and
- at least `min_idle_share` (25%) of placeable capacity is idle; with `count_pending`, after
  counting the CPUs of jobs waiting for room (*Resources*, *Priority*) as taken.

## mode = "global"

Raises both caps of the job's QOS to `ceiling` (2×), for everyone, for `pulse_seconds` (60 s).

- starts after `hysteresis` (5) consecutive checks, ~75 s;
- ends early below `lower_below` (10%) idle; then `cooldown_seconds` (5 min) at base;
- base caps are read from the QOS before each pulse; manual changes during a pulse are kept;
- base caps are saved in `state_file` during a pulse and restored after a crash or stop.

## mode = "flex"

Moves held jobs to the QOS `flex_qos_name` (`flex`), highest priority first, only as many
as fit now, and as the flex QOS's own per-user and per-account CPU caps still have room for
(unstarted moves count). While those are full, jobs stay in their own QOS; raise them
(`sacctmgr modify qos flex set MaxTRESPU=cpu=...`) and more move within about a minute.

- not started within `flex_revert_after` (60 s), and Slurm has tried it in the flex QOS
  (`LastSchedEval` after the move; at most `[recheck] settle_max`) → moved back; after a restart, all pending
  flex jobs move back;
- moved back, it is tried again after `flex_retry_after` (60 s), once Slurm has seen it back
  in its own QOS, for as long as it is held;
- a job held by a cap that sjp had pinned to wait for room loses that pin at the next
  recheck: it is back in its partitions, so it can go wherever there is room;
- why a held job is not moved (flex QOS full for the user or account, no node with room,
  too little of the cluster idle) is in `sjp.log` as a `job N: held by …` line, logged
  when it changes;
- the move is recorded in `AdminComment` (`;qos=normal>flex`);
- a job sjp pinned to a node may move to any node of sjp's choice; the pin goes with the move;
- each array task on its own; not GPU or multi-node jobs, nor a user's own `--nodelist` with
  `user_nodes = "follow"`.

Setup:

```sh
sacctmgr add qos flex
sacctmgr modify qos flex set MaxTRESPU=cpu=864 MaxTRESPA=cpu=1760   # the extra allowed
sacctmgr -i modify account root set qos+=flex                       # inherited by all
```

Users without access to `flex` are skipped and named in the log; sjp never changes
associations. Give `flex` the same priority and usage factor as your normal QOS if
fair-share should not change.

## Over-cap jobs keep running

In both modes, jobs started over the cap run to completion. To make the extra use
temporary, make `flex` preemptible:

```
# slurm.conf
PreemptType=preempt/qos
PreemptMode=REQUEUE
```

```sh
sacctmgr modify qos normal set preempt=flex
```
