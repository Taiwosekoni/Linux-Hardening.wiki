Encryption makes data unreadable without the decryption key. In the scenario where an adversary has complete physical access to your laptop, for instance, by stealing it, we want to ensure that it won’t be of any use to them. A disk drive full of encrypted data should be as good as a damaged one.

There are various software systems and tools that provide encryption to Linux systems. Since many modern Linux distributions ship with LUKS (Linux Unified Key Setup), let’s cover it in more detail.

When a partition is encrypted with LUKS, the disk layout would look as shown in the figure below.

LUKS disk layout: LUKS Partition Header, KM1, KM2, ..., KM8, Bulk Data

We have the following fields:

LUKS phdr: It stands for LUKS Partition Header. LUKS phdr stores information about the UUID (Universally Unique Identifier), the used cipher, the cipher mode, the key length, and the checksum of the master key.
KM: KM stands for Key Material, where we have KM1, KM2, …, KM8. Each key material section is associated with a key slot, which can be indicated as active in the LUKS phdr. When the key slot is active, the associated key material section contains a copy of the master key encrypted with a user's password. In other words, we might have the master key encrypted with the first user's password and saved in KM1, encrypted with the second user's password and saved in KM2, and so on.
Bulk Data: This refers to the data encrypted by the master key. The master key is saved and encrypted by the user's password in a key material section.

LUKS reuses existing block encryption implementations. The pseudocode to encrypt data uses the following syntax:

enc_data = encrypt(cipher_name, cipher_mode, key, original, original_length)

As we can see, LUKS works with different ciphers and cipher modes. Original refers to the plaintext data of length, original_length. The user-supplied password is used to derive the encryption key; the key is derived using password-based key derive function 2 (PBKDF2).

key = PBKDF2(password, salt, iteration_count, derived_key_length)

Using a salt with a hash function repeating an iteration count ensures that the resulting key is secure enough for encryption. For more information, you might want to refer to the [Introduction to Cryptography](https://tryhackme.com/room/cryptographyintro) room.

Similarly, to decrypt data and restore the original plaintext, LUKS uses the following syntax:

original = decrypt(cipher_name, cipher_mode, key, enc_data, original_length)

Most distributions let you encrypt a drive using a graphical interface. However, if you would like to set up LUKS from the command line, the steps are along these lines:

Install cryptsetup-luks. (You can issue apt install cryptsetup, yum install cryptsetup-luks or dnf install cryptsetup-luks for Ubuntu/Debian, RHEL/Cent OS, and Fedora, respectively.)
Confirm the partition name using fdisk -l, lsblk or blkid. (Create a partition using fdisk if necessary.)
Set up the partition for LUKS encryption: cryptsetup -y -v luksFormat /dev/sdb1. (Replace /dev/sdb1 with the partition name you want to encrypt.)
Create a mapping to access the partition: cryptsetup luksOpen /dev/sdb1 EDCdrive.
Confirm mapping details: ls -l /dev/mapper/EDCdrive and cryptsetup -v status EDCdrive.
Overwrite existing data with zero: dd if=/dev/zero of=/dev/mapper/EDCdrive.
Format the partition: mkfs.ext4 /dev/mapper/EDCdrive -L "Strategos USB".
Mount it and start using it like a usual partition: mount /dev/mapper/EDCdrive /media/secure-USB.
In the terminal below, we show a real example of encrypting a USB flash memory that initially has one partition at /dev/sdb1 in NTFS format.

sudo lsblk ------ to check your system disk
sudo blkid ------- to know your blk id
sudo cryptsetup -y -v luksFormat /dev/sdb1 --- to set up partition for LUKS encryption
sudo cryptsetup luksOpen /dev/sdb1 EDCdrive 
sudo mkfd.ext4 /dev/mapper/EDCdrive -L "Strategos USB"
sudo mount /dev/mapper/EDCdrive /media/secure-USB 
cryptsetup luksDump /dev/sdb1 ----- to check LUKS settings

<html>
<body>
<!--StartFragment--><html><head></head><body>
Command | Purpose
-- | --
lsblk | Lists drives/partitions
blkid | Shows filesystem UUIDs/types
cryptsetup luksFormat | Initializes LUKS encryption
cryptsetup luksOpen | Unlocks encrypted volume
mkfs.ext4 | Formats inside the encrypted container
mount | Mounts the decrypted mapper device
cryptsetup luksDump | Shows LUKS configuration

</body></html><!--EndFragment-->
</body>
</html>


