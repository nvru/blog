+++
title = "Arch Linux: LUKS2 + Btrfs Guide"
date = "2026-11-12"
author = "nvru"
description = "A step-by-step guide for installing Arch Linux with LUKS2 full-disk encryption and Btrfs subvolumes."
tags = ["archlinux", "linux", "luks", "btrfs"]
draft = false
+++

A complete guide for installing Arch Linux with **LUKS2 full-disk encryption** and a **Btrfs subvolume layout** that is compatible with snapshot tools such as Timeshift.

---

## 1. Disk Identification & Partitioning

Identify the target block device:

```bash
lsblk
```

Partition the disk with `fdisk` (or `cfdisk` for a TUI):

```bash
fdisk /dev/sdX
```

### Partition Scheme (UEFI)

Create a GPT partition table:

- `g` — create a new GPT partition table.
- `n` — create partition `1`, the EFI system partition (ESP). Accept the default first sector and use `+200M` (128M–1G is sufficient).
  - Wipe the signature if prompted: `Y`.
  - Set the type with `t` -> `1` (EFI System).
- `n` — create partition `2`, the boot partition. Accept the default first sector and use `+2G` (1G minimum, 2G recommended).
  - Wipe the signature if prompted: `Y`.
  - Set the type with `t` -> `20` (Linux filesystem).
- `n` — create partition `3`, the root partition. Accept the default first and last sectors to use the remaining space.
  - Set the type with `t` -> `20` (Linux filesystem).
- `w` — write the changes and exit.

> **Note:** This guide targets UEFI. On BIOS/MBR, skip the ESP, create a boot partition instead, encrypt `/dev/sdX2`, and install the `grub` package with `grub-install /dev/sdX`.

---

## 2. Encryption & File System Creation

Encrypt the root partition (`/dev/sdX3`) with LUKS2:

```bash
cryptsetup luksFormat --type luks2 -y /dev/sdX3
```

Confirm the overwrite prompt by typing `YES` in all caps.

> **Note:** Because `/boot` is a separate unencrypted ext4 partition, GRUB only reads the kernel and initramfs from it. The initramfs unlocks the LUKS2 container, so GRUB does not need native LUKS2 support.

Open the encrypted volume as `Arch` (the mapper name can be changed):

```bash
cryptsetup open /dev/sdX3 Arch
```

Format the partitions:

```bash
# EFI system partition (UEFI only)
mkfs.vfat -F32 -n EFI /dev/sdX1

# Boot partition
mkfs.ext4 -L BOOT /dev/sdX2

# Encrypted root partition
mkfs.btrfs -L Arch /dev/mapper/Arch
```

---

## 3. Btrfs Subvolume Layout

Mount the root Btrfs volume and create the subvolumes. The `@` prefix keeps the layout compatible with snapshot tools such as **Timeshift**:

```bash
mount /dev/mapper/Arch /mnt

btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@opt
btrfs subvolume create /mnt/@cache
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@libvirt
btrfs subvolume create /mnt/@podman
btrfs subvolume create /mnt/@docker

umount /mnt
```

---

## 4. Subvolume Mounts & Mount Options

Select the options that match the target disk. Use only one set:

**SSD:**

```bash
BTRFS_OPTS="rw,noatime,compress=zstd:1,discard=async,ssd,space_cache=v2"
```

**HDD:**

```bash
BTRFS_OPTS="rw,noatime,autodefrag,compress=zstd:1,space_cache=v2"
```

