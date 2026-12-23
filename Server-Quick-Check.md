# Server quick check

A short check for a freshly delivered dedicated server, before installing anything: enough to spot a wrong configuration, an obviously failing disk, a bad cable or port, or memory errors, and to get disk and network speed figures. Also useful on a running server when something looks wrong. Takes minutes, a bit longer with more disks; YABS alone takes 10 to 20 minutes depending on the disks and the network.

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
dmesg -T | grep -iE 'mce|machine check|hardware error|clock (is )?throttled'

# ECC memory error counters (seconds; only meaningful with ECC memory)
apt-get install -y --no-install-recommends rasdaemon && systemctl enable --now rasdaemon
ras-mc-ctl --status; ras-mc-ctl --error-count

# YABS (third-party script): disk speed (fio) + network speed (iperf3), 10 to 20 minutes
# writes ~2 GB of test files in the current directory (needs 3 GB free, otherwise it skips the disk test), so it runs in a scratch folder: SCRATCH must sit on the disks/array to test, never inside your data
# (default /var/tmp/acceptance-test, on /; change SCRATCH if your array is mounted elsewhere)
# -g: no Geekbench (it uploads results) · -n: no IP lookups · -w: also save JSON results locally (no upload) · -p: our own iperf3 servers (Europe) instead of YABS's world list
# keep the SSH session open meanwhile; if it drops, delete /var/tmp/acceptance-test/yabs-run and run these lines again from the SCRATCH line
SCRATCH=/var/tmp/acceptance-test
mkdir -p "${SCRATCH:?}/yabs-run" && cd "${SCRATCH:?}/yabs-run"
curl -fsSL -o yabs.sh https://raw.githubusercontent.com/masonr/yet-another-bench-script/master/yabs.sh
# iperf3 servers, one per line: host:ports:operator:location:IPv4 (from github.com/R0GGER/public-iperf3-servers)
EU=(
  'iperf-ams-nl.eranium.net:5201-5210:Eranium:Amsterdam NL (100G):IPv4'
  'speedtest.ams1.nl.leaseweb.net:5201-5210:Leaseweb:Amsterdam NL (10G):IPv4'
  'speedtest.ams2.nl.leaseweb.net:5201-5210:Leaseweb:Amsterdam NL (10G):IPv4'
  'ping-ams1.online.net:5201-5209:Scaleway:Amsterdam NL (10G):IPv4'
  'speedtest.fra1.de.leaseweb.net:5201-5210:Leaseweb:Frankfurt DE (10G):IPv4'
  'fra.speedtest.clouvider.net:5200-5209:Clouvider:Frankfurt DE (10G):IPv4'
  'iperf.online.net:5200-5209:Scaleway:Paris FR (100G):IPv4'
  'ping.online.net:5200-5209:Scaleway:Vitry-sur-Seine FR (100G):IPv4'
  'lil1-rbx.speedtest.network.ovh.net:5201-5210:OVH:Roubaix FR (20G):IPv4'
  'lil2-gra.speedtest.network.ovh.net:5201-5210:OVH:Gravelines FR (4G):IPv4'
  'sxb1-sbg.speedtest.network.ovh.net:5201-5210:OVH:Strasbourg FR (4G):IPv4'
  'par3-cch.speedtest.network.ovh.net:5201-5210:OVH:Paris AZ1 FR (2G):IPv4'
  'par3-ieb.speedtest.network.ovh.net:5201-5210:OVH:Paris AZ2 FR (2G):IPv4'
  'par3-mr9.speedtest.network.ovh.net:5201-5210:OVH:Paris AZ3 FR (2G):IPv4'
  'speedtest.init7.net:5201-5204:Init7:Winterthur CH (20G):IPv4'
  'speedtest.iway.ch:5201-5201:iWay:Zurich CH (10G):IPv4'
  't5.cscs.ch:5201-5203:CSCS:Zurich CH (100G):IPv4'
  'lon.speedtest.clouvider.net:5200-5209:Clouvider:London UK (10G):IPv4'
  'speedtest.lon1.uk.leaseweb.net:5202-5210:Leaseweb:London UK (10G):IPv4'
  'speedtest.lon12.uk.leaseweb.net:5201-5210:Leaseweb:London UK (10G):IPv4'
  'lon1-eri.speedtest.network.ovh.net:5201-5210:OVH:Erith UK (5G):IPv4'
)
bash yabs.sh -g -n -w /root/yabs-report.json -p "$(IFS=,; echo "${EU[*]}")" | tee /root/yabs-report.txt

