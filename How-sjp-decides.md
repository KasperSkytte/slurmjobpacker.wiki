# How sjp decides

## Placeable capacity

sjp measures free space by how much of it typical jobs could actually use. For one node
with `fc` free CPUs and `fm` MB free memory, its **placeable capacity** is

```
phi(fc, fm) = sum over the demand mix of  weight × min(fc, fm / mem_per_cpu)
```

The demand mix (`[policy] demand`) lists how much memory per CPU arriving jobs ask for,
with weights. A node with 100 free CPUs but almost no free memory has little placeable
capacity; so does one with lots of memory but no CPUs. Fit your own mix from accounting
with `python3 -m sjp.fit --since 2026-01-01`.

The cost of putting a job somewhere is the placeable capacity it destroys:
`phi(before) − phi(after)`.

## Partitions: the placement table

Every second, `sjpd` computes a table that the plugin looks jobs up in. Jobs are sorted
into buckets by memory per CPU, CPUs and time limit (`[policy] buckets`). For each
bucket, every partition is scored by the cheapest node in it that has room for that job
shape. The cheapest partition is allowed, and so is every partition within
`tolerance × CPUs` of it (`[policy] tolerance`, default 0.25). If no partition has room,
every partition big enough for the job is allowed.

Slurm then tries the allowed partitions in `PriorityTier` order, as usual.

On an idle cluster, costs differ a lot between partitions, so jobs go where their memory
per CPU fits. On a busy cluster, every partition's cost is close to zero, so everything
big enough is allowed. There is no separate "busy mode".

`sjpd` rewrites the table only when its decisions or the free space change, and at least
every few seconds so it never looks stale to the plugin.

The time limit is part of the bucket key, but does not change partition scores yet.

## In the plugin

When `sjp.place()` is called, it:

1. skips jobs it does not handle (interactive, GPU, reservation, `--constraint`,
   multi-node, `--mem=0`) and returns `false` and a reason;
2. looks the job up in the table, then drops partitions whose largest node is too small
   for the job's real size (the top buckets are open-ended);
3. checks that some node in those partitions has the CPUs and memory free now; if not,
   returns `false, "no room"`;
4. sets the partitions, and the node if it pins the job (below);
5. writes what it did to the job's `AdminComment`, and returns `true`.

The table must be younger than `[cadence] policy_max_age` (300 s) and the node data
younger than `[pin] max_age` (10 s); otherwise it returns `false, "stale"`.

## Node pins

In `enforce` mode, a job that can start at once also gets its node (`--nodelist`):

- Only plain jobs: one node, an explicit memory request, and no array, `--nodelist`,
  `--exclude`, `--constraint`, `--gres`, `--exclusive`, hold, `--begin` in the future,
  or several tasks without `-N 1`. Not when the user is at the per-user CPU cap of their
  QOS, since the job would not start anyway.
- The node is chosen inside the highest-`PriorityTier` partition that has room, because
  that is where Slurm would start it.
- Among those nodes, the ones within `[pin] min_gain` (1 CPU) of the lowest cost are
  equally good by capacity. Of those, the one whose free memory per CPU is closest to
  the job's wins.
- No pin if only one node has room (Slurm would pick it anyway), or if the nodes are
  about equally good: the winner must beat the worst by `min_gain` in capacity, or by
  `min_ratio_gain` (10%) in memory per CPU.

A pinned job that has not started within `[pin] release_after` (60 s) has its pin
removed and its original partitions restored by `sjpd`.

## Time-aware pins

With `[pin] time_aware = true`, the node choice also counts how far the job would
outlast the jobs already on the node:

```
time_cost = max(0, log(job time limit / time until the node's running jobs end))
```

It is 0 when the job ends before the node's jobs do. An empty node counts as busy for a
minute, so jobs prefer to join nodes that already have work, and empty nodes stay free
for big jobs. Long jobs gather on the nodes already running long jobs; nodes running
short jobs empty out together.

End times come from running jobs' time limits. The plugin also remembers its own pins
for 30 s, since `sjpd` reads the queue only every 8 s.

## Long waits

A job sjp placed in a few partitions could wait while another partition would take it.
So in `enforce`, a job sjp placed (it has an `sjp:` mark) that is pending for
*Resources* or *Priority* longer than its budget is widened to every partition that can
hold it:

- 1 h for jobs at or above 6000 MB per CPU (`[starvation] fat_ratio_threshold`), 4 h
  for the rest (`budget_hours`), counted from when the job became eligible;
- each job once; not arrays, GPU jobs, pinned jobs or multi-node jobs.

Jobs your own rules placed are never widened.