_Reference:_ [Btrfs Mount Options Documentation](https://btrfs.readthedocs.io/en/latest/ch-mount-options.html)

Create the mount points and mount the subvolume hierarchy:

```bash
# Root subvolume
mount -o "$BTRFS_OPTS,subvol=@" /dev/mapper/Arch /mnt

# Mount points for the remaining subvolumes
mkdir -p /mnt/{home,opt,var/log,var/cache,var/lib/libvirt,var/lib/containers,var/lib/docker}

mount -o "$BTRFS_OPTS,subvol=@home" /dev/mapper/Arch /mnt/home
mount -o "$BTRFS_OPTS,subvol=@opt" /dev/mapper/Arch /mnt/opt
mount -o "$BTRFS_OPTS,subvol=@log" /dev/mapper/Arch /mnt/var/log
mount -o "$BTRFS_OPTS,subvol=@cache" /dev/mapper/Arch /mnt/var/cache
mount -o "$BTRFS_OPTS,subvol=@libvirt" /dev/mapper/Arch /mnt/var/lib/libvirt
mount -o "$BTRFS_OPTS,subvol=@podman" /dev/mapper/Arch /mnt/var/lib/containers
mount -o "$BTRFS_OPTS,subvol=@docker" /dev/mapper/Arch /mnt/var/lib/docker

# EFI system partition (UEFI only)
mkdir -p /mnt/efi
mount -o rw,noatime /dev/sdX1 /mnt/efi

# Boot partition
mkdir -p /mnt/boot
mount -o rw,noatime /dev/sdX2 /mnt/boot
```

Verify the mounts:

```bash
lsblk -f
```

---

## 5. Base System Bootstrap

Optionally, rank the mirrors before installing. Back up the default mirror list first:

```bash
cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bak
```

Then install and run one of the following tools.

**reflector:**

```bash
pacman -Sy reflector
reflector --save /etc/pacman.d/mirrorlist --protocol https --latest 7 --sort rate
```

**rate-mirrors:**

```bash
pacman -Sy rate-mirrors
rate-mirrors --allow-root arch | tee /etc/pacman.d/mirrorlist
```

Bootstrap the base system (`linux` and `linux-lts` provide the latest stable and LTS kernels):

```bash
pacstrap -K /mnt base linux-lts linux-lts-headers linux linux-headers linux-firmware cryptsetup btrfs-progs vim
```

---

## 6. File System Table

Generate the table automatically from the current mounts:

```bash
genfstab -U /mnt > /mnt/etc/fstab
```

To create the table manually, export the partition UUIDs first. The heredoc below uses the `BTRFS_OPTS` value from section 4, so re-export it if you opened a new shell:

```bash
# UEFI: ESP is /dev/sdX1, /boot is /dev/sdX2, LUKS2 is /dev/sdX3
EFI_UUID=$(blkid -s UUID -o value /dev/sdX1)
BOOT_UUID=$(blkid -s UUID -o value /dev/sdX2)
LUKS_UUID=$(blkid -s UUID -o value /dev/sdX3)
ROOT_UUID=$(blkid -s UUID -o value /dev/mapper/Arch)
```

Then write `/mnt/etc/fstab`:

```bash
cat > /mnt/etc/fstab <<EOF
UUID=$ROOT_UUID / btrfs $BTRFS_OPTS,subvol=@ 0 0
UUID=$ROOT_UUID /home btrfs $BTRFS_OPTS,subvol=@home 0 0
UUID=$ROOT_UUID /opt btrfs $BTRFS_OPTS,subvol=@opt 0 0
UUID=$ROOT_UUID /var/cache btrfs $BTRFS_OPTS,subvol=@cache 0 0
UUID=$ROOT_UUID /var/log btrfs $BTRFS_OPTS,subvol=@log 0 0
UUID=$ROOT_UUID /var/lib/libvirt btrfs $BTRFS_OPTS,subvol=@libvirt 0 0
UUID=$ROOT_UUID /var/lib/containers btrfs $BTRFS_OPTS,subvol=@podman 0 0
UUID=$ROOT_UUID /var/lib/docker btrfs $BTRFS_OPTS,subvol=@docker 0 0
UUID=$EFI_UUID /efi vfat defaults,noatime 0 2
UUID=$BOOT_UUID /boot ext4 defaults,noatime 0 2
tmpfs /tmp tmpfs defaults,nosuid,nodev 0 0
EOF
```

> **Note:** The `/efi` entry is UEFI-only. On BIOS, omit it and take `BOOT_UUID` from `/dev/sdX1`.

Enter the new system:

```bash
arch-chroot /mnt bash
```

---

## 7. System Configuration

The following commands run inside the chroot.

### Permissions & System Accounts

```bash
chown root:root /
chmod 755 /
passwd root
```

### Hostname

```bash
echo "Arch" > /etc/hostname
```

### Locales & Timezone

Uncomment your locale in `/etc/locale.gen` (for example `en_US.UTF-8`), save the file, and run:

```bash
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "KEYMAP=us" >> /etc/vconsole.conf
```

Set the timezone:

```bash
ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime
```

### Network Hosts

```bash
cat > /etc/hosts <<EOF
127.0.0.1        localhost
::1              localhost
127.0.1.1        Arch.localdomain Arch
EOF
```

### User Creation & Privilege Escalation

Create the user (replace `<USER>` with the desired name):

```bash
useradd -m -G wheel <USER>
passwd <USER>
```

Optionally, use bash as root's shell:

```bash
chsh -s /bin/bash root
```

#### Option A: Sudo

```bash
pacman -S sudo
EDITOR=vim visudo
```

Uncomment this line in the sudoers file:

```
%wheel ALL=(ALL:ALL) ALL
```

#### Option B: OpenDoas

If you do not want `sudo` on the system, note that some packages, such as `base-devel`, still depend on the `sudo` package. The symlink below lets programs that call `sudo` use `doas` instead:

```bash
ln -s /usr/bin/doas /usr/bin/sudo
```

To keep the symlink in place after package upgrades, add a pacman hook. Ensure `HookDir` is set in `/etc/pacman.conf`:

```ini
HookDir = /etc/pacman.d/hooks/
```

Create the hooks directory and hook file:

```bash
mkdir -p /etc/pacman.d/hooks
nvim /etc/pacman.d/hooks/doas-sudo.hook
```

Paste the following:

```ini
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = sudo

[Action]
Description = Redirect sudo to doas
When = PostTransaction
Exec = /usr/bin/ln -sf /usr/bin/doas /usr/bin/sudo
```

> **Note:** This hook only runs when the `sudo` package is installed or upgraded, not on every package transaction, and it never runs on removal. If a package pulls `sudo` in as a dependency, the hook points it back at `doas`. Remove the hook if you would rather keep the real `sudo` binary.

Then install `opendoas`:

```bash
pacman -S opendoas
```

Create `/etc/doas.conf`:

```bash
cat > /etc/doas.conf <<EOF
permit persist :wheel
EOF
```

Set the correct permissions:

```bash
chown root:root /etc/doas.conf
chmod 0400 /etc/doas.conf
```

---

## 8. Initramfs

Edit `/etc/mkinitcpio.conf` and update `MODULES` and `HOOKS`:

```ini
MODULES=(btrfs)
HOOKS=(base udev autodetect modconf kms keyboard keymap block encrypt filesystems)
```

> **Note:** This guide is udev-based. For a systemd-based initramfs, replace `encrypt` with `sd-encrypt`. `fsck` is omitted because Btrfs handles its own checking. Add `usbhid` and `atkbd` to `MODULES` if you need an external keyboard at the LUKS prompt.

Regenerate the initramfs:

```bash
mkinitcpio -P
```

---

## 9. Bootloader (GRUB)

Install GRUB for UEFI:

```bash
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id="Arch"
```

> **Note:** On BIOS/MBR, do not install `efibootmgr`; install `grub` and run `grub-install /dev/sdX` instead.

### Kernel Command Line

Tell the initramfs which LUKS2 container holds the root filesystem. The mapper name (`Arch`) must match the one used earlier:

```bash
LUKS_UUID=$(blkid -s UUID -o value /dev/sdX3)
sed -i "s|^#\?GRUB_CMDLINE_LINUX_DEFAULT=\"\(.*\)\"|GRUB_CMDLINE_LINUX_DEFAULT=\"\1 cryptdevice=UUID=$LUKS_UUID:Arch\ root=UUID=$ROOT_UUID\"|" /etc/default/grub
```

Verify the result:

```bash
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
```

Generate the GRUB configuration:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

> **Note:** `GRUB_ENABLE_CRYPTODISK` is not required here because `/boot` is unencrypted.

---

## 10. Core Runtime Services

### D-Bus & NetworkManager

D-Bus is required by NetworkManager and many desktop services, and is pulled in as a dependency:

```bash
pacman -S networkmanager
systemctl enable NetworkManager
```

### Reflector

If you installed reflector, enable its timer to keep the mirror list up to date:

```bash
systemctl enable reflector.timer
```

### Audio: PipeWire & PulseAudio

Choose either PipeWire (recommended) or PulseAudio. Run the `systemctl --user` commands as your user, not as root; if the system only uses the root account, drop the `--user` flag.

**PipeWire:**

```bash
pacman -S --needed pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber pavucontrol
systemctl --user enable pipewire pipewire-pulse wireplumber
```

**PulseAudio:**

```bash
pacman -S pulseaudio pulseaudio-alsa pavucontrol
systemctl --user enable pulseaudio.socket
```

---

## 11. BlackArch Repository (Optional)

[BlackArch](https://blackarch.org/) is an Arch-based penetration testing distribution. Its package repository can be added to an existing Arch installation.

Download the setup script:

```bash
curl -O https://blackarch.org/strap.sh
```

Verify the SHA1 checksum:

```bash
echo d338a4bb95d9e09f97508da68ac9e17d963b85f6 strap.sh | sha1sum -c
```

Review the script, then make it executable and run it as root:

```bash
less strap.sh
chmod +x strap.sh
./strap.sh
```

> **Warning:** `strap.sh` modifies your pacman configuration and adds the BlackArch repository. Read it before running it.

Enable the multilib repository by following the [Arch Wiki instructions](https://wiki.archlinux.org/title/Official_repositories#Enabling_multilib), then sync the package databases:

```bash
pacman -Syu
```

> **Note:** These commands run as root inside the chroot. If you run them later as a regular user, prefix them with `sudo` or `doas`.

---

## 12. Final Reconfiguration & System Exit

Regenerate the initramfs after finishing the system configuration:

```bash
mkinitcpio -P
```

Exit the chroot, unmount the targets, and reboot:

```bash
exit
umount -Rl /mnt
reboot
```
