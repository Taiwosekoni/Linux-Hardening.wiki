| Command                 | Purpose                                |
| ----------------------- | -------------------------------------- |
| `lsblk`                 | Lists drives/partitions                |
| `blkid`                 | Shows filesystem UUIDs/types           |
| `cryptsetup luksFormat` | Initializes LUKS encryption            |
| `cryptsetup luksOpen`   | Unlocks encrypted volume               |
| `mkfs.ext4`             | Formats inside the encrypted container |
| `mount`                 | Mounts the decrypted mapper device     |
| `cryptsetup luksDump`   | Shows LUKS configuration               |

LUKS Encryption Command Cheat Sheet (One-Page)
🧩 1. Essential Commands Overview

Below is the core workflow for setting up, opening, formatting, and verifying a LUKS-encrypted device.

+-----------------------------------------------------------+
|  sudo lsblk                                               |
|    → Check your system disks                              |
+-----------------------------------------------------------+
|  sudo blkid                                               |
|    → Check block IDs (UUIDs)                              |
+-----------------------------------------------------------+
|  sudo cryptsetup -y -v luksFormat /dev/sdb1               |
|    → Set up partition for LUKS encryption                 |
+-----------------------------------------------------------+
|  sudo cryptsetup luksOpen /dev/sdb1 EDCdrive              |
|    → Unlock encrypted partition                           |
+-----------------------------------------------------------+
|  sudo mkfs.ext4 /dev/mapper/EDCdrive -L "Strategos USB"   |
|    → Format inside encrypted container                    |
+-----------------------------------------------------------+
|  sudo mount /dev/mapper/EDCdrive /media/secure-USB        |
|    → Mount decrypted device                               |
+-----------------------------------------------------------+
|  sudo cryptsetup luksDump /dev/sdb1                       |
|    → Check LUKS settings                                  |
+-----------------------------------------------------------+

🧠 2. Command Explanations
🔍 lsblk — View System Disks

Lists disks, partitions, and mount points

Helps identify the correct target device (e.g., /dev/sdb1)

🔎 blkid — Show Device UUIDs

Displays filesystem info & UUIDs

Useful for confirming disk identity before encrypting

🔐 luksFormat — Encrypt the Partition
sudo cryptsetup -y -v luksFormat /dev/sdb1


Initializes LUKS encryption on /dev/sdb1

Warning: This erases all data on the partition

🔓 luksOpen — Unlock Encrypted Partition
sudo cryptsetup luksOpen /dev/sdb1 EDCdrive


Decrypts the LUKS partition

Creates a mapper device: /dev/mapper/EDCdrive

This is where the filesystem will be created

📦 mkfs.ext4 — Format the Encrypted Volume
sudo mkfs.ext4 /dev/mapper/EDCdrive -L "Strategos USB"


Creates an EXT4 filesystem inside the encrypted container

Assigns the label “Strategos USB”

📂 mount — Mount the Decrypted Filesystem
sudo mount /dev/mapper/EDCdrive /media/secure-USB


Makes the encrypted filesystem usable like a normal folder

🧾 luksDump — Inspect LUKS Metadata
sudo cryptsetup luksDump /dev/sdb1


Shows LUKS configuration, including:

Cipher and mode

Key size

PBKDF2 parameters

Active key slots (KM1–KM8)

UUID

📘 3. Quick Summary Table
