+++
title = "Void Linux: LUKS2 + Btrfs Guide"
date = "2026-11-08"
author = "nvru"
description = "A step-by-step guide for installing Void Linux with LUKS2 full-disk encryption and Btrfs subvolumes."
tags = ["void", "linux", "luks", "btrfs"]
draft = false
+++

A complete guide for installing Void Linux with **LUKS2 full-disk encryption** and a **Btrfs subvolume layout** that is compatible with snapshot tools such as Timeshift.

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

Confirm with `YES` in all caps.

> **Note:** Because `/boot` is a separate unencrypted ext4 partition, GRUB only reads the kernel and initramfs from it. The initramfs unlocks the LUKS2 container, so GRUB does not need native LUKS2 support.

Open the encrypted volume as `Void` (the mapper name can be changed):

```bash
cryptsetup open /dev/sdX3 Void
```

Format the partitions:

```bash
# EFI system partition (UEFI only)
mkfs.vfat -F32 -n EFI /dev/sdX1

# Boot partition
mkfs.ext4 -L BOOT /dev/sdX2

# Encrypted root partition
mkfs.btrfs -L Void /dev/mapper/Void
```

---

## 3. Btrfs Subvolume Layout

Mount the root Btrfs volume and create the subvolumes. The `@` prefix keeps the layout compatible with snapshot tools such as **Timeshift**:

