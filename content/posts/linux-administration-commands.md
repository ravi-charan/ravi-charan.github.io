---
title: "Linux Administration: Commands, vi, Networking, and EBS Resizing"
date: 2026-12-04
draft: false
tags:
  - linux
  - aws
  - devops
---

## Overview

This guide covers commonly used Linux administration commands, essential `vi` editor operations, network troubleshooting, and a step-by-step process for increasing an AWS EBS volume and extending the space available to Linux.

Commands may vary slightly between distributions. Examples use a Bash shell and assume you have the required permissions. Use `sudo` only for commands that need administrative access.

## Essential Linux Commands

### Navigation and Files

| Command | Usage |
| --- | --- |
| `pwd` | Print the current working directory. |
| `ls -lah` | List files, including hidden files, with readable sizes and details. |
| `cd /path/to/dir` | Change to a directory. |
| `mkdir -p /path/to/dir` | Create a directory and any missing parent directories. |
| `cp -a source destination` | Copy files or directories while preserving common attributes. |
| `mv source destination` | Move or rename a file or directory. |
| `less /var/log/syslog` | Read a file one screen at a time; press `q` to exit. |
| `grep -n "error" /var/log/syslog` | Find matching lines and show their line numbers. |
| `find /var/log -type f -name "*.log"` | Find log files under a directory. |

Review paths carefully before using commands that modify or remove files.

### Processes, Storage, and Services

| Command | Usage |
| --- | --- |
| `df -hT` | Show filesystem capacity, usage, and filesystem type. |
| `du -sh /var/log` | Show the total size of a directory. |
| `free -h` | Show memory and swap usage. |
| `uptime` | Show how long the system has been running and its load averages. |
| `ps -ef` | List running processes. |
| `top` | Monitor processes and resource usage interactively; press `q` to exit. |
| `systemctl status nginx` | Check the status of a systemd service. |
| `sudo systemctl restart nginx` | Restart a service after verifying the impact. |
| `journalctl -u nginx --since "1 hour ago" --no-pager` | Read recent logs for a service. |

Replace `nginx` with the service name on your system. For example, use `systemctl list-units --type=service` to list loaded services.

## Editing Files with vi

Open or create a file with:

```bash
vi filename.conf
```

`vi` has different modes. Press **Esc** to return to Normal mode before entering a command.

| Keys or command | Action |
| --- | --- |
| `i` | Insert text before the cursor. |
| `a` | Insert text after the cursor. |
| `o` | Open a new line below the current line and start inserting. |
| `Esc` | Return to Normal mode. |
| `h`, `j`, `k`, `l` | Move left, down, up, and right. Arrow keys also work in most terminals. |
| `dd` | Delete the current line. |
| `yy` | Copy the current line. |
| `p` | Paste after the cursor or below the current line. |
| `u` | Undo the last change. |
| `/pattern` then `Enter` | Search forward for `pattern`; press `n` for the next match and `N` for the previous match. |
| `?pattern` then `Enter` | Search backward for `pattern`. |
| `:s/old/new/` | Replace the first match on the current line. |
| `:s/old/new/g` | Replace every match on the current line. |
| `:%s/old/new/g` | Replace every match in the file. |
| `:%s/old/new/gc` | Confirm each replacement across the file. |
| `:10,20s/old/new/gc` | Confirm replacements on lines 10 through 20. |
| `:set number` | Show line numbers. |
| `:w` | Save the file. |
| `:wq` | Save and exit. |
| `:q` | Exit if there are no unsaved changes. |
| `:q!` | Exit without saving changes. |

### Find and Replace a Value

To find a value, press **Esc**, type `/old_value`, and press **Enter**. Press `n` to move to the next match or `N` to move to the previous one.

To replace a value throughout the file and review each match before changing it:

```vim
:%s/old_value/new_value/gc
```

At each prompt, press `y` to replace the match, `n` to skip it, `a` to replace all remaining matches, or `q` to stop. If you have checked the value and want to replace every match without prompts, use `:%s/old_value/new_value/g`. The `g` flag means all matches on each line; `%` means all lines in the file.

If the text contains `/`, choose another delimiter, such as `#`:

```vim
:%s#old/path#new/path#gc
```

Before editing a system configuration file, consider making a backup:

```bash
sudo cp -a /etc/example.conf /etc/example.conf.bak
sudo vi /etc/example.conf
```

Replace the example path with the file you intend to edit.

## Network Troubleshooting

Start by checking the interface addresses and routing table:

```bash
ip -br address
ip route
```

Check listening TCP and UDP sockets:

```bash
sudo ss -tulpn
```

Check name resolution and basic connectivity:

```bash
getent hosts example.com
ping -c 4 1.1.1.1
curl -I --max-time 10 https://example.com
```

- `getent hosts` checks whether the system can resolve a hostname.
- `ping` sends four ICMP echo requests; a lack of replies alone does not prove a host is down because ICMP may be blocked.
- `curl -I` requests HTTP response headers and applies a 10-second timeout.

