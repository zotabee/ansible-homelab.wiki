# Server full acceptance

Full checks for a **freshly delivered dedicated server, before installing anything**. The goal is to catch a wrong configuration, a weak or dying disk, a bad cable or port, faulty memory, a degraded RAID array or a slow network card while there is still no data at risk, and while the provider can still swap the hardware easily.

**Start with the [server quick check](Server-Quick-Check)** (minutes). This page is for when you want proof before installing, or when the quick check showed something odd. The same checks are also worth repeating on a running server when something looks wrong (freezes, read-only filesystem, slow disks).

Everything here uses Debian packages plus two third-party scripts fetched directly from GitHub: [SICK](https://github.com/Yuri-NagaSaki/SICK) for the hardware and disk health report, and [YABS](https://github.com/masonr/yet-another-bench-script) (Yet Another Bench Script) for disk and network speed. Nothing is uploaded anywhere.

- Tested on: Debian 13 (trixie), run as root.

## How long it takes

Most steps take minutes. A few steps take hours or days, and their duration depends on **disk size, disk type and RAM size**, not on the server.

### By category

| Category | Steps | Time |
|---|---|---|
| **Checks** | Inventory, disk controller, SMART, software RAID, network card, kernel log, ECC counters, per-disk read speed, verdict | Minutes (a bit more per extra disk) |
| **CPU load test** (optional) | stress-ng (step 9.3) | 30 min |
| **RAM test** (optional) | memtester (step 9.2) | Grows with RAM size, see step 9.2 |
| **Benchmark** | YABS + sequential fio (step 14) | 10 to 20 min (YABS, depends on the disks and the network) + about 1 min (fio) |
| **Surface scan** | SMART long self-test (step 12.2) | Hours: **1 pass** over each disk, see below |
| **Burn-in** (optional, destructive) | badblocks or fio write + verify (step 11) | Hours to days: **2 passes per pattern**, see below |

### Estimating the long disk steps

- **Rule of thumb:** a hard disk reads or writes about **1 TB per 1.5 hours** (around 180 MB/s averaged over the whole surface: faster at the start of the disk, slower at the end). SATA SSDs are about 3 times faster, NVMe 10 times or more.
- **Long self-test** = 1 read pass. **Burn-in** = 1 write pass + 1 read pass per pattern (1 pattern with badblocks `-t random` or fio verify, 4 patterns with badblocks' default).
- **Disks run in parallel**, so 4 disks take about as long as 1.
- **Your disk's own estimate** for the long self-test (the most accurate figure):
  ```bash
  smartctl -c /dev/sda | grep -A1 'Extended self-test'
  ```

| Disk size | Long self-test | Burn-in, 1 pattern | Burn-in, 4 patterns |
|---|---|---|---|
| 2 TB HDD | ~3 h | ~6 h | ~1 day |
| 4 TB HDD | ~6 h | ~12 h | ~2 days |
| 8 TB HDD | ~12 h | ~1 day | ~4 days |
| 16 TB HDD | ~24 h | ~2 days | ~8 days |
| SSD / NVMe, up to 4 TB | minutes to ~1 h | ~1 to 5 h | ~4 to 20 h |

Older or slower disks (5400 rpm, SMR) take longer; treat these as minimums.

## Contents

1. [Before you start](#1-before-you-start)
2. [Install the tools](#2-install-the-tools)
3. [Inventory: is it what you ordered?](#3-inventory-is-it-what-you-ordered)
4. [Disk controller: plain disks or hardware RAID?](#4-disk-controller-plain-disks-or-hardware-raid)
5. [Disk health baseline (SMART)](#5-disk-health-baseline-smart)
6. [Software RAID state](#6-software-raid-state)
7. [Network card](#7-network-card)
8. [Kernel log: disk, link and hardware errors](#8-kernel-log-disk-link-and-hardware-errors)
9. [Memory and CPU](#9-memory-and-cpu)
10. [Read speed per disk (non-destructive)](#10-read-speed-per-disk-non-destructive)
11. [Burn-in write test (OPTIONAL, DESTRUCTIVE, hours to days)](#11-burn-in-write-test-optional-destructive-hours-to-days)
12. [SMART after burn-in, then long self-test](#12-smart-after-burn-in-then-long-self-test)
13. [Final layout check (after the OS install)](#13-final-layout-check-after-the-os-install)
14. [Benchmark the final array (YABS)](#14-benchmark-the-final-array-yabs)
15. [Verdict checklist](#15-verdict-checklist)
16. [Keep disk monitoring on (smartd)](#16-keep-disk-monitoring-on-smartd)
17. [Cleanup](#17-cleanup)
18. [Appendix: running the checks from a rescue system](#18-appendix-running-the-checks-from-a-rescue-system)

---

## 1. Before you start

- **The long steps run inside tmux.** memtester, stress-ng and the burn-in take from half an hour to days. If the SSH session drops outside tmux, the test stops and can leave large temp files behind. Their blocks start tmux themselves on their last line, so each block can still be pasted whole; reattach later with `tmux attach -t <name>` (the name is in the block). Everything else, YABS included (10 to 20 minutes), runs without tmux: if SSH drops, run it again.
  ```bash
  apt-get install -y --no-install-recommends tmux
  ```
  In tmux, scroll with `Ctrl+b` then `[` (PgUp/PgDn, `q` to leave).
- **Keep every output.** Create one folder per server and save each result there. It's your evidence if you need to ask the provider for a disk swap.
  ```bash
  R=/root/acceptance/$(hostname)-$(date +%F); mkdir -p "$R"; cd "$R"
  SCRATCH=/var/tmp/acceptance-test                # scratch folder for the speed tests (steps 14, 17): on the disks/array to test, never inside your data
  ```
  (`R` and `SCRATCH` are lost when the shell closes; run both lines again in a new shell.)
- **Write down the order:** CPU model, RAM size, number and size of disks, port speed. You'll compare against it in step 3.
- **Know where the OS lives.** Most providers install the OS on one of the disks or on an array over all of them. The destructive test in step 11 is only possible on disks that don't hold the OS. If the OS sits on every disk, run the burn-in from the provider's rescue system and reinstall afterwards: see the [appendix](#18-appendix-running-the-checks-from-a-rescue-system).
- **Suggested order when you plan a reinstall anyway** (for example to choose your own partitions or filesystem): steps 2 to 10 on the delivered OS, then steps 11 and 12 from the rescue system, then the reinstall, then steps 13 to 16 on the final layout.

## 2. Install the tools

```bash
apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends smartmontools fio iperf3 ethtool dmidecode pciutils ca-certificates git curl lshw nvme-cli jq lm-sensors
# only if the disks use (or will use) Linux software RAID:
apt-get install -y --no-install-recommends mdadm
# for step 9 (memory and CPU):
apt-get install -y --no-install-recommends rasdaemon memtester stress-ng
```

`-y` and `DEBIAN_FRONTEND=noninteractive` mean apt asks nothing, so the block can be pasted whole. iperf3's question (start it as a daemon?) then gets its default answer, **No**: nothing runs in the background.

| Package | What it's for |
|---|---|
| smartmontools | `smartctl` reads disk health and runs self-tests. Also installs `smartd`, a service that watches the disks (see step 16). |
| fio | Disk benchmark and burn-in tool. Used by steps 10, 11 and by YABS. |
| iperf3 | Network speed test, used by YABS. Nothing runs in the background. |
| ethtool | Network card details: link speed, duplex, error counters. |
| dmidecode | Reads the board, BIOS and per-slot RAM details. |
| pciutils | `lspci`: lists the disk controller and network card. |
| ca-certificates, git, curl | To fetch the SICK and YABS scripts from GitHub over HTTPS. `ca-certificates` is listed on its own because `--no-install-recommends` would leave it out, and without it the downloads fail with an SSL certificate error. |
| lshw, nvme-cli, jq, lm-sensors | Used by SICK: hardware list, NVMe details, temperatures. |
| mdadm | Linux software RAID tool. Only needed with software RAID. |
| rasdaemon | Records corrected and uncorrected memory (ECC) and CPU errors reported by the hardware. Runs as a service. |
| memtester | Tests the free RAM from inside Linux (step 9.2). |
| stress-ng | Puts the CPU under full load (step 9.3). |
| tmux | Keeps long tests running if SSH drops. |

`--no-install-recommends` installs only what each tool strictly needs.

## 3. Inventory: is it what you ordered?

### Quick commands

```bash
lscpu | grep -E 'Model name|^CPU\(s\)|Thread|Socket'  | tee cpu.txt
free -g                                               | tee ram.txt
dmidecode -t memory | grep -E 'Size|Type:|Speed|Part Number|Locator|Error Correction' | grep -v 'No Module' | tee dimms.txt
dmidecode -t baseboard -t bios | grep -E 'Manufacturer|Product|Version|Release' | tee board.txt
lsblk -d -o NAME,MODEL,SERIAL,TRAN,SIZE,ROTA          | tee disks.txt
lspci | grep -iE 'ethernet|raid|sas|sata|nvme'        | tee pci.txt
```

### Full report with SICK (read-only, no network)

SICK collects most of the above (not the ECC type, the running memory speed or the memory slots) plus SMART, RAID members (including disks behind MegaRAID/PERC, but not behind HP Smart Array, 3ware or Areca controllers), NIC link speed and a health summary in one report. Takes about a minute.

```bash
git clone --depth 1 https://github.com/Yuri-NagaSaki/SICK /root/sick
bash /root/sick/hardware_info.sh --no-install --no-clear --color | tee "$R/sick.txt"
```

- `--no-install`: SICK never installs anything itself; step 2 installs everything it uses.
- `--color`: keeps the colors although the output goes through `tee`. The saved file then holds color codes: view it with `less -R` or `cat`, not a text editor. SICK's section frames have a fixed width and wider tables stick out of them: that's SICK's layout, not a terminal problem.
- The report contains the hostname, serial numbers and array IDs. Don't post it publicly as is.

**Check:** CPU model, RAM total and per-stick sizes, disk count and sizes, network card model all match the order. If the order says ECC memory, `Error Correction Type` in dimms.txt must say an ECC type (for example `Single-bit ECC` or `Multi-bit ECC`), not `None`.

## 4. Disk controller: plain disks or hardware RAID?

```bash
lspci | grep -iE 'raid|sas|perc|lsi|megaraid|smart array'
lsblk -d -o NAME,MODEL,TRAN,SIZE
```

- **One `/dev/sdX` per physical disk** (for example four 8 TB disks = `sda` to `sdd`): the disks are directly visible. Use the commands below as written.
- **One big volume** with a PERC / MegaRAID / LSI controller listed: the disks are hidden behind a hardware RAID card. Add `-d megaraid,N` to every `smartctl` command (N = 0, 1, 2, ... one per physical disk), for example `smartctl -x -d megaraid,0 /dev/sda`. Find the numbers with `smartctl --scan`. Steps 10 and 11 then only see the volume, not each disk.
- **Firmware ("fake") RAID** set up in the BIOS (Intel RST/VSD, some vendors' entry-level software RAID): Linux sees each disk, and the array shows in `cat /proc/mdstat` as an `imsm` or `ddf` container. Disks are checked as plain disks; for a Linux software RAID install, turn the firmware RAID off in the BIOS (or ask the provider to) so it doesn't compete with mdadm.

## 5. Disk health baseline (SMART)

### Summary per disk

```bash
for d in /dev/sd?; do
  echo "===== $d"
  smartctl -H -i $d | grep -E 'Device Model|Model Number|Product|Serial|User Capacity|Rotation|SATA Version|SMART overall|SMART Health'
  smartctl -A $d | grep -E 'Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC|Power_On_Hours|Temperature_Celsius|Start_Stop|Load_Cycle'
  smartctl -g wcache $d | grep -i 'write cache'
  smartctl -l error $d | grep -E 'No Errors Logged|ATA Error Count'
done | tee smart-baseline.txt
for d in /dev/sd?; do smartctl -x $d > "smart-x-$(basename $d)-before.txt"; done
```

For NVMe disks, replace `/dev/sd?` with `/dev/nvme?n1` in the disk loops of steps 5, 10 and 12, and read `smartctl -x` instead of the attribute names above, which NVMe doesn't have; the key lines are `Critical Warning`, `Media and Data Integrity Errors`, `Error Information Log Entries`, `Percentage Used` and `Available Spare`.

### How to read it

| Item | Meaning | Acceptable |
|---|---|---|
| SMART overall-health | Disk's own verdict | `PASSED` (SAS: `OK`) |
| Reallocated_Sector_Ct (5) | Bad sectors already replaced | **0** |
| Current_Pending_Sector (197) | Sectors that failed to read, waiting to be remapped | **0** |
| Offline_Uncorrectable (198) | Sectors that couldn't be read during scans | **0** |
| Reported_Uncorrect (187) | Read errors reported to the OS | **0** |
| UDMA_CRC_Error_Count (199) | Errors on the cable, port or backplane, not the platters | **0**; if not 0, ask for a cable/port/backplane check |
| Power_On_Hours (9) | Disk age | Information. Over ~30,000 h (3.5 years) is old for a "new" server; over ~50,000 h is worth questioning |
| Temperature_Celsius (194) | Current temperature | Under ~45 °C at idle |
| `SATA Version is: ... (current: X)` | Link speed the disk negotiated | `current` = the disk's maximum (usually 6.0 Gb/s). A disk stuck at 3.0 or 1.5 Gb/s while its siblings run at 6.0 points to a bad cable, port or backplane slot |
| `Write cache is:` | Disk write cache | The same on all disks of an array (normally `Enabled`). One disk different from the others is either a deliberate setting someone made or a disk the controller downgraded: find out which before installing |
| SMART error log | Errors the disk recorded itself | `No Errors Logged`. An `ATA Error Count` above 0 on a "new" disk: read the full log with `smartctl -l error` and ask the provider |
| SAS: `Elements in grown defect list`, `Total uncorrected errors` | Same idea as 5 and 187 | **0** |

Notes:
- **Raw value is what counts** (last column). Some Seagate drives show huge raw values for `Raw_Read_Error_Rate` (1) and `Seek_Error_Rate` (7): that's normal for Seagate, ignore those two.
- A non-zero 5 / 197 / 198 / 187, or entries in the SMART error log, on a disk you just received is a reason to ask for a replacement before installing anything.

## 6. Software RAID state

Only if the provider delivered the disks in a Linux software RAID (mdadm):

```bash
cat /proc/mdstat                                  | tee mdstat.txt
for md in /dev/md?*; do mdadm --detail $md; done  | tee mdadm-detail.txt
```

**Check:** `State : clean` (or `active`), all members `active sync`, no `degraded`, no `faulty`, no `recovering`/`resync` in progress. An array still resyncing gives poor benchmark results: wait until it's finished before step 14.

Also note **which RAID level holds what** (`Raid Level` in each `mdadm --detail`): providers often put `/boot` and swap on RAID1 and `/` on the level you chose. With RAID0, one failing disk takes the whole array down, so the disk checks on this page matter even more.

## 7. Network card

```bash
ip -br link                                                     # find the interface name, for example eno1 or enp1s0f0
IF=eno1                                                         # replace with yours
ethtool $IF | grep -E 'Speed|Duplex|Link detected'              | tee nic.txt
ethtool -i $IF | grep -E 'driver|firmware'                      | tee -a nic.txt
ethtool -S $IF | grep -iE 'err|drop|crc|miss' | grep -v ': 0$'  | tee nic-errors.txt
```

**Check:** `Speed` matches the order (10 Gbit = `10000Mb/s`), `Duplex: Full`, `Link detected: yes`. The last command should print nothing (all error counters at 0).

Servers often have several ports (for example two onboard 1 Gbit ports plus a 10 Gbit card): check the one that is actually cabled, the one `ip -br addr` shows with the public address.

The real network speed is measured by YABS in step 14.

## 8. Kernel log: disk, link and hardware errors

SMART only shows what the disk itself noticed. Cable, port and controller problems, and timeouts that make Linux reset a disk, show up in the kernel log instead. Read it once now, and again after the burn-in (step 11) and the long self-test (step 12).

```bash
# disk and link errors since the last boot
dmesg -T | grep -iE 'ata[0-9]+.*(error|failed|exception|hard resetting|frozen)|i/o error|medium error|blk_update_request|critical target error' | tee kernel-disk-errors.txt
# negotiated SATA link speed per port, as the kernel saw it at boot
dmesg -T | grep -E 'SATA link up' | tee sata-links.txt
# hardware errors: memory (EDAC), machine checks (MCE), CPU throttling
dmesg -T | grep -iE 'EDAC|mce|machine check|hardware error|clock (is )?throttled' | tee kernel-hw-errors.txt
```

**Check:**
- `kernel-disk-errors.txt` is empty. Any `hard resetting link`, `failed command` or `I/O error` on a new server: note the `ataN` port, find which disk it is (`ls -l /sys/class/ata_port/` and `lsblk -o NAME,HCTL`), and ask the provider.
- `sata-links.txt`: every port runs at the speed the disks support (usually `6.0 Gbps`). A port at `1.5 Gbps` or `3.0 Gbps` next to ports at `6.0 Gbps` points to the same cable/port problem as a low `current` link speed in step 5.
- `kernel-hw-errors.txt` shows only driver load lines (for example `EDAC MC0: Giving out device to ...`), no `CE`/`UE` error lines, no machine checks, no throttling.

`dmesg` only covers the current boot. On a server that has been running for a while, `journalctl -k -p warning` also reads earlier boots if the journal is persistent.

## 9. Memory and CPU

### 9.1 ECC error counters (minutes)

Servers with ECC memory correct single-bit errors silently. A few corrected errors over months are normal; corrected errors on a new server, or any uncorrected error, mean a failing memory module.

```bash
systemctl enable --now rasdaemon
ras-mc-ctl --status       | tee ecc.txt     # "drivers are loaded" = Linux can read the memory controller's error counters
ras-mc-ctl --error-count  | tee -a ecc.txt  # corrected (CE) and uncorrected (UE) errors per memory module (some drivers count per rank)
```

**Check:** `drivers are loaded`, and every `CE` and `UE` count is **0**. A loaded driver alone doesn't prove ECC is active: `Error Correction Type` in step 3 does. If the drivers are not loaded, either the memory is not ECC (step 3), ECC is off in the BIOS, or the board has no Linux EDAC driver: then only machine checks in step 8 will show memory errors. Run `ras-mc-ctl --error-count` again after steps 9.2 and 9.3.

These commands are for rasdaemon 0.8, the version in Debian 13 and Ubuntu 26.04. rasdaemon 1.0 and later moved them under `dimm`: `ras-mc-ctl dimm --status` and `ras-mc-ctl dimm --error-count`.

### 9.2 RAM test with memtester (optional, time grows with RAM size)

memtester runs inside Linux, so it only tests memory that is free: leave room for the OS. It's a good complement to the ECC counters, not a full replacement for a boot-time memory test (some providers offer a memtest86+ boot in their rescue menu).

```bash
apt-get install -y --no-install-recommends tmux memtester  # already there if you ran steps 1 and 2
free -g                                                    # note the "available" column
# replace 28G with ~90 % of "available" ("1" = one loop); runs in its own tmux session (reattach: tmux attach -t memtest)
# 2>&1: memtester prints its FAILURE lines on stderr, which tee alone wouldn't save
tmux new -s memtest "memtester 28G 1 2>&1 | tee $R/memtester.txt; echo; echo 'Done: press Enter to close'; read _"
```

- One loop over a large amount of RAM can take one hour or more. Start with `memtester 2G 1` to see how long 2 GB takes on this server, then multiply.
- If memtester can't lock that much memory (`mlock` error, or it asks for less), lower the size.

**Check:** every test line ends with `ok`, and `ras-mc-ctl --error-count` still shows 0.

### 9.3 CPU load test with temperatures (optional, 30 minutes)

Puts every core under full load while you watch the temperatures. It catches a bad cooler, a fan that doesn't spin up, or a CPU that throttles.

```bash
apt-get install -y --no-install-recommends tmux stress-ng lm-sensors   # already there if you ran steps 1 and 2
# all in its own tmux session (reattach: tmux attach -t stress); about 30 minutes; press Enter at the end to close it
# order: idle temperatures, 30 min full load, temperatures after ~25 min, then the kernel log check
tmux new -s stress "sensors | tee $R/sensors-idle.txt; stress-ng --cpu 0 --cpu-method matrixprod --timeout 30m --metrics-brief | tee $R/stress-ng.txt & sleep 1500; sensors | tee $R/sensors-load.txt; wait; dmesg -T | grep -iE 'clock (is )?throttled|mce|machine check|hardware error'; echo; echo 'Done: press Enter to close'; read _"
```

**Check:** stress-ng finishes without errors, CPU temperatures under load stay well below the `crit` value `sensors` prints (for most server CPUs, under ~85 °C), and the last command prints nothing new (no throttling, no machine checks).

## 10. Read speed per disk (non-destructive)

`--readonly` makes fio refuse any write, so this is safe even on a disk with data.

```bash
for d in /dev/sd?; do
  echo "===== $d"
  fio --readonly --name=seqread --filename=$d --rw=read --bs=1M --direct=1 \
      --ioengine=libaio --iodepth=8 --runtime=30 --time_based --group_reporting | grep -E 'READ:'
done | tee read-speed.txt
```

**Check:** all disks of the same model give similar results. A recent 7200 rpm hard disk typically reads 150 to 280 MB/s at the start of the disk; SSD and NVMe are much faster. One disk clearly slower than its siblings (for example under 70 % of the others) is a warning sign, even with clean SMART values: it is often the same disk that shows a lower link speed in steps 5 and 8.

## 11. Burn-in write test (OPTIONAL, DESTRUCTIVE, hours to days)

> **Optional. Read this before starting.**
> - **It erases the whole disk.** Only for disks that are empty: not the disk holding the OS, not a disk with data you want to keep. If the OS sits on every disk, run this from the rescue system and reinstall afterwards ([appendix](#18-appendix-running-the-checks-from-a-rescue-system)).
> - **It takes a long time:** 2 passes over each disk per pattern. For example about **1 day** for an 8 TB hard disk with one pattern, about **4 days** with badblocks' default four patterns, and twice that for 16 TB. See [How long it takes](#how-long-it-takes). Disks run in parallel.
> - **The server is unusable for anything else meanwhile**, and the disks run hot and busy the whole time.
> - **Why bother:** it's the best way to make a weak disk fail now, while the provider still swaps it without question and no data is at risk, instead of in three months in the middle of your array.
> - **Skip it** if you're short on time, if the disks already hold the OS or data you keep, or if the SMART values and the long self-test (step 12.2) are clean and you accept a bit more risk.

### 11.1 Check that the target disk is really free

Do this for **each** disk you plan to test. Replace `sdX`.

```bash
D=/dev/sdX
findmnt -no SOURCE /  # the disk holding the running OS: NEVER test this one
lsblk -f $D           # nothing may be mounted (MOUNTPOINTS column empty)
wipefs -n $D          # -n = only lists signatures, writes nothing
grep -q "$(basename $D)" /proc/mdstat && echo "PART OF A RUNNING mdadm ARRAY: STOP"
findmnt | grep -q "$D" && echo "MOUNTED: STOP"
```

- On a disk delivered empty, `lsblk -f` shows no FSTYPE and `wipefs -n` prints nothing.
- On a disk whose old content you are discarding on purpose (from the rescue system, before a reinstall), old signatures such as `linux_raid_member` or `ext4` in `wipefs -n` (and usually in `lsblk -f`) are expected: what matters is that nothing is mounted and no array is running on it.

Only continue if all of the above show the disk is unused.

### 11.2 Option A: badblocks (classic burn-in)

Writes patterns over the whole disk and reads them back.

```bash
# per disk, right after its 11.1 check (same $D): starts badblocks in its own background tmux session bb-sdX
# all disks can run in parallel: repeat 11.1 + this line for each disk
tmux new -d -s "bb-$(basename $D)" "badblocks -wsv -b 4096 -t random -o $R/badblocks-$(basename $D).txt $D; echo; echo 'Done: press Enter to close'; read _"
tmux ls                                        # one bb-sdX line per running disk
# watch one: tmux attach -t bb-sdX (leave it running with Ctrl+b then d)
```

- `-b 4096` is **required** for disks over ~4 TB, and `-b 8192` for disks of 18 TB and more (badblocks counts blocks in 32 bits and refuses larger disks with a smaller block size).
- `-t random` = one random pattern (one write pass + one read pass). Without `-t`, badblocks runs four patterns: much more thorough, but four times longer.
- Disks tested in parallel don't slow each other down much on a direct controller.
- **Result:** the output file must be empty, and the final line must say `Pass completed, 0 bad blocks found`.

### 11.3 Option B: fio write + verify (faster, checksum verified)

```bash
fio --name=burnin --filename=$D --rw=write --bs=1M --direct=1 --ioengine=libaio --iodepth=16 \
    --verify=crc32c --do_verify=1 --verify_fatal=1 | tee "$R/burnin-$(basename $D).txt"
```

- Writes the whole disk once with checksums, then reads it all back and verifies each block. About the same duration as one badblocks pattern.
- **Result:** fio ends without `verify` errors and the summary shows the full disk size written and read.

## 12. SMART after burn-in, then long self-test

### 12.1 Compare with the baseline (only if you did the burn-in)

```bash
for d in /dev/sd?; do smartctl -x $d > "smart-x-$(basename $d)-after.txt"; done
for d in /dev/sd?; do
  echo "===== $d"
  smartctl -A $d | grep -E 'Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC'
done | tee smart-after.txt
diff <(grep -E '=====|Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC' smart-baseline.txt) smart-after.txt   # must print nothing
```

**Check:** the counters for 5, 197, 198, 187 and 199 are still **0**, and the kernel log checks of step 8 still show no disk errors. Any increase during the burn-in means the disk (or its cable/port) is degrading: ask for a replacement.

If you ran the burn-in from the rescue system, `smart-baseline.txt` comes from the delivered OS: copy it into the rescue system's `$R` first, or compare the two files on your PC.

### 12.2 Long self-test (the disk scans its own surface, hours)

Recommended even without the burn-in: it reads every sector once, so it catches surface defects the quick SMART check can't see.

```bash
for d in /dev/sd?; do smartctl -t long $d; done
smartctl -c /dev/sda | grep -A1 'Extended self-test'     # the disk's own duration estimate
# later, when finished:
for d in /dev/sd?; do echo "===== $d"; smartctl -l selftest $d | head -8; done | tee selftest.txt
```

The test runs inside the disk: you can close the session and come back. Avoid heavy disk use meanwhile, it slows the test down. A reboot or a disk that goes to standby can abort it: `smartctl -l selftest` then says `Aborted` or `Interrupted`; start it again.

**Check:** the latest line for each disk says `Completed without error`.

## 13. Final layout check (after the OS install)

Run this once the server has the layout it will really use (RAID level, partitions, filesystems), **before** copying any data: a wrong choice is still free to fix.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS                 | tee "$R/layout.txt"
findmnt -t ext4,xfs,btrfs -o TARGET,SOURCE,FSTYPE,OPTIONS  | tee -a "$R/layout.txt"
for md in /dev/md?*; do mdadm --detail $md | grep -E '^/dev|Raid Level|Array Size|Raid Devices|Chunk Size|State :'; done | tee -a "$R/layout.txt"
```

Then per filesystem type:

```bash
# XFS: features of every XFS filesystem, including reflink
for m in $(findmnt -rn -t xfs -o TARGET); do echo "== $m"; xfs_info "$m"; done | tee -a "$R/layout.txt"
# ext4: features
dumpe2fs -h "$(findmnt -no SOURCE /)" 2>/dev/null | grep -E 'Filesystem features|Block size|Filesystem state' | tee -a "$R/layout.txt"
```

**Check:**
- Each mount point is on the device and filesystem you planned, with the size you expected.
- Each array has the RAID level and number of disks you planned, `State : clean` (no resync left: see step 6).
- **XFS:** `reflink=1` if you need copy-on-write copies (`cp --reflink`, cross-seed tools, snapshots of files). mkfs.xfs from xfsprogs 5.1 and later turns it on by default, but an installer can pass other options. It can't be turned on later: if it shows `reflink=0`, recreate that filesystem now with `mkfs.xfs -f -m reflink=1 <device>` (this erases it) and update its UUID in `/etc/fstab`. That's only possible on a filesystem that isn't `/`, which is one reason to keep the data on its own partition.
- **ext4:** `Filesystem state: clean`.
- Mount options are what you want (for example `noatime` where you set it).

## 14. Benchmark the final array (YABS)

Run this **after** step 13 (the layout the server will really use), and **before** copying any data.

Takes about 10 to 20 minutes.

```bash
mkdir -p "${SCRATCH:?}/yabs-run" && cd "${SCRATCH:?}/yabs-run"
df -h .                                         # SCRATCH from step 1: on the array, at least 3 GiB free (with less, YABS skips the disk test)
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
bash yabs.sh -g -n -w "$R/yabs.json" -p "$(IFS=,; echo "${EU[*]}")" | tee "$R/yabs.txt"   # keep SSH open meanwhile; if it drops, run these lines again
# Hetzner has no public iperf3 servers, only test files: download speed over one connection, 1 GB per region (seconds each)
for h in fsn1 nbg1 hel1; do printf 'Hetzner %s: ' $h; curl -s -o /dev/null -w '%{speed_download}\n' https://$h-speed.hetzner.com/1GB.bin | awk '{printf "%.2f Gbit/s download\n", $1*8/1e9}'; done | tee -a "$R/yabs.txt"
```

- `-g`: no Geekbench (it uploads and publishes results).
- `-n`: no IP lookups (otherwise your IP is sent over plain HTTP to ip-api.com and ip6.me).
- `-w`: also saves the results as JSON in `$R/yabs.json`, on the server only (nothing is uploaded; uploading would be `-s`). Handy to compare servers or runs field by field.
- `-p`: our own iperf3 servers instead of YABS's world list: public servers in NL, DE, FR, CH and UK, including OVH (France and London, from OVH's own list at proof.ovh.net), Leaseweb Europe and Scaleway; the rest come from the [public iperf3 server list](https://github.com/R0GGER/public-iperf3-servers). OVH's test links are 2 to 20G, so they cap below that. If one disappears, pick another there (a single port or a port range). For YABS's own list, drop the `EU=(…)` lines and the `-p …` part.
- Hetzner has no public iperf3 servers, so the last line downloads its 1 GB test files from Falkenstein, Nuremberg and Helsinki instead: download only, over one connection.
- It uses Debian's fio and iperf3 from step 2. The iperf3 test servers see your IP and the test traffic. Even with `-n`, YABS also pings `ipv4.google.com` and `ipv6.google.com` to detect IPv4/IPv6 (and, if ping is blocked, fetches `icanhazip.com` over plain HTTP), and reads its own release list from GitHub over HTTPS; nothing else leaves the server.

**Check:**
- Disk: compare the 1M block results with one disk's speed from step 10 (N = number of disks in the array). Roughly, minus some overhead:
  - RAID0: N times one disk.
  - RAID1: about one disk for writes; reads can go higher, up to N times.
  - RAID10: about N/2 times one disk for writes, up to N times for reads.
  - RAID5 / RAID6: reads up to N-1 / N-2 times one disk; writes clearly lower, because every write also updates parity.
- Network: Leaseweb Amsterdam is in the same provider network as a Leaseweb-hosted server, so on a 10 Gbit port it should come close to 10 Gbit/s: that's the port itself. The others show real routes: several Gbit/s is good; farther ones show less because of latency. One low result alone isn't conclusive; consistently low results to the closest server are.

### Sequential speed of the array (plain fio, about 1 minute)

YABS only measures random mixed reads and writes. This measures what large files see (copies, downloads, seeding): 1M blocks written, then read back, on the array itself. Same tool as step 10 (Debian's fio), no third-party script.

```bash
mkdir -p "${SCRATCH:?}" && df -h "$SCRATCH"     # SCRATCH from step 1: on the array, well over 16 GiB free
# write 16 GiB sequentially, then read it back; direct=1 bypasses the page cache, so RAM doesn't inflate the result
fio --name=seq-write --filename="${SCRATCH:?}/fio-seq.test" --rw=write --bs=1M --size=16G --direct=1 --ioengine=libaio --iodepth=16 --end_fsync=1  | tee "$R/seq-array.txt"
fio --name=seq-read  --filename="${SCRATCH:?}/fio-seq.test" --rw=read  --bs=1M --size=16G --direct=1 --ioengine=libaio --iodepth=16 --readonly    | tee -a "$R/seq-array.txt"
rm -f "${SCRATCH:?}/fio-seq.test"               # if SSH dropped before this line, delete the file by hand
grep -E '^ *(READ|WRITE):' "$R/seq-array.txt"
```

**Check:**
- Compare with one disk's speed from step 10 (N = number of disks), as for the 1M YABS results above: RAID0 about N times one disk, RAID1 about one disk for writes, RAID10 about N/2 for writes and up to N for reads.
- The file sits at the start of an empty array, the fastest part of hard disks: this is the best case. Once the array fills up, sequential speed drops toward roughly half on the inner tracks.
- Write clearly below read on RAID0 or RAID1 points to a disk with its write cache off (step 5) or a slow member: rerun step 10 to find it.

## 15. Verdict checklist

| Check | Pass | Step |
|---|---|---|
| CPU, RAM, disk count and sizes match the order | Yes | 3 |
| ECC memory, if ordered | `Error Correction Type` is an ECC type | 3 |
| SMART overall health on every disk | PASSED / OK | 5 |
| Reallocated, pending, offline uncorrectable, reported uncorrectable | 0 on every disk (and still 0 after the burn-in, if done) | 5, 12.1 |
| UDMA CRC errors | 0 | 5, 12.1 |
| SMART error log | No Errors Logged | 5 |
| SATA link speed | Every disk at its maximum, same as its siblings | 5, 8 |
| Write cache | Same setting on every disk of an array | 5 |
| Power-on hours | Noted, no surprise vs what was sold | 5 |
| Software RAID | clean, all members active, no resync | 6, 13 |
| NIC link | ordered speed, full duplex, no error counters | 7 |
| Kernel log | No disk/link errors, no EDAC errors, no machine checks, no throttling | 8 (again after 11 and 12) |
| ECC counters | 0 corrected, 0 uncorrected | 9.1 |
| RAM test (optional) | memtester all `ok` | 9.2 |
| CPU load test (optional) | No errors, temperatures well below critical, no throttling | 9.3 |
| Per-disk read speed | similar across identical disks | 10 |
| Burn-in (optional) | 0 bad blocks / no verify errors | 11 |
| SMART long self-test | Completed without error | 12.2 |
| Final layout | Planned levels, filesystems, features (for example `reflink=1`) and mount options | 13 |
| Array and network benchmark | plausible for the hardware | 14 |
| Array sequential speed | about what the RAID level gives from one disk's speed | 14 |

**All pass:** install the server. **Any fail on 5, 8, 9, 11 or 12:** open a ticket with the files from `$R` attached and ask for the part (disk, cable/port, memory module) to be replaced before installing anything. **A fail on 13:** fix the layout yourself before copying data.

## 16. Keep disk monitoring on (smartd)

`smartmontools` installs `smartd`. Worth keeping and configuring once:

```bash
# /etc/smartd.conf: replace the DEVICESCAN line with
DEVICESCAN -a -o on -S on -n standby,q -s (S/../.././02|L/../../6/03) -W 4,45,55 -m root
systemctl restart smartd
```

- Short self-test every day at 02:00, long self-test every Saturday at 03:00.
- Warns on temperature changes of 4 °C, info at 45 °C, critical at 55 °C.
- `-m root` sends mail to root: this only reaches you if the server can send mail (configure an MTA or forward root's mail), otherwise read `journalctl -u smartd`.
- Keep `rasdaemon` running too: `ras-mc-ctl --error-count` then shows memory errors since it started.

## 17. Cleanup

```bash
rm -rf /root/sick /srv/yabs-run "${SCRATCH:?run the SCRATCH line from step 1 first}/yabs-run"
rm -f "${SCRATCH:?run the SCRATCH line from step 1 first}/fio-seq.test"
rmdir "$SCRATCH" 2>/dev/null                    # the scratch folder itself, once empty
```

Optional: remove the test tools. Do this only for tools this procedure installed, not for tools the server already had (on a server in use, something may need them). First check when apt installed each one:

```bash
# earliest date apt installed each tool; "not in apt history" = came with the OS image (or isn't installed): leave it out of the purge
for p in fio iperf3 jq lshw nvme-cli lm-sensors memtester stress-ng; do d=$(zgrep -h -B4 -E "^Install:.*\b$p:[a-z0-9]+ " /var/log/apt/history.log* | grep '^Start-Date' | sed 's/Start-Date: //' | sort | head -1); echo "$p: ${d:-not in apt history}"; done
```

Purge only the tools whose date is the day you ran step 2 (drop the others from the line). Before answering `Y`, read the `will be REMOVED` list: it must only show these tools and their libraries. Keep smartmontools and rasdaemon for disk and memory monitoring.

```bash
apt-get purge fio iperf3 lshw nvme-cli jq lm-sensors memtester stress-ng && apt-get autoremove --purge
```

Two leftovers that `apt-get purge` doesn't remove, only if nvme-cli was in the purge line:

```bash
rm -rf /etc/nvme                                                        # hostnqn/hostid written by nvme-cli
getent passwd uuidd >/dev/null && userdel uuidd; getent group uuidd >/dev/null && groupdel uuidd   # system user of uuid-runtime, pulled in with nvme-cli
```

Copy `$R` (`/root/acceptance/<hostname>-<date>`) to your PC before reinstalling or wiping the server: it's the server's health baseline for later comparisons.

## 18. Appendix: running the checks from a rescue system

Most providers offer a **rescue system**: the server boots a small Linux from the network instead of its disks. It's the only way to run the burn-in (step 11) when the installed OS sits on every disk, and the safest way to look at disks you don't trust.

- **Copy what you already have first.** The reports from the delivered OS (steps 3 to 10) are on its disks, and the burn-in erases them: copy `$R` to your PC before you boot the rescue system.
- **The rescue system usually lives in RAM.** Anything you install or save there is gone at the next reboot, and RAM is also where `$R` lives: copy `$R` to your PC (`scp -r`) before you leave the rescue system, and also during long runs.
- **Check the tools.** Rescue systems differ by provider. Check what is there:
  ```bash
  cat /etc/os-release
  for t in smartctl badblocks fio mdadm tmux wipefs lsblk; do command -v $t >/dev/null || echo "missing: $t"; done
  ```
  On a Debian-based rescue system, install what's missing with `apt-get update && apt-get install -y --no-install-recommends smartmontools e2fsprogs fio mdadm tmux` (badblocks is in e2fsprogs). On other systems, use their package manager or ask the provider.
- **Stop arrays before writing to their disks.** The rescue system may assemble the existing software RAID arrays at boot. Check and stop them, then run the check of step 11.1:
  ```bash
  cat /proc/mdstat
  mdadm --stop /dev/md127                        # one line per md device listed, never one that holds the rescue system itself
  ```
- **Order:** step 5 (SMART baseline) and step 8 (kernel log) in the rescue system, then step 11 (burn-in), then step 12 (compare, long self-test). Then leave the rescue system, reinstall, and continue with step 13.
