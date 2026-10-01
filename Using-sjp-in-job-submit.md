# Using sjp in job_submit.lua

`sjp.place()` is called from your own `job_submit.lua`, which Slurm runs for every
submission when `slurm.conf` has `JobSubmitPlugins=lua`.

## Loading it

```lua
local ok, sjp = pcall(dofile, "/opt/slurmjobpacker/lua/sjp.lua")
if not ok then
    slurm.log_error("job_submit: cannot load sjp.lua: %s", tostring(sjp))
    sjp = nil
end
```

Load it once, at the top. With `pcall`, a missing or broken `sjp.lua` never breaks
submissions: `sjp` is `nil` and your own rules apply.

## Calling it

Call it where your script chooses a batch job's partition, after your own special
cases (reservations, GPU jobs, interactive jobs, ...):

```lua
function slurm_job_submit(job_desc, part_list, submit_uid)
    -- your own rules first

    if sjp and sjp.place(job_desc, submit_uid) then
        return slurm.SUCCESS
    end

    -- not placed: your fallback, e.g. by memory per CPU
    local cpus = job_desc.min_cpus or 1
    local per_cpu = job_desc.min_mem_per_cpu or (job_desc.min_mem_per_node or 0) / cpus
    job_desc.partition = per_cpu >= 6000 and "fat1,fat2" or "slim1,slim2"
    return slurm.SUCCESS
end
```

`sjp.place()` never rejects a job and never returns an error to the user. It returns
`true` when it placed the job, or `false` and a reason when it left it untouched:

| reason | meaning |
|---|---|
| `"no room"` | no node that could hold the job has room for it right now |
| `"no table"` | `sjpd` is not running, or the disable file exists |
| `"stale"` | `sjpd` has not updated the table or the node data recently |
| `"not batch"` | an interactive job (`salloc`, `srun`) |
| `"gpu"` | the job asks for GPUs |
| `"reservation"` | the job runs in a reservation |
| `"constraint"` | the job asks for node features (`--constraint`) |
| `"multi-node"` | the job asks for more than one node (`-N 2` or more) |
| `"no memory"` | the job asks for all of a node's memory (`--mem=0`) |
| `"error"` | something went wrong; the error is in the `slurmctld` log |

To treat reasons differently:

```lua
local placed, why = sjp.place(job_desc, submit_uid)
if not placed and why == "no room" then
    -- e.g. allow every partition the job fits in
end
```

When it places a job, `sjp.place()` sets `job_desc.partition`, for a pin also
`job_desc.req_nodes`, and `job_desc.admin_comment` if it was empty (see
[[Logs and AdminComment]]).

## Settings

Set these after loading, in `job_submit.lua`:

| setting | default | |
|---|---|---|
| `sjp.config.verbose` | `false` | `true` logs each job's shape and node in detail |
| `sjp.config.table_path` | `/run/sjp/policy.lua` | change only if `[general] state_dir` moved |
| `sjp.config.disable_path` | `/etc/sjp/disable` | change only if `[general] disable_file` moved |

## The example script

If your cluster has no `job_submit.lua`, copy
[`lua/job_submit.lua`](https://github.com/KasperSkytte/slurmjobpacker/blob/main/lua/job_submit.lua)
next to `slurm.conf`. It sends `salloc`/`srun` jobs to an `interactive` partition if
there is one, optionally sends GPU jobs to `GPU_PARTITION`, lets sjp place every other
batch job, and when sjp does not place one, applies `SLIM`/`FAT` by `FAT_ABOVE` MB per
CPU if you set them. The Ansible role can install it (`sjp_job_submit_install: true`).

## Reloading

Slurm reloads `job_submit.lua` itself when the file changes, but not files it loads with
`dofile`. After upgrading sjp, run `scontrol reconfigure` so `slurmctld` loads the new
`sjp.lua`.
