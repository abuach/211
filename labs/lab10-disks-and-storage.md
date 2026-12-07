# Lab 10: Disks and Storage

**Day 10 · 50-minute class (about 40 minutes of lab work)**

> **The big idea:** In Lab 8 you learned the 3-2-1 backup rule, and then you broke it: your backups live in `/backups`, on the **same disk** as the files they protect. If that disk dies, everything is gone. Riverbend just bought a second disk, and today you'll install it. In Windows you'd open **Disk Management**, initialize the disk, create a volume, format it as NTFS and give it a drive letter. Linux has the same steps, with one big difference: **there are no drive letters.** A new disk appears as a **folder** in the one big tree that starts at `/`.

### What you'll do today
1. Add a second disk to your VM
2. Find it, partition it and format it
3. **Mount** it as the new home of `/backups`, and make that survive a reboot
4. Handle the most common storage emergency: **a full disk**

### Windows ↔ Linux

| Windows | Linux |
|---|---|
| Disk Management | `lsblk`, `parted`, `mkfs`, `mount` |
| Disk 0, Disk 1 | `/dev/sda`, `/dev/sdb` (their partitions are `sda1`, `sda2`, …) |
| Initialize Disk (GPT) | `parted /dev/sdb mklabel gpt` |
| New Simple Volume | `parted /dev/sdb mkpart …` |
| Format as NTFS, with a volume label | `mkfs.ext4 -L backups /dev/sdb1` |
| Assign drive letter `D:` | **Mount** it on a folder: `mount /dev/sdb1 /backups` |
| The drive is there again after a restart | One line in `/etc/fstab` |
| *This PC* (free space on each drive) | `df -h` |
| Folder Properties → Size, or WinDirStat | `du -sh` |
| Extend Volume | `lvextend` (⭐ Challenge) |

> 💡 Windows can do this too: Disk Management can mount a volume into an empty NTFS **folder** instead of a drive letter. On Windows that's rare. On Linux it's the only way.

### Before you start
1. Start your VM and connect with SSH.
2. **Update the lab tool.** It has new checks for today:
   ```bash
   sudo lab update
   ```
3. Check that your Lab 8 backups are there:
   ```bash
   ls -lh /backups
   ```
   You should see some `company-….tar.gz` files. No files? Run `sudo /usr/local/sbin/backup-company.sh` once.

---

## Part A: Add a second disk (≈6 min)

A real server gets a new disk by opening the case. Yours is a VM, so you'll add a **virtual** disk in Proxmox.

1. Shut the server down from your SSH window:
   ```bash
   sudo poweroff
   ```
   Your SSH connection closes. That's expected.
2. In Proxmox, select your VM (`cptr211-yourusername-u26.04s`). Wait until it shows as **stopped** (the green ▶ on its icon goes away).
3. Click **Hardware** → **Add** → **Hard Disk**, and set:

   | Setting | Value |
   |---|---|
   | **Bus/Device** | **SATA**, **1** |
   | **Storage** | `zfs-storage` |
   | **Disk size (GiB)** | **10** |

   Leave everything else as it is and click **Add**. A new line, **Hard Disk (sata1)**, appears.
   - Already see a 10G **Hard Disk (sata1)** before you start? Your instructor added it for you. Skip to step 4.
   - **Add** is greyed out, or you get *"Permission check failed"*? Tell your instructor. They'll add the disk for you.
4. **Take a snapshot:** **Snapshots** → **Take Snapshot** → name it **`lab10-new-disk`**. Today you'll edit a file the server reads every time it boots. If you get it wrong, this snapshot is your undo button.
5. Click **▶ Start**, wait about 30 seconds, and connect with SSH again.

---

## Part B: Find the new disk (≈4 min)