```bash
mount /dev/mapper/Void /mnt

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
mount -o "$BTRFS_OPTS,subvol=@" /dev/mapper/Void /mnt

# Mount points for the remaining subvolumes
mkdir -p /mnt/{home,opt,var/log,var/cache,var/lib/libvirt,var/lib/containers,var/lib/docker}

mount -o "$BTRFS_OPTS,subvol=@home" /dev/mapper/Void /mnt/home
mount -o "$BTRFS_OPTS,subvol=@opt" /dev/mapper/Void /mnt/opt
mount -o "$BTRFS_OPTS,subvol=@log" /dev/mapper/Void /mnt/var/log
mount -o "$BTRFS_OPTS,subvol=@cache" /dev/mapper/Void /mnt/var/cache
mount -o "$BTRFS_OPTS,subvol=@libvirt" /dev/mapper/Void /mnt/var/lib/libvirt
mount -o "$BTRFS_OPTS,subvol=@podman" /dev/mapper/Void /mnt/var/lib/containers
mount -o "$BTRFS_OPTS,subvol=@docker" /dev/mapper/Void /mnt/var/lib/docker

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

Select a mirror from the [Void Linux Mirror Status](https://xmirror.voidlinux.org).

Supported architectures: `x86_64`, `x86_64-musl`, `i686`, `aarch64`.
Repository paths: `glibc` -> `/current`, `musl` -> `/current/musl`.

Set the targets:

```bash
REPO=https://repo-default.voidlinux.org/current
ARCH=x86_64
```

Copy the RSA signing keys so package installation does not prompt for signature validation:

```bash
mkdir -p /mnt/var/db/xbps/keys
cp /var/db/xbps/keys/* /mnt/var/db/xbps/keys/
```

Bootstrap the base system (`linux-mainline` is used here for the latest stable and lts branch):

```bash
XBPS_ARCH=$ARCH xbps-install -S -R "$REPO" -r /mnt base-system linux-mainline btrfs-progs cryptsetup vim
```

Copy the DNS configuration so package management works inside the new system:

```bash
cp /etc/resolv.conf /mnt/etc/resolv.conf
```

---

## 6. File System Table

Generate the table automatically from the current mounts:

```bash
xgenfstab -U /mnt > /mnt/etc/fstab
```

> **Note:** `xgenfstab` is part of `xtools` and records the mounted options. Review the result and adjust the Btrfs options to match section 4.

To create the table manually, export the partition UUIDs first. The heredoc below uses the `BTRFS_OPTS` value from section 4, so re-export it if you opened a new shell:

```bash
# UEFI: ESP is /dev/sdX1, /boot is /dev/sdX2, LUKS2 is /dev/sdX3
EFI_UUID=$(blkid -s UUID -o value /dev/sdX1)
BOOT_UUID=$(blkid -s UUID -o value /dev/sdX2)
LUKS_UUID=$(blkid -s UUID -o value /dev/sdX3)
ROOT_UUID=$(blkid -s UUID -o value /dev/mapper/Void)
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
xchroot /mnt
```

> **Note:** `xchroot` is provided by `xtools`. Install it in the live environment with `xbps-install -y xtools` if the command is missing.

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
echo "Void" > /etc/hostname
```

### Locales & Timezone

For glibc systems, enable the target locale in `/etc/default/libc-locales`:

```bash
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "en_US.UTF-8 UTF-8" >> /etc/default/libc-locales
xbps-reconfigure -f glibc-locales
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
127.0.1.1        Void.localdomain Void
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
xbps-install sudo
EDITOR=vim visudo
```

Uncomment this line in the sudoers file:

```
%wheel ALL=(ALL:ALL) ALL
```

#### Option B: OpenDoas

If you do not want `sudo` on the system, note that some packages, such as `base-devel`, still depend on it. Redirect that dependency to `opendoas` with a virtual package override:

```bash
cat > /etc/xbps.d/99-my-settings.conf <<EOF
virtualpkg=sudo:opendoas
EOF
```

Then install `opendoas`:

```bash
xbps-install opendoas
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

## 8. Bootloader (GRUB)

### Install GRUB

```bash
xbps-install grub-x86_64-efi
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id="Void"
```

> **Note:** On BIOS/MBR, install `grub` and run `grub-install /dev/sdX` instead.

### Kernel command line

Tell the initramfs which LUKS2 container holds the root filesystem and which Btrfs subvolume to mount as root:

```bash
LUKS_UUID=$(blkid -s UUID -o value /dev/sdX3)

# SSD/NVMe: allow TRIM through the encrypted mapping
DISCARD=" rd.luks.allow-discards=$LUKS_UUID"
# HDD: DISCARD=""

GRUB_CMDLINE_DEFAULT="root=/dev/mapper/luks-$LUKS_UUID rd.luks.uuid=$LUKS_UUID${DISCARD} rootflags=subvol=@ rw quiet splash loglevel=3"
sed -i "s|^GRUB_CMDLINE_LINUX_DEFAULT=.*|GRUB_CMDLINE_LINUX_DEFAULT=\"$GRUB_CMDLINE_DEFAULT\"|" /etc/default/grub
```

`rd.luks.allow-discards` takes the **LUKS container** UUID (from `$LUKS_UUID`), not the Btrfs UUID. It passes TRIM requests through the encrypted mapping, matching `discard=async` in `BTRFS_OPTS`. Use it on SSD/NVMe only; on HDD set `DISCARD=""` — TRIM does not apply, and allowing discards only exposes free-block information through the encryption layer.

Resulting line on an SSD (UUIDs are placeholders):

```text
GRUB_CMDLINE_LINUX_DEFAULT="root=/dev/mapper/luks-00000000-0000-0000-0000-000000000000 rd.luks.uuid=00000000-0000-0000-0000-000000000000 rd.luks.allow-discards=00000000-0000-0000-0000-000000000000 rootflags=subvol=@ rw quiet splash loglevel=3"
```

On an HDD, the same line without `rd.luks.allow-discards=...`:

```text
GRUB_CMDLINE_LINUX_DEFAULT="root=/dev/mapper/luks-00000000-0000-0000-0000-000000000000 rd.luks.uuid=00000000-0000-0000-0000-000000000000 rootflags=subvol=@ rw quiet splash loglevel=3"
```

> **Note:** `GRUB_ENABLE_CRYPTODISK` is not needed because `/boot` is unencrypted.

### Generate configuration

Verify the command line, then regenerate `grub.cfg`:

```bash
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
grub-mkconfig -o /boot/grub/grub.cfg
```

---

## 9. Core Runtime Services

### D-Bus

D-Bus is required by networking and many desktop services:

```bash
xbps-install dbus
ln -s /etc/sv/dbus /etc/runit/runsvdir/default/
```

### NetworkManager

```bash
xbps-install NetworkManager
ln -s /etc/sv/NetworkManager /etc/runit/runsvdir/default/
```

### Audio: PipeWire & PulseAudio Compatibility

For most desktop setups, use **PipeWire** with its **PulseAudio compatibility layer** to maximize application compatibility. WirePlumber is the session manager and is pulled in by the `pipewire` package.

1. **Install the packages:**

   ```bash
   xbps-install pipewire pulseaudio-utils
   ```

   > **Note:** If `pulseaudio` is installed, remove it and make sure it is not running. The goal is for PipeWire to provide the PulseAudio interface.

2. **Configure PipeWire to start WirePlumber.** Use either the system-wide or the per-user configuration:

   - **System-wide:**

     ```bash
     mkdir -p /etc/pipewire/pipewire.conf.d
     ln -s /usr/share/examples/wireplumber/10-wireplumber.conf /etc/pipewire/pipewire.conf.d/
     ```

   - **Per-user:**

     ```bash
     : "${XDG_CONFIG_HOME:=${HOME}/.config}"
     mkdir -p "${XDG_CONFIG_HOME}/pipewire/pipewire.conf.d"
     ln -s /usr/share/examples/wireplumber/10-wireplumber.conf "${XDG_CONFIG_HOME}/pipewire/pipewire.conf.d/"
     ```

3. **Enable the PulseAudio interface.** Most applications still expect PulseAudio, so enable PipeWire's compatibility layer:

   - **System-wide:**

     ```bash
     mkdir -p /etc/pipewire/pipewire.conf.d
     ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf /etc/pipewire/pipewire.conf.d/
     ```

   - **Per-user:**

     ```bash
     : "${XDG_CONFIG_HOME:=${HOME}/.config}"
     mkdir -p "${XDG_CONFIG_HOME}/pipewire/pipewire.conf.d"
     ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf "${XDG_CONFIG_HOME}/pipewire/pipewire.conf.d/"
     ```

### Polkit

Polkit (`polkitd`) is recommended for desktop environments that need privilege escalation prompts. Skip it on headless servers unless a service requires it:

```bash
xbps-install polkit
ln -s /etc/sv/polkitd /etc/runit/runsvdir/default/
```

---

## 10. Final Reconfiguration & System Exit

Reconfigure the installed packages to generate the initramfs and finish package setup:

```bash
xbps-reconfigure -fa
```

Exit the chroot, unmount the targets, and reboot:

```bash
exit
umount -Rl /mnt
reboot
```
