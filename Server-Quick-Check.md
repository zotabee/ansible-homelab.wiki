# Server quick check

A short check for a freshly delivered dedicated server, before installing anything: enough to spot a wrong configuration, an obviously failing disk, a bad cable or port, or memory errors, and to get disk and network speed figures. Also useful on a running server when something looks wrong. Takes minutes, a bit longer with more disks; YABS alone takes 5 to 15 minutes depending on the disks and the network.

For proof before installing (every value compared with the order, hardware/software RAID details, kernel log and ECC details, optional RAM and CPU load tests, per-disk speed comparison, full surface scan, optional burn-in, final layout check, pass/fail checklist), use the [full acceptance procedure](Server-Full-Acceptance).

- Tested on: Debian 13 (trixie), run as root.
- **Third-party scripts used:** [SICK](https://github.com/Yuri-NagaSaki/SICK) for the hardware and disk health report, and [YABS](https://github.com/masonr/yet-another-bench-script) (Yet Another Bench Script) for disk and network speed. Both are downloaded straight from their GitHub repos; everything else comes from Debian packages.

## Run it

```bash
# -y and noninteractive: no questions, so the whole block can be pasted at once (iperf3's "start as a daemon?" gets its default: No)
apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends smartmontools fio iperf3 ethtool dmidecode pciutils ca-certificates git curl lshw nvme-cli jq lm-sensors

# SICK (third-party script): hardware + disk health report, read-only (about 1 minute)
# --no-install: SICK installs nothing itself (the apt line above has what it uses) · --color: keep colors through tee
git clone --depth 1 https://github.com/Yuri-NagaSaki/SICK /root/sick
bash /root/sick/hardware_info.sh --no-install --no-clear --color | tee /root/sick-report.txt

# the SMART values that matter, per disk (seconds)
for d in /dev/sd? /dev/nvme?n1; do [ -e "$d" ] || continue; echo "== $d"; smartctl -A $d | grep -E 'Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC|Power_On_Hours|Critical Warning|Media and Data|Power On Hours'; smartctl -i $d | grep 'SATA Version'; smartctl -g wcache $d | grep -i 'write cache'; smartctl -l error $d | grep -E 'No Errors Logged|ATA Error Count|Error Information'; done

# kernel log: disk/link errors, link speeds, hardware errors (seconds)
dmesg -T | grep -iE 'ata[0-9]+.*(error|failed|exception|hard resetting|frozen)|i/o error|medium error'
dmesg -T | grep -E 'SATA link up'
dmesg -T | grep -iE 'mce|machine check|hardware error|clock throttled'

# ECC memory error counters (seconds; only meaningful with ECC memory)
apt-get install -y --no-install-recommends rasdaemon && systemctl enable --now rasdaemon
ras-mc-ctl --status; ras-mc-ctl --error-count

# YABS (third-party script): disk speed (fio) + network speed (iperf3), 5 to 15 minutes
# writes ~2 GB of test files in the current directory: run it from a directory on the disk/array to test
# -g: no Geekbench (it uploads results) · -n: no IP lookups · -r: reduced network test (fewer iperf3 servers)
# keep the SSH session open meanwhile; if it drops, delete /srv/yabs-run and run these lines again
mkdir -p /srv/yabs-run && cd /srv/yabs-run
curl -fsSL -o yabs.sh https://raw.githubusercontent.com/masonr/yet-another-bench-script/master/yabs.sh
bash yabs.sh -g -n -r | tee /root/yabs-report.txt
```

Notes:
- `--color` keeps SICK's colors although its output goes through `tee` (without it, SICK turns colors off when it doesn't write straight to a terminal). The saved report then holds color codes: view it with `less -R /root/sick-report.txt` or `cat`, not a text editor.
- SICK's section frames have a fixed width and wider tables stick out of them: that's SICK's layout, not a terminal or locale problem.
- Nothing on this page needs tmux: the longest step, YABS, takes 5 to 15 minutes, and if SSH drops you just run it again. Each block can be pasted whole. (tmux is only used for the multi-hour steps of the [full acceptance procedure](Server-Full-Acceptance).)

Pass:
- CPU, RAM, disks and port speed match the order.
- The SMART counters above are all **0** (except power-on hours), every disk says `No Errors Logged`, runs at its maximum link speed (`current:` in the `SATA Version` line, usually 6.0 Gb/s) and has the same write-cache setting as its siblings.
- The first kernel-log command prints nothing, every `SATA link up` line shows the same top speed, the third command prints nothing.
- ECC: `drivers are loaded` and all `CE`/`UE` counts are 0 (if the drivers aren't loaded, see step 9.1 of the full acceptance).
- The speeds look plausible.

If anything looks off, go through the [full acceptance procedure](Server-Full-Acceptance).

The quick check doesn't scan the whole disk surface. For that, use the long self-test in the [full acceptance procedure](Server-Full-Acceptance) (step 12.2; hours, depending on disk size).

## Cleanup (if you stop here)

Removes what the quick check created and keeps the two reports (`/root/sick-report.txt`, `/root/yabs-report.txt`).

```bash
cd /root && rm -rf /root/sick /srv/yabs-run
```

Optional: remove the test tools. Do this only for tools the quick check installed, not for tools the server already had (on a server in use, something may need them). First check when apt installed each one:

```bash
# earliest date apt installed each tool; "not in apt history" = came with the OS image (or isn't installed): leave it out of the purge
for p in fio iperf3 jq lshw nvme-cli lm-sensors; do d=$(zgrep -h -B4 -E "^Install:.*\b$p:[a-z0-9]+ " /var/log/apt/history.log* | grep '^Start-Date' | sed 's/Start-Date: //' | sort | head -1); echo "$p: ${d:-not in apt history}"; done
```

Purge only the tools whose date is the day you ran the quick check (drop the others from the line). Before answering `Y`, read the `will be REMOVED` list: it must only show these tools and their libraries. Keep smartmontools and rasdaemon for disk and memory monitoring.

```bash
apt-get purge fio iperf3 lshw nvme-cli jq lm-sensors && apt-get autoremove --purge
```

Copy both reports to your PC: they're the server's first health and speed baseline.

If you continue with the [full acceptance procedure](Server-Full-Acceptance), skip this cleanup.
