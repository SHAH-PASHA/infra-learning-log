# 15 Linux commands for data centre operations

All 15 commands only read information, so they are safe to run before you touch any hardware.
**Golden rule:** read first, change later. Any change on a production server needs an approved change ticket.

> `dmidecode`, `ipmitool` and `smartctl` need `sudo`.

## Hardware & health

| Command | How it works | When to use it |
|---|---|---|
| `dmidecode -t system` | Reads the SMBIOS table that the BIOS fills in at boot | Get the serial number / service tag and match it with the ticket before a part swap |
| `ipmitool sel list` | Asks the BMC (iDRAC / iLO) over IPMI for its System Event Log | Find PSU, fan, DIMM and temperature errors |
| `dmesg -T \| tail -50` | Prints the kernel ring buffer; `-T` shows real timestamps | Spot disk, NIC and memory errors reported by drivers |
| `journalctl -p err -b` | Filters the systemd journal: `-p err` = errors only, `-b` = this boot | See every error since the last reboot in one place |
| `smartctl -a /dev/sda` | Reads S.M.A.R.T. data straight from the disk's firmware | Reallocated or pending sectors rising? Plan a disk swap |

## CPU, memory & storage

| Command | How it works | When to use it |
|---|---|---|
| `lscpu` | Reads CPU details from `/proc/cpuinfo` and sysfs | Confirm CPU model, sockets and cores after a CPU swap |
| `free -h` | Reads `/proc/meminfo`; `-h` shows GB instead of bytes | After a DIMM swap, total RAM should match the spec |
| `lsblk` | Lists block devices from `/sys/block` as a tree | Check a new disk shows up with the right size |
| `df -h` | Asks each mounted filesystem for size, used and free space | A full `/` or `/var` can stop logs and services |

## Network & cabling

| Command | How it works | When to use it |
|---|---|---|
| `ip a` | Asks the kernel over netlink for every interface | Check state UP / DOWN, MAC address and IP |
| `ethtool eth0` | Asks the NIC driver for link status, speed and duplex | `Link detected: no`? Check the cable and switch port |
| `ethtool -m eth0` | Reads the optic's DOM data: Tx/Rx power, temperature | Rx power too low? Clean the fibre or swap the optic |
| `lspci \| grep -i eth` | Scans the PCIe bus and lists every device it finds | NIC missing here? Check the card's seating or hardware |

## Services & time

| Command | How it works | When to use it |
|---|---|---|
| `systemctl status <service>` | Asks systemd for the unit's state and its latest log lines | Running, failed or stopped? Start your check here |
| `chronyc tracking` | Asks the chronyd daemon how far the clock is from NTP | Wrong time breaks log timelines and certificates |

## Triage order: server alert

1. `dmidecode -t system` → right server?
2. `ipmitool sel list` → hardware fault?
3. `dmesg -T | tail -50` → driver errors?
4. `ethtool eth0` → link up?
5. `systemctl status <service>` → service running?
6. `journalctl -p err -b` → anything else?

> Interface names differ by server (`eth0`, `eno1`, `ens192`…). Run `ip a` first to find yours.
