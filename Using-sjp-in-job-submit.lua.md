# Using sjp in job_submit.lua

sjp doesn't replace your `job_submit.lua`; it's a function you call from it. Slurm runs
`job_submit.lua` for every submission, as long as `slurm.conf` has
`JobSubmitPlugins=lua`. You keep all your own rules, and decide where sjp gets a say.

## Loading it

Load the module once, at the top of your script:

```lua
local ok, sjp = pcall(dofile, "/opt/slurmjobpacker/lua/sjp.lua")
if not ok then
    slurm.log_error("job_submit: cannot load sjp.lua: %s", tostring(sjp))
    sjp = nil
end
```

The `pcall` matters: if `sjp.lua` is missing or broken for any reason, submissions keep
working. `sjp` is simply `nil`, and your own rules handle everything.

## Calling it

Call `sjp.place()` at the point where your script would pick a batch job's partition,
after any special cases of your own (reservations, GPU jobs, interactive jobs and so on):

```lua
function slurm_job_submit(job_desc, part_list, submit_uid)
    -- your own rules first

    if sjp and sjp.place(job_desc, submit_uid) then
        return slurm.SUCCESS
    end

    -- sjp didn't place it: your own fallback, for example by memory per CPU
    local cpus = job_desc.min_cpus or 1
    local per_cpu = job_desc.min_mem_per_cpu or (job_desc.min_mem_per_node or 0) / cpus
    job_desc.partition = per_cpu >= 6000 and "fat1,fat2" or "slim1,slim2"
    return slurm.SUCCESS
end
```

`sjp.place()` never rejects a job, and never shows users an error. It returns `true`
when it placed the job. Otherwise it returns `false` and a short reason, and leaves the
job exactly as it was:

| reason | what it means |
|---|---|
| `"no room"` | no node that could hold the job has room for it right now |
| `"no table"` | `sjpd` isn't running, or the disable file exists |
| `"stale"` | `sjpd` hasn't updated its information recently |
| `"not batch"` | an interactive job (`salloc`, `srun`) |
| `"gpu"` | the job asks for GPUs |
| `"reservation"` | the job runs in a reservation |
| `"constraint"` | the job asks for node features (`--constraint`) |
| `"multi-node"` | the job asks for more than one node (`-N 2` or more) |
| `"no memory"` | the job asks for all of a node's memory (`--mem=0`) |
| `"error"` | something went wrong; the details are in the `slurmctld` log |

If you'd like to handle some reasons differently, keep the second value:

```lua
local placed, why = sjp.place(job_desc, submit_uid)
if not placed and why == "no room" then
    -- for example, allow every partition the job fits in
end
```

When sjp does place a job, it sets `job_desc.partition`; for a pinned job also
`job_desc.req_nodes`; and `job_desc.admin_comment` if that was empty (see
[[Logs and AdminComment]]).

## Settings

There are only a few, and you set them in `job_submit.lua` right after loading sjp:

| setting | default | what it does |
|---|---|---|
| `sjp.config.verbose` | `false` | set to `true` to log each job's shape and node in detail |
| `sjp.config.table_path` | `/run/sjp/policy.lua` | only change it if you moved `[general] state_dir` |
| `sjp.config.disable_path` | `/etc/sjp/disable` | only change it if you moved `[general] disable_file` |

## Starting from the example script

If your cluster doesn't have a `job_submit.lua` yet, the repository has one you can copy
next to `slurm.conf`:
[`lua/job_submit.lua`](https://github.com/KasperSkytte/slurmjobpacker/blob/main/lua/job_submit.lua).
It sends `salloc` and `srun` jobs to an `interactive` partition if you have one, can send
GPU jobs to a GPU partition, and lets sjp place every other batch job. If you fill in
`SLIM`, `FAT` and `FAT_ABOVE`, it also applies a simple memory-per-CPU rule whenever sjp
doesn't place a job. The Ansible role can install it for you
(`sjp_job_submit_install: true`).

## After upgrading sjp

Slurm notices when `job_submit.lua` itself changes and reloads it, but it doesn't notice
changes to files it loads with `dofile`. So after upgrading sjp, run
`scontrol reconfigure` to make `slurmctld` load the new `sjp.lua`.