6. List the server's disks (Linux calls them **block devices**):
   ```bash
   lsblk
   ```
   ```
   NAME                      SIZE TYPE MOUNTPOINTS
   sda                        32G disk
   ├─sda1                      1G part /boot/efi
   ├─sda2                      2G part /boot
   └─sda3                     29G part
     └─ubuntu--vg-ubuntu--lv   15G lvm  /
   sdb                        10G disk
   sr0                      1024M rom
   ```
   Your sizes may be a little different. Ignore any `loop` lines.

   | Name | What it is | Windows version |
   |---|---|---|
   | `sda` | The 32 GB **system disk** | Disk 0 |
   | `sda1`, `sda2`, `sda3` | Its **partitions** | The boxes on Disk 0 in Disk Management |
   | `ubuntu--vg-ubuntu--lv` | The volume where `/` lives (see the ⭐ Challenge) | `C:` |
   | `sdb` | **The new disk:** 10 GB, nothing under it, not mounted | Disk 1, *Unallocated* |
   | `sr0` | The CD/DVD drive (empty) | The DVD drive |

   ⚠️ **Make sure `sdb` is the 10G disk with nothing under it.** If your new disk has a different name, use that name everywhere below instead of `sdb`. Formatting the wrong disk would erase your server.

7. See how full the disks are:
   ```bash
   df -h
   ```
   Find the line that ends in **`/`**. The `Size`, `Used`, `Avail` and `Use%` columns are like a drive's pie chart in File Explorer. `sdb` isn't listed at all. It has no file system yet, so there's nothing on it to use.

8. Which disk are your backups on right now?
   ```bash
   df -h /backups
   ```
   The same one as `/`. **Same disk as the data.** That's what you're about to fix.

---

## Part C: Partition, format and mount (≈10 min)

These are the same three steps as Disk Management's *Initialize Disk* → *New Simple Volume* → *Format*.

9. **Partition** the disk. `parted` is a partition tool, like Disk Management but typed:
   ```bash
   sudo apt install -y parted
   sudo parted /dev/sdb --script mklabel gpt mkpart backups ext4 0% 100%
   lsblk /dev/sdb
   ```
   | Part | Meaning | Windows |
   |---|---|---|
   | `mklabel gpt` | Set the disk up with a GPT partition table | *Initialize Disk → GPT* |
   | `mkpart backups ext4 0% 100%` | Make one partition named `backups` that uses the whole disk | *New Simple Volume*, maximum size |

   `lsblk` now shows **`sdb1`** under `sdb`: your new partition.

