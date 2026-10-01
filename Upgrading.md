# Upgrading

Releases are tagged `vX.Y.Z`; see the
[changelog](https://github.com/KasperSkytte/slurmjobpacker/blob/main/CHANGELOG.md).

## By hand

```sh
cd /opt/slurmjobpacker
sudo git fetch --tags && sudo git checkout vX.Y.Z
python3 tests/test_policy.py          # ends in ALL PASS
sudo systemctl restart sjpd
scontrol reconfigure                  # slurmctld loads the new sjp.lua
```

## With the Ansible role

Set `sjp_version: vX.Y.Z` and run the playbook. The role restarts `sjpd`, and runs
`scontrol reconfigure` if `sjp_reconfigure_slurm` is true (the default when it also
installs `job_submit.lua`).

## Compatibility

- `sjp.place()` keeps its return values, so your `job_submit.lua` needs no change.
- Settings an upgrade removed are ignored if they are still in `sjp.toml`; new ones take
  their defaults. Compare with `python3 -m sjp.daemon --print-config`.
- Marks in `AdminComment` from older versions are still read, so pins made before the
  upgrade are still released.
- Restarting `sjpd` puts any raised QOS caps back to base first.