# Hetzner has no public iperf3 servers, only test files: download speed over one connection, 1 GB per region (seconds each)
for h in fsn1 nbg1 hel1; do printf 'Hetzner %s: ' $h; curl -s -o /dev/null -w '%{speed_download}\n' https://$h-speed.hetzner.com/1GB.bin | awk '{printf "%.2f Gbit/s download\n", $1*8/1e9}'; done | tee -a /root/yabs-report.txt
```

Notes:
- `--color` keeps SICK's colors although its output goes through `tee` (without it, SICK turns colors off when it doesn't write straight to a terminal). The saved report then holds color codes: view it with `less -R /root/sick-report.txt` or `cat`, not a text editor.
- SICK's section frames have a fixed width and wider tables stick out of them: that's SICK's layout, not a terminal or locale problem.
- YABS network servers: public iperf3 servers in NL, DE, FR, CH and UK (every OVH location in France plus London, Leaseweb Europe and Scaleway included; Hetzner gets a download test from its test files in a separate line; OVH lists its servers at proof.ovh.net, and their links are 2 to 20G, so they cap below that). Leaseweb Amsterdam sits in the same provider network as a Leaseweb-hosted server, so it shows what the port itself can do; the others show real routes. They are shared: `busy` or one low result means run it again later. If a server disappears, pick another from the [list](https://github.com/R0GGER/public-iperf3-servers) (needs a port range). For YABS's own world list instead, drop the `EU=(…)` lines and the `-p …` part.

Pass:
- CPU, RAM, disks and port speed match the order.
- The SMART counters above are all **0** (except power-on hours), every disk says `No Errors Logged`, runs at its maximum link speed (`current:` in the `SATA Version` line, usually 6.0 Gb/s) and has the same write-cache setting as its siblings.
- The first kernel-log command prints nothing, every `SATA link up` line shows the same top speed, the third command prints nothing.
- ECC: `drivers are loaded` and all `CE`/`UE` counts are 0 (if the drivers aren't loaded, see step 9.1 of the full acceptance).
- The speeds look plausible.

If anything looks off, go through the [full acceptance procedure](Server-Full-Acceptance).

The quick check doesn't scan the whole disk surface. For that, use the long self-test in the [full acceptance procedure](Server-Full-Acceptance) (step 12.2; hours, depending on disk size).

## Cleanup (if you stop here)

Removes what the quick check created and keeps the reports (`/root/sick-report.txt`, `/root/yabs-report.txt`, `/root/yabs-report.json`).

```bash
cd /root && rm -rf /root/sick /srv/yabs-run "${SCRATCH:?run the SCRATCH line from the YABS part first}/yabs-run"
rmdir "$SCRATCH" 2>/dev/null   # the scratch folder itself, once empty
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

Two leftovers that `apt-get purge` doesn't remove, only if nvme-cli was in the purge line:

```bash
rm -rf /etc/nvme                                                        # hostnqn/hostid written by nvme-cli
getent passwd uuidd >/dev/null && userdel uuidd; getent group uuidd >/dev/null && groupdel uuidd   # system user of uuid-runtime, pulled in with nvme-cli
```

Copy the reports to your PC: they're the server's first health and speed baseline.

If you continue with the [full acceptance procedure](Server-Full-Acceptance), skip this cleanup.
