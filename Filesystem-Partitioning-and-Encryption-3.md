| Command                 | Purpose                                |
| ----------------------- | -------------------------------------- |
| `lsblk`                 | Lists drives/partitions                |
| `blkid`                 | Shows filesystem UUIDs/types           |
| `cryptsetup luksFormat` | Initializes LUKS encryption            |
| `cryptsetup luksOpen`   | Unlocks encrypted volume               |
| `mkfs.ext4`             | Formats inside the encrypted container |
| `mount`                 | Mounts the decrypted mapper device     |
| `cryptsetup luksDump`   | Shows LUKS configuration               |
