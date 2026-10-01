# Dry run and going live

## Trying it out first

You can see what sjp would do on your cluster before it changes anything. Run this as
your own user; it needs no root and no config file:

```sh
cd /opt/slurmjobpacker
python3 -m sjp.daemon --dry-run --state-dir ~/sjp-dry
tail -f ~/sjp-dry/sjp.log          # in another terminal
```

For every new job, the log shows where Slurm put it, where sjp would have put it,
whether it would have pinned a node, and why. Any change it would make, like releasing
a pin, widening a job or lifting a QOS cap, is logged with the exact command and the
reason, but never run.

You can trust a dry run not to touch anything, for three separate reasons:

- `--dry-run` always runs in `observe` mode, whatever the config says;
- outside `enforce` mode, `sjpd` refuses to run any command other than `scontrol show`,
  `squeue`, `sacctmgr -nP show` and `sacct`, even under an admin account;
- the placement table goes to `policy.dryrun.lua` instead of `policy.lua`, so the
  plugin never sees it.

After a day or so, `python3 -m sjp.report ~/sjp-dry/decisions.jsonl --summary` gives a
good overview.

## Switching it on, step by step

1. **Run the service in `observe` mode** (`mode = "observe"` in `/etc/sjp/sjp.toml`).
   It doesn't write a table yet, so `sjp.place()` returns `false, "no table"` and your
   own rules keep placing jobs.
2. **Add `sjp.place()` to your `job_submit.lua`** (see
   [[Using sjp in job_submit.lua|Using sjp in job submit.lua]]), make sure `slurm.conf` has
   `JobSubmitPlugins=lua`, and run `scontrol reconfigure`. Still nothing changes.
3. **Switch to `advise`** and restart `sjpd`. sjp now chooses partitions for new jobs.
   Keep an eye on the `slurmctld` log and on new jobs' `AdminComment`.
4. **Switch to `enforce`** and restart `sjpd`. sjp now also pins nodes, releases pins
   that don't start, widens jobs that wait too long, and, if you've set `[limits] mode`,
   helps jobs held by a CPU cap.

## Backing out

- **Right away:** `touch /etc/sjp/disable`. From the next submission, `sjp.place()`
  returns `false` and only your own rules apply. `sjpd` keeps running in the background
  and still tidies up its pins.
- **Calmly:** set `mode = "observe"` and restart `sjpd`. Within seconds the plugin sees
  that its information is no longer being updated and stops placing jobs. When `sjpd`
  stops, it also puts any lifted QOS caps back.
- **Completely:** remove the `sjp.place()` call from your `job_submit.lua`.

Pins on jobs that are still waiting stay until they're released. If you've turned sjp
off and want to release them yourself:

```sh
for j in $(squeue -h -t PD -o %i); do
  c=$(scontrol show job $j | grep -o 'AdminComment=sjp:pin=[^ ]*') || continue
  from=$(echo "$c" | grep -o 'from=[^;]*'); from=${from#from=}
  scontrol update jobid=$j reqnodelist= && scontrol update jobid=$j partition=$from
done
```
