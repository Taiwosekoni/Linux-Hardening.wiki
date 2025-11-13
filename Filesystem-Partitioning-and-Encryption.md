# 🔐 LUKS Disk Encryption Cheat Sheet (One-Page)

## 🧩 1. LUKS Disk Layout

```
+------------------------------------------------------------+
| LUKS Header (metadata: UUID, cipher, mode, MK checksum)   |
+-------------------+-------------------+--------------------+
| KM1               | KM2               | ... up to KM8      |
| (MK encrypted     | (MK encrypted     | (multiple passwords|
| with Password 1)  | with Password 2)  | allowed)           |
+-------------------+-------------------+--------------------+
| Bulk Encrypted Data (encrypted with Master Key)           |
+------------------------------------------------------------+
```

---

## 🔑 2. Key Concepts

### Master Key (MK)
- Randomly generated
- Encrypts the entire disk
- Stored encrypted in KM1–KM8

### User Password
- Unlocks a KM slot → reveals master key  
- Does NOT encrypt the disk directly

### PBKDF2 Function
```
DerivedKey = PBKDF2(password, salt, iteration_count, key_length)
```

Adds salt + heavy iterations → stops brute forcing.

---

## 🧠 3. LUKS Header Contains
- UUID  
- Cipher (AES)  
- Cipher Mode (XTS-plain64)  
- Key length  
- Key slot table  
- Master key checksum  

---

## 🔐 4. Encryption / Decryption Flow

### Encryption
1. User enters password  
2. PBKDF2 derives key  
3. Derived key decrypts master key  
4. Master key encrypts disk blocks  

### Decryption
Same steps reversed.

---

## 🛠️ 5. Essential LUKS Commands

### Install cryptsetup
```bash
sudo apt install cryptsetup
```

### View partitions
```bash
fdisk -l
lsblk
blkid
```

### Format partition with LUKS
```bash
sudo cryptsetup -y -v luksFormat /dev/sdb1
```

### Open (unlock) partition
```bash
sudo cryptsetup luksOpen /dev/sdb1 secureDrive
```

### Check status
```bash
sudo cryptsetup -v status secureDrive
```

### Overwrite mapped device (optional)
```bash
sudo dd if=/dev/zero of=/dev/mapper/secureDrive
```

### Create filesystem
```bash
sudo mkfs.ext4 /dev/mapper/secureDrive
```

### Mount filesystem
```bash
sudo mount /dev/mapper/secureDrive /mnt/secure
```

---

## 🗝️ 6. Key Slot Management

### Add password
```bash
sudo cryptsetup luksAddKey /dev/sdb1
```

### Remove password
```bash
sudo cryptsetup luksRemoveKey /dev/sdb1
```

### Show key slot info
```bash
sudo cryptsetup luksDump /dev/sdb1
```

---

## 🛡️ 7. Best Practices

- Use strong 12–16+ char password  
- Increase PBKDF2 iterations  
- Back up LUKS header:
```bash
sudo cryptsetup luksHeaderBackup --header-backup-file header.img /dev/sdb1
```
- Encrypt swap as well  
- Wipe drive with random data before setup  

---

## ⚠️ 8. Common Mistakes

| Mistake | Danger |
|--------|--------|
| No header backup | Permanent data loss if header corrupts |
| Weak password | PBKDF2 can't save you |
| Unencrypted swap | Sensitive data exposure |
| Not overwriting old data | Attackers can analyze old sectors |

---

## 🧯 9. Troubleshooting

| Issue | Fix |
|-------|-----|
| Wrong password | Try another key slot |
| "Device busy" | Unmount first |
| Slow unlock | Reduce PBKDF2 iteration count or use
