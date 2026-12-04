# Server full acceptance

Full checks for a **freshly delivered dedicated server, before installing anything**. The goal is to catch a wrong configuration, a weak or dying disk, a degraded RAID array or a slow network card while there is still no data at risk, and while the provider can still swap the hardware easily.

**Start with the [server quick check](Server-Quick-Check)** (minutes). This page is for when you want proof before installing, or when the quick check showed something odd.

Everything here uses Debian packages plus two third-party scripts fetched directly from GitHub: [SICK](https://github.com/Yuri-NagaSaki/SICK) for the hardware and disk health report, and [YABS](https://github.com/masonr/yet-another-bench-script) (Yet Another Bench Script) for disk and network speed. Nothing is uploaded anywhere.

- Tested on: Debian 13 (trixie), run as root.

## How long it takes

Most steps take minutes. Two steps take hours or days, and their duration depends on **disk size and disk type**, not on the server.

### By category

| Category | Steps | Time |
|---|---|---|
| **Checks** | Inventory, disk controller, SMART, software RAID, network card, per-disk read speed, verdict | Minutes (a bit more per extra disk) |
| **Benchmark** | YABS (step 11) | 5 to 15 min, depends on the disks and the network |
| **Surface scan** | SMART long self-test (step 10.2) | Hours: **1 pass** over each disk, see below |
| **Burn-in** (optional, destructive) | badblocks or fio write + verify (step 9) | Hours to days: **2 passes per pattern**, see below |

### Estimating the long steps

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
8. [Read speed per disk (non-destructive)](#8-read-speed-per-disk-non-destructive)
9. [Burn-in write test (OPTIONAL, DESTRUCTIVE, hours to days)](#9-burn-in-write-test-optional-destructive-hours-to-days)
10. [SMART after burn-in, then long self-test](#10-smart-after-burn-in-then-long-self-test)
11. [Benchmark the final array (YABS)](#11-benchmark-the-final-array-yabs)
12. [Verdict checklist](#12-verdict-checklist)
13. [Keep disk monitoring on (smartd)](#13-keep-disk-monitoring-on-smartd)
14. [Cleanup](#14-cleanup)

---

## 1. Before you start

- **Work inside tmux.** Several steps take hours or days. If the SSH session drops outside tmux, the test stops and can leave large temp files behind.
  ```bash
  apt-get install --no-install-recommends tmux
  tmux new -s accept          # reattach later with: tmux attach -t accept
  ```
- **Keep every output.** Create one folder per server and save each result there. It's your evidence if you need to ask the provider for a disk swap.
  ```bash
  R=/root/acceptance/$(hostname)-$(date +%F); mkdir -p "$R"; cd "$R"
  ```
  (`R` is lost when the shell closes; run the line again in a new shell.)
- **Write down the order:** CPU model, RAM size, number and size of disks, port speed. You'll compare against it in step 3.
- **Know where the OS lives.** Most providers install the OS on one of the disks or on the array. The destructive test in step 9 is only possible on disks that don't hold the OS (or from the provider's rescue system).

## 2. Install the tools

```bash
apt-get update
apt-get install --no-install-recommends smartmontools fio iperf3 ethtool dmidecode pciutils git curl lshw nvme-cli jq lm-sensors
# only if the disks use (or will use) Linux software RAID:
apt-get install --no-install-recommends mdadm
```

When iperf3 asks whether to start it as a daemon, answer **No**.

| Package | What it's for |
|---|---|
| smartmontools | `smartctl` reads disk health and runs self-tests. Also installs `smartd`, a service that watches the disks (see step 13). |
| fio | Disk benchmark and burn-in tool. Used by steps 8, 9 and by YABS. |
| iperf3 | Network speed test, used by YABS. Nothing runs in the background. |
| ethtool | Network card details: link speed, duplex, error counters. |
| dmidecode | Reads the board, BIOS and per-slot RAM details. |
| pciutils | `lspci`: lists the disk controller and network card. |
| git, curl | To fetch the SICK and YABS scripts from GitHub. |
| lshw, nvme-cli, jq, lm-sensors | Used by SICK: hardware list, NVMe details, temperatures. |
| mdadm | Linux software RAID tool. Only needed with software RAID. |
| tmux | Keeps long tests running if SSH drops. |

`--no-install-recommends` installs only what each tool strictly needs.

## 3. Inventory: is it what you ordered?

### Quick commands

```bash
lscpu | grep -E 'Model name|^CPU\(s\)|Thread|Socket'          | tee cpu.txt
free -g                                                         | tee ram.txt
dmidecode -t memory | grep -E 'Size|Type:|Speed|Part Number|Locator' | grep -v 'No Module' | tee dimms.txt
dmidecode -t baseboard -t bios | grep -E 'Manufacturer|Product|Version|Release' | tee board.txt
lsblk -d -o NAME,MODEL,SERIAL,TRAN,SIZE,ROTA                   | tee disks.txt
lspci | grep -iE 'ethernet|raid|sas|sata|nvme'                  | tee pci.txt
```

### Full report with SICK (read-only, no network)

SICK collects all of the above plus SMART, RAID members (including disks behind MegaRAID/PERC, HP Smart Array, 3ware, Areca), NIC link speed and a health summary in one report. Takes about a minute.

```bash
git clone --depth 1 https://github.com/Yuri-NagaSaki/SICK /root/sick
bash /root/sick/hardware_info.sh --no-install --no-clear | tee "$R/sick.txt"
```

- `--no-install`: SICK never installs anything itself; step 2 installs everything it uses.
- The report contains the hostname, serial numbers and array IDs. Don't post it publicly as is.

**Check:** CPU model, RAM total and per-stick sizes, disk count and sizes, network card model all match the order.

## 4. Disk controller: plain disks or hardware RAID?

```bash
lspci | grep -iE 'raid|sas|perc|lsi|megaraid|smart array'
lsblk -d -o NAME,MODEL,TRAN,SIZE
```

- **One `/dev/sdX` per physical disk** (for example four 8 TB disks = `sda` to `sdd`): the disks are directly visible. Use the commands below as written.
- **One big volume** with a PERC / MegaRAID / LSI controller listed: the disks are hidden behind a hardware RAID card. Add `-d megaraid,N` to every `smartctl` command (N = 0, 1, 2, ... one per physical disk), for example `smartctl -x -d megaraid,0 /dev/sda`. Find the numbers with `smartctl --scan`. Steps 8 and 9 then only see the volume, not each disk.

## 5. Disk health baseline (SMART)

### Summary per disk

```bash
for d in /dev/sd?; do
  echo "===== $d"
  smartctl -H -i $d | grep -E 'Device Model|Model Number|Product|Serial|User Capacity|Rotation|SMART overall|SMART Health'
  smartctl -A $d | grep -E 'Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC|Power_On_Hours|Temperature_Celsius|Start_Stop|Load_Cycle'
done | tee smart-baseline.txt
for d in /dev/sd?; do smartctl -x $d > "smart-x-$(basename $d)-before.txt"; done
```

For NVMe disks, replace `/dev/sd?` with `/dev/nvme?n1` in the disk loops of steps 5, 8 and 10, and read `smartctl -x` instead of the attribute names above, which NVMe doesn't have; the key lines are `Critical Warning`, `Media and Data Integrity Errors`, `Percentage Used` and `Available Spare`.

### How to read it

| Attribute (ID) | Meaning | Acceptable |
|---|---|---|
| SMART overall-health | Disk's own verdict | `PASSED` (SAS: `OK`) |
| Reallocated_Sector_Ct (5) | Bad sectors already replaced | **0** |
| Current_Pending_Sector (197) | Sectors that failed to read, waiting to be remapped | **0** |
| Offline_Uncorrectable (198) | Sectors that couldn't be read during scans | **0** |
| Reported_Uncorrect (187) | Read errors reported to the OS | **0** |
| UDMA_CRC_Error_Count (199) | Errors on the cable or backplane, not the platters | **0**; if not 0, ask for a cable/backplane check |
| Power_On_Hours (9) | Disk age | Information. Over ~30,000 h (3.5 years) is old for a "new" server; over ~50,000 h is worth questioning |
| Temperature_Celsius (194) | Current temperature | Under ~45 °C at idle |
| SAS: `Elements in grown defect list`, `Total uncorrected errors` | Same idea as 5 and 187 | **0** |

Notes:
- **Raw value is what counts** (last column). Some Seagate drives show huge raw values for `Raw_Read_Error_Rate` (1) and `Seek_Error_Rate` (7): that's normal for Seagate, ignore those two.
- A non-zero 5 / 197 / 198 / 187 on a disk you just received is a reason to ask for a replacement before installing anything.

## 6. Software RAID state

Only if the provider delivered the disks in a Linux software RAID (mdadm):

```bash
cat /proc/mdstat                               | tee mdstat.txt
for md in /dev/md?*; do mdadm --detail $md; done | tee mdadm-detail.txt
```

**Check:** `State : clean` (or `active`), all members `active sync`, no `degraded`, no `faulty`, no `recovering`/`resync` in progress. An array still resyncing gives poor benchmark results: wait until it's finished before step 11.

## 7. Network card

```bash
ip -br link                                    # find the interface name, for example eno1 or enp1s0f0
IF=eno1                                        # replace with yours
ethtool $IF | grep -E 'Speed|Duplex|Link detected' | tee nic.txt
ethtool -i $IF | grep -E 'driver|firmware'      | tee -a nic.txt
ethtool -S $IF | grep -iE 'err|drop|crc|miss'   | grep -v ': 0$' | tee nic-errors.txt
```

**Check:** `Speed` matches the order (10 Gbit = `10000Mb/s`), `Duplex: Full`, `Link detected: yes`. The last command should print nothing (all error counters at 0).

The real network speed is measured by YABS in step 11.

## 8. Read speed per disk (non-destructive)

`--readonly` makes fio refuse any write, so this is safe even on a disk with data.

```bash
for d in /dev/sd?; do
  echo "===== $d"
  fio --readonly --name=seqread --filename=$d --rw=read --bs=1M --direct=1 \
      --ioengine=libaio --iodepth=8 --runtime=30 --time_based --group_reporting | grep -E 'READ:'
done | tee read-speed.txt
```

**Check:** all disks of the same model give similar results. A recent 7200 rpm hard disk typically reads 150 to 280 MB/s at the start of the disk; SSD and NVMe are much faster. One disk clearly slower than its siblings (for example under 70 % of the others) is a warning sign, even with clean SMART values.

## 9. Burn-in write test (OPTIONAL, DESTRUCTIVE, hours to days)

> **Optional. Read this before starting.**
> - **It erases the whole disk.** Only for disks that are empty: not the disk holding the OS, not a disk with data you want to keep.
> - **It takes a long time:** 2 passes over each disk per pattern. For example about **1 day** for an 8 TB hard disk with one pattern, about **4 days** with badblocks' default four patterns, and twice that for 16 TB. See [How long it takes](#how-long-it-takes). Disks run in parallel.
> - **The server is unusable for anything else meanwhile**, and the disks run hot and busy the whole time.
> - **Why bother:** it's the best way to make a weak disk fail now, while the provider still swaps it without question and no data is at risk, instead of in three months in the middle of your array.
> - **Skip it** if you're short on time, if the disks already hold the OS or data, or if the SMART values and the long self-test (step 10.2) are clean and you accept a bit more risk.

### 9.1 Check that the target disk is really empty

Do this for **each** disk you plan to test. Replace `sdX`.

```bash
D=/dev/sdX
findmnt -no SOURCE /                           # the disk holding the OS: NEVER test this one
lsblk -f $D                                    # must show no partitions and no FSTYPE
wipefs -n $D                                   # -n = only lists signatures, writes nothing. Must print nothing
grep -q "$(basename $D)" /proc/mdstat && echo "PART OF AN mdadm ARRAY: STOP"
findmnt | grep -q "$D" && echo "MOUNTED: STOP"
```

Only continue if all of the above show the disk is unused.

### 9.2 Option A: badblocks (classic burn-in)

Writes patterns over the whole disk and reads them back.

```bash
# one disk per tmux window, all disks can run in parallel
badblocks -wsv -b 4096 -t random -o "$R/badblocks-$(basename $D).txt" $D
```

- `-b 4096` is **required** for disks over ~4 TB, and `-b 8192` for disks of 18 TB and more (badblocks counts blocks in 32 bits and refuses larger disks with a smaller block size).
- `-t random` = one random pattern (one write pass + one read pass). Without `-t`, badblocks runs four patterns: much more thorough, but four times longer.
- Disks tested in parallel don't slow each other down much on a direct controller.
- **Result:** the output file must be empty, and the final line must say `Pass completed, 0 bad blocks found`.

### 9.3 Option B: fio write + verify (faster, checksum verified)

```bash
fio --name=burnin --filename=$D --rw=write --bs=1M --direct=1 --ioengine=libaio --iodepth=16 \
    --verify=crc32c --do_verify=1 --verify_fatal=1 | tee "$R/burnin-$(basename $D).txt"
```

- Writes the whole disk once with checksums, then reads it all back and verifies each block. About the same duration as one badblocks pattern.
- **Result:** fio ends without `verify` errors and the summary shows the full disk size written and read.

## 10. SMART after burn-in, then long self-test

### 10.1 Compare with the baseline (only if you did the burn-in)

```bash
for d in /dev/sd?; do smartctl -x $d > "smart-x-$(basename $d)-after.txt"; done
for d in /dev/sd?; do
  echo "===== $d"
  smartctl -A $d | grep -E 'Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC'
done | tee smart-after.txt
diff <(grep -E '=====|Reallocated_Sector|Current_Pending|Offline_Uncorrect|Reported_Uncorrect|UDMA_CRC' smart-baseline.txt) smart-after.txt   # must print nothing
```

**Check:** the counters for 5, 197, 198, 187 and 199 are still **0**. Any increase during the burn-in means the disk is degrading: ask for a replacement.

### 10.2 Long self-test (the disk scans its own surface, hours)

Recommended even without the burn-in: it reads every sector once, so it catches surface defects the quick SMART check can't see.

```bash
for d in /dev/sd?; do smartctl -t long $d; done
smartctl -c /dev/sda | grep -A1 'Extended self-test'     # the disk's own duration estimate
# later, when finished:
for d in /dev/sd?; do echo "===== $d"; smartctl -l selftest $d | head -8; done | tee selftest.txt
```

The test runs inside the disk: you can close the session and come back. Avoid heavy disk use meanwhile, it slows the test down.

**Check:** the latest line for each disk says `Completed without error`.

## 11. Benchmark the final array (YABS)

Run this **after** the array and filesystem are created (the layout the server will really use), and **before** copying any data.

Takes about 5 to 15 minutes.

```bash
df -h /srv/data                                 # replace with a mount on the array, well over 2 GiB free
mkdir -p /srv/data/yabs-run && cd /srv/data/yabs-run
curl -fsSL -o yabs.sh https://raw.githubusercontent.com/masonr/yet-another-bench-script/master/yabs.sh
bash yabs.sh -g -n -r | tee "$R/yabs.txt"            # inside the tmux session from step 1
```

- `-g`: no Geekbench (it uploads and publishes results).
- `-n`: no IP lookups (otherwise your IP is sent over plain HTTP to ip-api.com and ip6.me).
- `-r`: reduced network test (fewer iperf3 servers).
- It uses Debian's fio and iperf3 from step 2. The iperf3 test servers see your IP and the test traffic. Even with `-n`, YABS also pings `ipv4.google.com` and `ipv6.google.com` to detect IPv4/IPv6 (and, if ping is blocked, fetches `icanhazip.com` over plain HTTP); nothing else leaves the server.

**Check:**
- Disk: compare the 1M block results with one disk's speed from step 8 (N = number of disks in the array). Roughly, minus some overhead:
  - RAID0: N times one disk.
  - RAID1: about one disk for writes; reads can go higher, up to N times.
  - RAID10: about N/2 times one disk for writes, up to N times for reads.
  - RAID5 / RAID6: reads up to N-1 / N-2 times one disk; writes clearly lower, because every write also updates parity.
- Network: with `-r`, YABS only tests London, New York and Singapore. On a 10 Gbit port, expect several Gbit/s to the closest of them; the distant ones always show less because of latency. One low result alone isn't conclusive; consistently low results to the closest server are.

## 12. Verdict checklist

| Check | Pass | Step |
|---|---|---|
| CPU, RAM, disk count and sizes match the order | Yes | 3 |
| SMART overall health on every disk | PASSED / OK | 5 |
| Reallocated, pending, offline uncorrectable, reported uncorrectable | 0 on every disk (and still 0 after the burn-in, if done) | 5, 10.1 |
| UDMA CRC errors | 0 | 5, 10.1 |
| Power-on hours | Noted, no surprise vs what was sold | 5 |
| Software RAID | clean, all members active, no resync | 6 |
| NIC link | ordered speed, full duplex, no error counters | 7 |
| Per-disk read speed | similar across identical disks | 8 |
| Burn-in (optional) | 0 bad blocks / no verify errors | 9 |
| SMART long self-test | Completed without error | 10.2 |
| Array and network benchmark | plausible for the hardware | 11 |

**All pass:** install the server. **Any fail on 5, 9 or 10:** open a ticket with the files from `$R` attached and ask for the disk to be replaced before installing anything.

## 13. Keep disk monitoring on (smartd)

`smartmontools` installs `smartd`. Worth keeping and configuring once:

```bash
# /etc/smartd.conf: replace the DEVICESCAN line with
DEVICESCAN -a -o on -S on -n standby,q -s (S/../.././02|L/../../6/03) -W 4,45,55 -m root
systemctl restart smartd
```

- Short self-test every day at 02:00, long self-test every Saturday at 03:00.
- Warns on temperature changes of 4 °C, info at 45 °C, critical at 55 °C.
- `-m root` sends mail to root: this only reaches you if the server can send mail (configure an MTA or forward root's mail), otherwise read `journalctl -u smartd`.

## 14. Cleanup

```bash
rm -rf /root/sick /srv/data/yabs-run /srv/yabs-run
# optional, if you don't want the test tools anymore (keep smartmontools):
apt-get purge fio iperf3 lshw nvme-cli jq lm-sensors && apt-get autoremove --purge
```

Copy `$R` (`/root/acceptance/<hostname>-<date>`) to your PC before reinstalling or wiping the server: it's the server's health baseline for later comparisons.
