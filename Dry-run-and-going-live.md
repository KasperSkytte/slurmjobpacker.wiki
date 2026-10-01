# Dry run and going live

## Dry run

As your own user, with no config and no root:

```sh
cd /opt/slurmjobpacker
python3 -m sjp.daemon --dry-run --state-dir ~/sjp-dry
tail -f ~/sjp-dry/sjp.log
```

For each new job, the log shows where Slurm put it, where sjp would have, whether it
would have pinned a node, and why. Changes it would make (pin releases, widening, QOS
limits) are logged with their command and reason, and not run.

A dry run cannot change anything:

- `--dry-run` forces `mode = "observe"`;
- outside `enforce`, `sjpd` refuses to start any command except `scontrol show`,
  `squeue`, `sacctmgr -nP show` and `sacct`, whatever account it runs under;
- the table goes to `policy.dryrun.lua`, not `policy.lua`, so the plugin never reads it.

Summarise a longer run with `python3 -m sjp.report ~/sjp-dry/decisions.jsonl --summary`.

## Going live

1. **Run the service in `observe`** (`/etc/sjp/sjp.toml`, `mode = "observe"`). It writes
   no table, so `sjp.place()` returns `false, "no table"` and your rules apply.
2. **Add `sjp.place()` to your `job_submit.lua`** (see [[Using sjp in job_submit|Using sjp in job submit]]),
   check that `slurm.conf` has `JobSubmitPlugins=lua`, and run `scontrol reconfigure`.
   Nothing changes yet.
3. **Switch to `advise`** and restart `sjpd`. sjp now chooses partitions. Watch the
   `slurmctld` log and `AdminComment` of new jobs.
4. **Switch to `enforce`** and restart `sjpd`. sjp also pins nodes, releases pins that do
   not start, widens long waits, and, if `[limits] mode` is set, acts on QOS caps.

## Backing out

- **At once:** `touch /etc/sjp/disable`. From the next submission `sjp.place()` returns
  `false` and only your rules apply. `sjpd` keeps running and still releases its pins.
- **Stop changing things:** set `mode = "observe"` and restart `sjpd`. Within seconds,
  the plugin finds the node data stale and returns `false`. `sjpd` puts raised QOS caps
  back to base when it stops.
- **Entirely:** remove the `sjp.place()` call from `job_submit.lua`.

Pins on jobs still pending stay until released. To release them by hand:

```sh
for j in $(squeue -h -t PD -o %i); do
  c=$(scontrol show job $j | grep -o 'AdminComment=sjp:pin=[^ ]*') || continue
  from=$(echo "$c" | grep -o 'from=[^;]*'); from=${from#from=}
  scontrol update jobid=$j reqnodelist= && scontrol update jobid=$j partition=$from
done
```
