# Upgrading

See the [changelog](https://github.com/KasperSkytte/slurmjobpacker/blob/main/CHANGELOG.md).

```sh
cd /opt/slurmjobpacker
sudo git fetch --tags && sudo git checkout vX.Y.Z
python3 tests/test_policy.py          # ALL PASS
sudo systemctl restart sjpd           # and sjp-viz, if used
scontrol reconfigure                  # loads the new sjp.lua
```

Ansible: set `sjp_version`; the role restarts services and reconfigures if
`sjp_reconfigure_slurm` is true.

Compatible across versions: `sjp.place()` return values, `AdminComment` marks; removed
settings are ignored, renamed ones still accepted (with a warning). `sjpd` restores raised
QOS caps when it stops.