To test whether a specific TCP port is reachable, use `nc` if it is installed:

```bash
nc -vz example.com 443
```

This tests connectivity to the specified host and port; it does not diagnose every firewall or application issue.

## Increase an AWS EBS Volume

Increasing an EBS volume has two parts: increase the volume size in AWS, then expand the partition and filesystem (if present) inside the instance. The larger disk is not fully usable until the Linux-side steps are complete.

> **Before you begin:** Confirm the AWS account, Region, instance, and volume ID. Create and verify a snapshot or other suitable backup, and consider application consistency requirements. EBS volumes can be increased, but not reduced in place. Increasing a volume may also increase storage charges. Never format an existing data volume as part of a resize.

### 1. Identify the Volume and Current Layout

On the Linux instance, inspect disks, partitions, filesystems, and mount points:

```bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
df -hT
```

On Nitro-based instances, EBS devices often appear as NVMe devices such as `/dev/nvme1n1`. Match the Linux device to the EBS volume using the AWS console or the instance's `/dev/disk/by-id` links; do not assume the device name.

If you use the AWS CLI, confirm the account and inspect the volume before changing it:

```bash
aws sts get-caller-identity
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0 \
  --region us-east-1 \
  --query 'Volumes[0].{SizeGiB:Size,State:State,AZ:AvailabilityZone,Attachments:Attachments}' \
  --output table
```

Replace the sample volume ID and Region with the verified values.

### 2. Create and Wait for a Snapshot

The following AWS CLI commands create a snapshot and wait for it to complete:

```bash
VOL_ID=vol-0123456789abcdef0
REGION=us-east-1

SNAPSHOT_ID=$(aws ec2 create-snapshot \
  --volume-id "$VOL_ID" \
  --description "Before EBS volume resize" \
  --region "$REGION" \
  --query SnapshotId \
  --output text)

echo "$SNAPSHOT_ID"
aws ec2 wait snapshot-completed \
  --snapshot-ids "$SNAPSHOT_ID" \
  --region "$REGION"
```

For applications that write data continuously, follow the application's backup or quiescing procedure before taking the snapshot.

### 3. Increase the EBS Volume Size

Use the AWS CLI or the EC2 console to set a new size in GiB. The `--size` value is the **new total size**, not the number of GiB to add.

```bash
aws ec2 modify-volume \
  --volume-id "$VOL_ID" \
  --size 100 \
  --region "$REGION"
```

Check the modification state:

```bash
aws ec2 describe-volumes-modifications \
  --volume-ids "$VOL_ID" \
  --region "$REGION" \
  --query 'VolumesModifications[0].{State:ModificationState,Progress:Progress}' \
  --output table
```

Wait until the change is available, then confirm that Linux sees the increased device size:

```bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
```

### 4. Extend the Partition, If the Disk Has One

If `lsblk` shows a partition on the resized disk—for example, `/dev/nvme1n1p1`—extend that partition. In this example, the disk is `/dev/nvme1n1` and the partition number is `1`:

```bash
sudo growpart /dev/nvme1n1 1
```

Use the actual disk and partition number from `lsblk`. If `growpart` is not installed, the package is commonly named `cloud-utils-growpart` on Amazon Linux and `cloud-guest-utils` on Ubuntu.

Do not run `growpart` if the filesystem or LVM physical volume uses the whole device without a partition.

### 5. Extend the Filesystem

Check `lsblk -f` and `df -hT` to identify the filesystem and device.

For **ext4** on a partition:

```bash
sudo resize2fs /dev/nvme1n1p1
```

For **XFS**, specify the mounted filesystem's mount point. For a root filesystem mounted at `/`:

```bash
sudo xfs_growfs /
```

If the filesystem is directly on the whole EBS device rather than a partition, use that device path with `resize2fs` for ext4; for XFS, grow the filesystem using its mount point. Use the actual layout identified earlier.

### 6. If the Volume Uses LVM

If the EBS disk contains a partition used as an LVM physical volume, first extend that partition with `growpart`. Then resize the physical volume and logical volume:

```bash
sudo pvresize /dev/nvme1n1p3
sudo lvextend --resizefs --size +20G /dev/VG_NAME/LV_NAME
```

Replace the device, `VG_NAME`, `LV_NAME`, and `+20G` with values appropriate for the system. The `--resizefs` option also grows the filesystem when supported. Review `lsblk`, `pvs`, `vgs`, and `lvs` before running LVM changes.

### 7. Verify the New Capacity

Check both the block-device layout and mounted filesystem capacity:

```bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINTS
df -hT
```

If the filesystem size did not change, stop and re-check the device mapping, partition number, filesystem type, and LVM layout before retrying.

## Key Takeaways

- Use `ip`, `ss`, `getent`, `ping`, and `curl` to investigate common network issues.
- In `vi`, use **Esc** to return to Normal mode, then `:wq` to save and exit.
- An EBS resize requires both a cloud-side volume change and a Linux-side partition/filesystem expansion where applicable.
- Verify the target device and keep a suitable backup before storage changes.
