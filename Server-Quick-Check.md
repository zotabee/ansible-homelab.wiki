# Server quick check

A short check for a freshly delivered dedicated server, before installing anything: enough to spot a wrong configuration or an obviously failing disk, and to get disk and network speed figures. Takes minutes, a bit longer with more disks; YABS alone takes 5 to 15 minutes depending on the disks and the network.

For proof before installing (every value compared with the order, hardware/software RAID details, per-disk speed comparison, full surface scan, optional burn-in, pass/fail checklist), use the [full acceptance procedure](Server-Full-Acceptance).

- Tested on: Debian 13 (trixie), run as root.
- **Third-party scripts used:** [SICK](https://github.com/Yuri-NagaSaki/SICK) for the hardware and disk health report, and [YABS](https://github.com/masonr/yet-another-bench-script) (Yet Another Bench Script) for disk and network speed. Both are downloaded straight from their GitHub repos; everything else comes from Debian packages.

## Run it

```bash
apt-get update && apt-get install --no-install-recommends smartmontools fio iperf3 ethtool dmidecode pciutils git curl tmux lshw nvme-cli jq lm-sensors
tmux new -s accept

# hardware + disk health report (about 1 minute)
git clone --depth 1 https://github.com/Yuri-NagaSaki/SICK /root/sick
bash /root/sick/hardware_info.sh --no-install --no-clear | tee /root/sick-report.txt

# the SMART values that matter, per disk (seconds)
for d in /dev/sd? /dev/nvme?n1; do [ -e "$d" ] || continue; echo "== $d"; smartctl -A $d | grep -E 'Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC|Power_On_Hours|Critical Warning|Media and Data|Power On Hours'; done

# disk and network speed (5 to 15 minutes), from a directory on the disk/array to test
mkdir -p /srv/yabs-run && cd /srv/yabs-run
curl -fsSL -o yabs.sh https://raw.githubusercontent.com/masonr/yet-another-bench-script/master/yabs.sh
bash yabs.sh -g -n -r | tee /root/yabs-report.txt
```

Pass: CPU, RAM, disks and port speed match the order, the counters above are all **0** (except power-on hours), and the speeds look plausible. If anything looks off, go through the [full acceptance procedure](Server-Full-Acceptance).

The quick check doesn't scan the whole disk surface. For that, use the long self-test in the [full acceptance procedure](Server-Full-Acceptance) (step 10.2; hours, depending on disk size).

## Cleanup (if you stop here)

Removes what the quick check created and keeps the two reports (`/root/sick-report.txt`, `/root/yabs-report.txt`).

```bash
cd /root && rm -rf /root/sick /srv/yabs-run
# optional: remove test tools you don't need anymore. Check first that they weren't already
# installed before (grep the date in /var/log/apt/history.log). Keep smartmontools for disk monitoring.
apt-get purge fio iperf3 lshw nvme-cli jq lm-sensors && apt-get autoremove --purge
```

Copy both reports to your PC: they're the server's first health and speed baseline.

If you continue with the [full acceptance procedure](Server-Full-Acceptance), skip this cleanup.
