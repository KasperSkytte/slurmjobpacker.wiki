# QOS limits and flex

Many clusters cap how many CPUs one user or account may use at once (`MaxTRESPU`,
`MaxTRESPA` on a QOS), so a few users cannot take the whole cluster. When the cluster is
quiet, those caps leave CPUs idle while jobs wait. With `[limits] mode`, sjp can help
those jobs in `enforce` mode.

## When it acts

Only for pending jobs whose reason is exactly `QOSMaxCpuPerUserLimit` or
`MaxCpuPerAccount`, and only when:

- the job fits on one node's free CPUs and memory right now, and
- at least `raise_above` (25%) of the cluster's placeable capacity is idle. Free CPUs on
  nodes with too little free memory do not count.

Jobs held by other limits (memory, number of jobs, group limits) are not helped.

## mode = "global"

Raises both caps of the job's QOS, for everyone, to `ceiling` (2×) for `pulse_seconds`
(60 s), then puts them back.

- It waits until the conditions held for `hysteresis` (5) checks in a row, about 75 s.
- The pulse ends early if the idle share falls below `lower_below` (10%).
- After a pulse, it waits `cooldown_seconds` (5 min) before the next one.
- The caps are read from the QOS itself, just before each pulse. If you change the
  caps by hand during a pulse, your values are kept.
- While a pulse is on, the base caps are kept in `state_file`, so if `sjpd` dies
  mid-pulse, the next start puts them back. `sjpd` also restores them when it stops.

## mode = "flex"

Moves the held jobs to a QOS of your own (`flex_qos_name`, default `flex`), one by one,
highest priority first, and only as many as fit in the free space now. Jobs moved
earlier that have not started yet still count against that space.

- A moved job that has not started within `flex_revert_after` (60 s) goes back to its
  own QOS. After a restart, `sjpd` moves back every job still pending in the flex QOS.
- A job is not moved again for `cooldown_seconds`.
- The job's own QOS is kept in its `AdminComment` (`;flex=normal`).
- Not for arrays, GPU jobs, pinned jobs or multi-node jobs.

### Setting up the flex QOS

```sh
sacctmgr add qos flex
sacctmgr modify qos flex set MaxTRESPU=cpu=864 MaxTRESPA=cpu=1760   # the extra you allow
sacctmgr -i modify account root set qos+=flex                       # allow it for everyone
```

Adding the QOS to `root` passes it down to the accounts and users below. Check with
`sacctmgr show assoc format=account,user,qos`. Before moving a job, `sjpd` checks that
its user may use the flex QOS under the job's account; if not, the job stays where it is
and the log says so once per user, with the command to fix it. `sjpd` never changes
associations itself. At startup it warns if the flex QOS does not exist.

A job in the flex QOS counts against the flex QOS's caps, not its own QOS's, so the
flex caps are what a user can use on top of the normal ones. Give the flex QOS the same
priority and usage factor as the normal QOS if fair-share should not change.

## Jobs keep running

In both modes, a job started over the cap runs until it ends. A user can stay above the
cap for as long as those jobs run; with long time limits, that can be days.

To make the extra use truly temporary, make the flex QOS preemptible:

```
# slurm.conf
PreemptType=preempt/qos
PreemptMode=REQUEUE
```

```sh
sacctmgr modify qos normal set preempt=flex
```

Flex jobs then use idle nodes, and are requeued when jobs in the normal QOS need the
room. Users' jobs must cope with being requeued.
