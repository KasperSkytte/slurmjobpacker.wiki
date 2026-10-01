# Upgrading

Releases are tagged `vX.Y.Z`, and the
[changelog](https://github.com/KasperSkytte/slurmjobpacker/blob/main/CHANGELOG.md) lists
what changed in each.

## By hand

```sh
cd /opt/slurmjobpacker
sudo git fetch --tags && sudo git checkout vX.Y.Z
python3 tests/test_policy.py          # should end with ALL PASS
sudo systemctl restart sjpd
scontrol reconfigure                  # so slurmctld loads the new sjp.lua
```

## With the Ansible role

Set `sjp_version: vX.Y.Z` and run your playbook. The role restarts `sjpd` for you, and
runs `scontrol reconfigure` too if `sjp_reconfigure_slurm` is true, which it is by
default when the role also installs `job_submit.lua`.

## Will anything break?

We try hard to keep upgrades painless:

- `sjp.place()` keeps returning the same values, so your `job_submit.lua` doesn't need
  to change.
- If an upgrade removes a setting, it's simply ignored when it's still in your
  `sjp.toml`. New settings start at their defaults. `python3 -m sjp.daemon
  --print-config` shows you the current list.
- Notes in `AdminComment` written by older versions are still understood, so pins made
  before the upgrade are still released properly.
- When `sjpd` restarts, it first puts any lifted QOS caps back.
