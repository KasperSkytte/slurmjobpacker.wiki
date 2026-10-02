# Decision making

This page explains how sjp decides where a job should go: first which partitions, then,
for some jobs, which node.

## Measuring free space the way jobs see it

Free space on a node is only useful if a job can actually use it. Ten free CPUs on a
node with no free memory are worth nothing, and neither is a terabyte of free memory on
a node with no free CPUs.

So sjp measures what it calls **placeable capacity**: how many of a node's free CPUs the
jobs that usually run on your cluster could actually use, given the free memory. It
knows what "usual" looks like from the demand mix (`[policy] demand`), a short list of
typical memory-per-CPU requests and how common each one is. For a node with `fc` free
CPUs and `fm` MB of free memory:

```
placeable capacity = sum over the demand mix of  weight × min(fc, fm / memory per CPU)
```

The demand mix that ships with sjp comes from one particular cluster. You can work out
your own from your accounting data with:

```sh
python3 -m sjp.fit --since 2026-01-01
```

When sjp considers putting a job somewhere, it asks how much placeable capacity would be
lost by doing so. The less is lost, the better the fit.

## Reservations

sjp treats a reservation like a job that's planned on its nodes. A reservation can hold
whole nodes, or only some cores on them; `scontrol show reservation` lists those per
node, and sjp counts each core with the node's threads. Memory can't be reserved, so
sjp assumes a reservation takes the node's memory in the same proportion as its CPUs.

- **A reservation that is active now** counts as allocated, so its CPUs and memory
  aren't free for anyone else. CPUs already used by jobs running inside the reservation
  aren't counted twice.
- **A reservation that starts later** only counts against jobs that would still be
  running when it starts, judged by their time limit. A 30-minute job can use a node
  whose reservation starts in two hours; a four-hour job can't. A job without a time
  limit counts as running into every reservation.

Active reservations count everywhere, including when choosing partitions. Upcoming ones
count in the "is there room now" check, in node pins and in moves to the flex QOS, where
the job's own time limit is known. The free space noted in a pinned job's `AdminComment` is what
was left after reservations.

## Choosing partitions

Working this out for every job at submission time would be too slow, so `sjpd` does the
work in advance. Every second it builds a **placement table**. Jobs are grouped by their
memory per CPU, number of CPUs and time limit (`[policy] buckets`), and for each group it
works out which partitions are a good fit right now:

- each partition is scored by its best node that has room for a job of that size;
- the partition that would lose the least placeable capacity is allowed, together with
  any others that come close (within `[policy] tolerance`, 0.25 CPUs per CPU the job
  asks for);
- if no partition has room at all, every partition with a node big enough is allowed.

Slurm then tries the allowed partitions in `PriorityTier` order, as it always does.

A nice side effect is that sjp needs no special "busy mode". On a quiet cluster, the
partitions differ a lot, so jobs end up where their memory per CPU fits. On a busy
cluster, every partition is nearly full and they all score about the same, so every
partition big enough is allowed and Slurm can use whatever frees up first.

`sjpd` only rewrites the table when its decisions or the free space change, and often
enough that it never looks out of date to the plugin. The time limit is already part of
the grouping, but it doesn't change which partitions are chosen yet.

## What happens when a job is submitted

When your `job_submit.lua` calls `sjp.place()`, it:

1. leaves alone any job sjp doesn't handle (interactive, GPU, reservation,
   `--constraint`, multi-node or `--mem=0`), returning `false` and the reason;
2. looks the job up in the placement table, and drops any partition whose biggest node
   is too small for this particular job;
3. checks that at least one node in those partitions has enough CPUs and memory free
   right now. If none does, there's nothing to pack, so it returns `false, "no room"`
   and lets your own rules decide;
4. sets the job's partitions, and its node if it pins it (see below);
5. notes what it did in the job's `AdminComment`, and returns `true`.

If the table is more than 5 minutes old (`[cadence] policy_max_age`), or the node data
more than 10 seconds old (`[pin] max_age`), it returns `false, "stale"` rather than
working from old information.

## Choosing a node

In `enforce` mode, sjp also picks the node for a job that can start right away, by
setting `--nodelist`. We call this a **pin**.

It only does this for straightforward jobs: one node, an explicit memory request, and no
array, `--nodelist`, `--exclude`, `--constraint`, `--gres`, `--exclusive`, hold, future
`--begin`, or several tasks without `-N 1`. It also skips users who are already at the
CPU cap of their QOS, because their job wouldn't start anyway.

The node is picked like this:

1. It looks only at the highest-`PriorityTier` partition that has room, because that's
   where Slurm would start the job.
2. Of the nodes there, those that would lose about the same placeable capacity as the
   best one (within `[pin] min_gain`, 1 CPU) are all good candidates.
3. Of those, the node whose free memory per CPU is closest to what the job asks for wins.

If only one node has room, sjp doesn't bother: Slurm would choose it anyway. And if all
the candidates are about equally good, it leaves the choice to Slurm too. The winner has
to be clearly better than the worst one, by `min_gain` in capacity or by `min_ratio_gain`
(about 10%) in memory per CPU.

A pinned job that hasn't started within a minute (`[pin] release_after`) is set free
again: `sjpd` removes the pin and gives the job back the partitions sjp chose for it.

## Taking time into account

With `[pin] time_aware = true`, sjp also looks at time limits when choosing a node. The
idea is to keep long jobs together and short jobs together. A node running only short
jobs then empties out soon, and as a whole, leaving room for a big job; it doesn't get
stuck with one two-week job in the corner.

So sjp prefers a node whose running jobs end around when the new job would. It only
counts it against a node if the new job would keep that node busy for longer than it
already is:

```
time cost = max(0, log(job's time limit / time until the node's jobs end))
```

An empty node counts as busy for just a minute. That makes jobs prefer to join nodes that
already have work, keeping empty nodes free for jobs that need a whole one.

The end times come from the time limits of running jobs. Since `sjpd` only reads the
queue every 8 seconds, the plugin also remembers the jobs it pinned in the last 30
seconds, so a quick series of submissions still lands sensibly.

## Jobs that wait too long

Giving a job only the best-fitting partitions has a risk: it might wait in one partition
while another could have run it. To avoid that, in `enforce` mode `sjpd` watches the jobs
sjp placed. If one has been pending for *Resources* or *Priority* for longer than its
budget, it's widened to every partition big enough for it:

- the budget is 1 hour for jobs asking 6000 MB per CPU or more, and 4 hours for the rest
  (`[starvation]`), counted from when the job became eligible to run;
- each job is widened only once, and arrays, GPU jobs, pinned jobs and multi-node jobs
  are left alone.

Jobs that your own rules placed are never touched.
