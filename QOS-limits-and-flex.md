# QOS limits and flex

Many clusters limit how many CPUs one user or one account can use at the same time
(`MaxTRESPU` and `MaxTRESPA` on a QOS). That's a sensible way to stop a few people from
filling the whole cluster. The downside shows on quiet days: jobs sit in the queue,
held back by the cap, while plenty of nodes stand idle.

sjp can help with that, if you want it to. Set `[limits] mode` in `sjp.toml`, and run
`sjpd` in `enforce` mode.

## When sjp steps in

Only for jobs that are waiting purely because of a CPU cap, which Slurm shows as the
pending reason `QOSMaxCpuPerUserLimit` or `MaxCpuPerAccount`. And only when:

- the job would fit on one node's free CPUs and memory right now, and
- at least a quarter of the cluster's placeable capacity is idle (`raise_above`). Free
  CPUs on nodes that have run out of memory don't count towards that.

Jobs held back by other limits, such as memory, number of jobs or group limits, are left
as they are.

## mode = "global": lift the caps briefly

sjp doubles both caps of that QOS (`ceiling`), for everyone, for one minute
(`pulse_seconds`), and then puts them back. That's usually long enough for Slurm to start
the waiting jobs.

A few safeguards keep this in check:

- it waits until the conditions above have held for about 75 seconds (`hysteresis`, 5
  checks in a row) before lifting anything;
- it puts the caps back early if the cluster fills up (`lower_below`, 10% idle);
- after each pulse it waits 5 minutes (`cooldown_seconds`) before the next one;
- it reads the caps from the QOS itself, just before each pulse, so if you change them,
  sjp follows. Changes you make during a pulse are kept;
- while a pulse is on, it writes the normal caps to `state_file`, so if `sjpd` crashes
  in the middle, it puts them back when it starts again. It also puts them back when it
  stops.

## mode = "flex": move jobs to a separate QOS

Instead of changing anyone's caps, sjp moves the waiting jobs to a QOS of your own (the
`flex` QOS, or whatever you set as `flex_qos_name`). It moves them one at a time,
highest priority first, and only as many as fit in the free space right now. Jobs it
moved a moment ago that haven't started yet still count, so it never moves more than
can actually start.

- A moved job that hasn't started within a minute (`flex_revert_after`) is moved back
  to its own QOS. If `sjpd` restarts, it moves back every job still waiting in the flex
  QOS.
- A job that was moved isn't moved again for 5 minutes (`cooldown_seconds`).
- The job's own QOS is written in its `AdminComment` (`;flex=normal`), so sjp, and you,
  always know where it came from.
- Arrays, GPU jobs, pinned jobs and multi-node jobs aren't moved.

### Setting up the flex QOS

You create the flex QOS yourself, with the caps you're happy to allow on top of the
normal ones. For example:

```sh
sacctmgr add qos flex
sacctmgr modify qos flex set MaxTRESPU=cpu=864 MaxTRESPA=cpu=1760
sacctmgr -i modify account root set qos+=flex     # let everyone use it
```

Adding it to the `root` account passes it down to every account and user below it. You
can check that it worked with `sacctmgr show assoc format=account,user,qos`.

Before moving a job, sjp checks that its user is allowed to use the flex QOS. If not, it
leaves the job where it is, and writes a line to its log, once per user, with the
command that would allow it. sjp never changes users or accounts itself. When `sjpd`
starts, it also warns you if the flex QOS doesn't exist.

Because a job in the flex QOS counts against the flex QOS's caps rather than its own,
the flex caps are effectively what you allow on top of the normal ones. If fair-share
shouldn't change, give the flex QOS the same priority and usage factor as your normal
QOS.

## Jobs started over the cap keep running

This is worth knowing in both modes: a job that started thanks to sjp runs until it
finishes. So a user can stay above their cap for as long as those jobs run, and with
long time limits that can be days.

If you want the extra use to be truly temporary, you can make the flex QOS preemptible:

```
# in slurm.conf
PreemptType=preempt/qos
PreemptMode=REQUEUE
```

```sh
sacctmgr modify qos normal set preempt=flex
```

Flex jobs then happily use idle nodes, but are requeued as soon as jobs in the normal QOS
need the room. That only suits clusters where users' jobs can cope with being restarted.