10. **Format** the partition with **ext4** (Linux's usual file system, like NTFS) and give it the label **`backups`**:
    ```bash
    sudo mkfs.ext4 -L backups /dev/sdb1
    ```
    It prints a few lines and ends with `done`.

11. **Mount** it on a test folder. In Windows a new volume gets a drive letter. In Linux you pick an empty **folder**, and the disk appears *inside* it:
    ```bash
    sudo mkdir /mnt/newdisk
    sudo mount /dev/sdb1 /mnt/newdisk
    df -h /mnt/newdisk
    ls /mnt/newdisk
    ```
    `df` shows about 10G, on `/dev/sdb1`. Inside you'll find **`lost+found`**. Every ext4 file system has one: it's where repair tools put pieces of damaged files. Leave it alone.

12. Prove that files really go onto the new disk:
    ```bash
    sudo touch /mnt/newdisk/hello.txt
    ls /mnt/newdisk
    sudo umount /mnt/newdisk
    ls /mnt/newdisk
    ```
    After **`umount`** (yes, spelled without the first "n"), `hello.txt` seems to vanish. It's still on the disk, but the disk is no longer connected to that folder, like a USB drive you've ejected. You'll see `hello.txt` again in a minute.

---

## Part D: Move `/backups` to the new disk (≈12 min)

13. Move the old backups out of the way, and make an empty `/backups` folder for the new disk:
    ```bash
    sudo mv /backups /backups-old
    sudo mkdir /backups
    ```
    > 🤔 Why not mount straight on top of the old `/backups`? Anything already in a folder gets **hidden** underneath a disk mounted there. Those files would still take up space on `sda`, and you couldn't see them.

14. **Mount it at every boot.** The list of disks Linux mounts at startup is the file **`/etc/fstab`** (**f**ile **s**ystem **tab**le). Make a backup copy first, as you did with `smb.conf`:
    ```bash
    sudo cp /etc/fstab /etc/fstab.bak
    sudo nano /etc/fstab
    ```
    Go to the **very bottom** and add this line:
    ```
    LABEL=backups  /backups  ext4  defaults,nofail  0  2
    ```
    Save (**Ctrl + O**, **Enter**) and exit (**Ctrl + X**).

    | Column | Meaning |
    |---|---|
    | `LABEL=backups` | **Which disk:** the one labeled `backups` (step 10). A label never changes. A name like `sdb` can change when you add more disks. |
    | `/backups` | **Where** to mount it |
    | `ext4` | The file system type |
    | `defaults,nofail` | Normal settings. **`nofail`** means: if this disk is ever missing, **boot anyway** instead of stopping. |
    | `0` | Don't use the old `dump` backup tool on it |
    | `2` | Check this disk for errors at boot, after the system disk |

    ⚠️ **Don't change the other lines!** They mount your system disk. A typo there can stop the server from booting.

15. Check your typing, then mount everything listed in `fstab`:
    ```bash
    sudo systemctl daemon-reload
    sudo findmnt --verify
    sudo mount -a
    df -h /backups
    ```
    - `findmnt --verify` checks `fstab` for mistakes. If it reports an **error** on your line, fix the line in nano.
    - `mount -a` mounts **a**ll of `fstab`. No output means success.
    - `df -h /backups` should now show **`/dev/sdb1`**, about 10G: a different disk from `/`. 🎉

16. Copy the old backups onto the new disk. `-a` (**a**rchive) keeps each file's owner, permissions and date:
    ```bash
    sudo cp -a /backups-old/. /backups/
    ls -lh /backups
    ```
    You should see your `company-….tar.gz` files, `lost+found`, and `hello.txt` from step 12. Delete the test file:
    ```bash
    sudo rm /backups/hello.txt
    ```

17. Compare the old and new folders. When the sizes match (the new one may be a few KB bigger because of `lost+found`), delete the old one:
    ```bash
    sudo du -sh /backups-old /backups
    sudo rm -r /backups-old
    ```

18. **The real test: reboot.** A disk that doesn't come back after a reboot is the classic beginner mistake.
    ```bash
    sudo reboot
    ```
    Wait about 30 seconds, connect with SSH again, and run:
    ```bash
    df -h /backups
    ```
    Still **`/dev/sdb1`**? ✅ If not, see 🛠️ Troubleshooting.

19. Make sure new backups land on the new disk:
    ```bash
    sudo /usr/local/sbin/backup-company.sh
    ls -lh /backups
    ```
    Your Lab 8 script and cron job **didn't need any changes.** They still write to `/backups`, and `/backups` now *is* the new disk. That's the advantage of mounting disks into folders instead of giving them letters.

---

## Part E: 🔥 Help desk: "The server is out of space!" (≈8 min)

A full disk is one of the most common server emergencies. Programs crash, logs stop, nobody can save files, and sometimes nobody can even log in.

20. Create the emergency:
    ```bash
    sudo lab fill
    ```

21. 🎫 **Ticket:** *"I can't save anything on the server. It says 'No space left on device.'"* Confirm it:
    ```bash
    df -h /
    ```
    Look at **Use%**.

22. **Find what's using the space.** `du` (**d**isk **u**sage) adds up the size of each folder. Start at the top and follow the biggest folder down:
    ```bash
    sudo du -xh --max-depth=1 / 2>/dev/null | sort -h
    ```
    | Part | Meaning |
    |---|---|
    | `-x` | Stay on this disk (skip `/backups`, which is on the other disk now) |
    | `-h` | **H**uman-friendly sizes: K, M, G |
    | `--max-depth=1` | Show only one level of folders |
    | `2>/dev/null` | Hide error messages |
    | `\| sort -h` | Sort by size: the **biggest is last** |

    The last line is the total for `/`. The line above it is the biggest folder. Run the same command on **that** folder (replace the `/` after `--max-depth=1` with it, for example `/var`). Repeat until you find the culprit.
    > 💡 Shortcut: `sudo find / -xdev -size +1G` lists every file bigger than 1 GB.

23. **Look before you delete.** List the folder with `sudo ls -lh <folder>`, and peek at the start of the file with `sudo head <file>`. What is it? Is it safe to delete? (Think back to Ticket 6 in Lab 9.)

24. Delete it and check that the space is back:
    ```bash
    sudo rm <the file>
    df -h /
    ```

> 🤔 In real life, deleting the file isn't the end. Ask **why** the disk filled up, or it will happen again next week. A log that grows forever needs **log rotation** (the `logrotate` tool). That's Linux's version of an Event Viewer log's *Maximum log size* setting.

---

## ✅ Check your work

```bash
lab check 10
```
(Like `lab check 8`, this runs your backup script once, so you'll get one extra backup file.)

Then run the final check of the whole unit:
```bash
lab check all
```

---

## ✅ What to submit

1. A **screenshot** of `lab check 10` with everything passing
2. A **screenshot** of `lsblk` and `df -h`
3. Answers to these questions:
   1. Your Lab 8 cron job writes to `/backups`. Why didn't you have to change it today? If the new disk had become drive `D:` on a Windows server, what would you have had to change?
   2. Why does the `fstab` line say `LABEL=backups` instead of `/dev/sdb1`?
   3. What does `nofail` do? What could happen without it if the backup disk died?
   4. Your "second disk" is a virtual disk stored on the same Proxmox servers as your first disk. Does it really protect Riverbend? Which part of the 3-2-1 rule is still missing, and how would you add it?
   5. List the commands you used to find the file that filled the disk. Which Windows tool would you use for the same job?

---

## ⭐ Challenge (optional, or at home)

- **Use the rest of your system disk.** Compare the size of `sda3` with the size of `/` in `lsblk`. Ubuntu's installer often uses only about **half** of the system disk for `/` and keeps the rest free. See the free space with `sudo vgs` (the `VFree` column). Then grow `/` into it, just like *Extend Volume* in Disk Management:
  ```bash
  sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
  df -h /
  ```
  (`-r` also resizes the file system, so you can use the new space right away.)
- **Lock up the backups.** Run `ls -l /backups`. Who can read the backup files? They contain HR's confidential folder! Fix it with `sudo chmod 700 /backups`, then test it: `ls /backups` (denied) and `sudo ls /backups` (works).
- **Build a mirror (RAID 1).** Shut down, add **two** more 5 GB SATA disks (`sata2`, `sata3`), and start up again. Then:
  ```bash
  sudo apt install -y mdadm
  sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdc /dev/sdd
  cat /proc/mdstat
  ```
  "Break" one disk with `sudo mdadm /dev/md0 --fail /dev/sdc`, look at `/proc/mdstat` again (`[U_]` means one disk is down), then repair it with `sudo mdadm /dev/md0 --remove /dev/sdc` and `sudo mdadm /dev/md0 --add /dev/sdc`, and watch it rebuild. This is what *Storage Spaces* (two-way mirror) does in Windows.

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `lsblk` doesn't show `sdb` | In Proxmox, check **Hardware** for **Hard Disk (sata1)**. If it's there but shown in color (a *pending* change), the VM wasn't fully stopped when you added it. Click **Shutdown** at the top of Proxmox, wait until it's stopped, then **Start**. |
| `parted: command not found` | Run `sudo apt install -y parted` |
| `Error: Partition(s) on /dev/sdb are being used` | It's mounted. Run `sudo umount /dev/sdb1` and try again. |
| `mount: … special device /dev/sdb1 does not exist` | The partition step didn't work. Check with `lsblk /dev/sdb`, then redo step 9. |
| `mount: … can't find LABEL=backups` | The label is wrong or missing. Check with `sudo blkid /dev/sdb1`. Set it with `sudo e2label /dev/sdb1 backups` |
| `mount -a` says *"your fstab has been modified, but systemd still uses the old version"* | Run `sudo systemctl daemon-reload`, then `sudo mount -a` again. |
| `df -h /backups` still shows the same disk as `/` | The disk isn't mounted. Run `sudo mount -a` and read the error. Compare your `fstab` line with step 14, letter by letter. |
| `mv: cannot move '/backups' … Device or resource busy` | Your terminal is *inside* `/backups`. Run `cd` to go home, then try again. |
| The server doesn't come back after the reboot, or the Proxmox console says **emergency mode** | A mistake in `/etc/fstab`. In Proxmox, roll back to the **`lab10-new-disk`** snapshot (your VM → **Snapshots** → select it → **Rollback**), start the VM, and redo Parts C and D carefully. |
| `sudo lab fill`: *Unknown command* | Your lab tool is old. Run `sudo lab update`. |
| `du` takes forever or prints lots of errors | Make sure you typed `-x` and `2>/dev/null`. |
