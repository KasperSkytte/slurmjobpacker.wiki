# Limitations

sjp deliberately keeps to what it can do well. Here's what it doesn't do, or does only
partly.

- **It only places single-node batch jobs.** sjp sizes each job against one node at a
  time, so jobs that ask for several nodes (`-N 2` or more) are left to your own rules.
  So are interactive jobs, GPU jobs, jobs with node features (`--constraint`) and jobs in
  a reservation. `sjp.place()` returns `false` with the reason, and your `job_submit.lua`
  decides.
- **It only pins plain jobs to a node.** sjp chooses the node only for a job that can
  start right away, on one node, with an explicit memory request. Arrays, jobs with
  `--nodelist`, `--exclude` or `--exclusive`, held jobs, and jobs with several tasks but
  no `-N 1` get their partitions from sjp, and their node from Slurm.
- **"Room" means free CPUs and memory right now.** It doesn't mean the job will be next
  to start: jobs with a higher priority that are already waiting can still go first.
- **Jobs without a memory request count as 512 MB.** sjp can't see what memory Slurm
  will give them by default, so it doesn't pin them either.
- **Time limits are taken at face value.** With `[pin] time_aware`, a job whose user
  asked for far more time than it needs counts as a long job.
- **Jobs started over a CPU cap keep running.** With `[limits] mode`, a job that started
  thanks to sjp runs until it ends; see [[QOS limits and flex]] for how a preemptible
  flex QOS avoids that.
- **One `sjpd` per cluster.** It runs on one controller. On a backup controller,
  `sjp.place()` finds no up-to-date information and returns `false`, so your own rules
  apply there.
- **Upgrades need `scontrol reconfigure`.** `slurmctld` loads `sjp.lua` only once,
  together with your `job_submit.lua`.
