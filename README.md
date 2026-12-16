# Installing Armbian on the Geniatech ATV495Max (Go3 / BITĖ)

**English** | [Lietuvių](README.lt.md) | [Українська](README.uk.md)

Installing Linux on the internal eMMC while retaining the stock U-Boot and restoring Wi-Fi functionality.

## Background

I acquired a Geniatech ATV495Max TV box that had been used for Go3 / BITĖ internet television in Lithuania. I decided to install Linux on it and use it as a small home server.

![Geniatech ATV495Max](images/device.jpg)

## Hardware specifications

| Component | Specifications |
|---|---|
| Model | Geniatech ATV495Max |
| SoC | Amlogic S905X |
| CPU | 4 × ARM Cortex-A53, 64-bit |
| CPU frequency | Up to 1.51 GHz |
| GPU | Mali-450 |
| RAM | 2 GB |
| eMMC | 8 GB |
| Wi-Fi | Broadcom BCM4354 |
| Stock OS | Android 9 |
| PCB revision | RMN171128_V1.3 |
| Date marking on PCB | 2018-10-19 |
| Board identifier | S905X_GTBXBM_2G |
| U-Boot | 2015.01-g3c0f2bc |
| U-Boot build date | 2023-06-15 |
| Power supply | DC 5 V |

## 1. Initial boot attempts and UART connection

I first tried the usual method of booting Armbian from external storage. The attempt with a USB flash drive failed. I then inserted the prepared microSD card, held down the Reset button and connected the power supply. At this stage, I did not enter any commands or intentionally write anything to the internal storage.

After this attempt, the box remained stuck on the splash screen and could no longer boot even the original Android normally.

During the initial experiments, while Android was still accessible, I obtained platform information via ADB. On Windows:

```powershell
adb shell getprop | findstr /i "gxl p212 amlogic hardware board bootloader"
```

Excerpt from the output:

```text
[ro.board.platform]: [gxl]
[ro.boot.boardname]: [S905X_GTBXBM_2G]
[ro.boot.hardware]: [amlogic]
[ro.product.board]: [TriaPlayBox]
```

Attempts to retrieve the partition layout and recovery log via ADB failed:

```powershell
adb shell cat /proc/partitions
adb shell cat /cache/recovery/last_log
```

Both commands returned `Permission denied`. To diagnose the hang and access the bootloader, I had to disassemble the box and connect via UART.

### Front side of the PCB

![Front side of the PCB](images/pcb-front.jpg)

### Back side of the PCB

![Back side of the PCB](images/pcb-back.jpg)

The method described here was tested on hardware revision RMN171128_V1.3. Other revisions of the device may differ.

The UART contacts are located between the two USB ports. I used an FT232RL USB-to-UART adapter and three Dupont wires. The connection was made without soldering.

![USB-to-UART adapter](images/uart-adapter.jpg)

Any other USB-to-UART adapter with 3.3 V logic levels (not 5 V) will also work. TX and RX are connected crosswise, and GND directly. VCC is left disconnected; the box is powered by its own power supply.

![UART connection](images/uart-connected.jpg)

PuTTY was used for the serial console. Connection settings: **115200, 8N1, Flow control: None**.

> [!WARNING]
> Installing Armbian on the internal storage destroys the working Android installation. Before repartitioning the eMMC, create a complete backup image and save it on a separate storage device.

## 2. Stock U-Boot and restoring Android

When the box is powered on, the boot log is displayed over UART. Automatic boot can be interrupted by pressing Ctrl+C if the bootloader configuration allows it.

The stock bootloader displays the following message:

```text
Hit Enter or space or Ctrl+C key to stop autoboot -- :
```

After interrupting autoboot, the console prompt appears:

```text
gxl_stvs9_v1#
```

Examining the UART log confirmed the platform model, memory capacity and bootloader version:

```text
U-Boot 2015.01-g3c0f2bc (Jun 15 2023 - 12:04:27)
DRAM:  2 GiB
chipset=S905X
boardname=S905X_GTBXBM_2G
```

The following command was used to examine the configuration:

```bash
printenv
```

I saved the full output locally, as it includes device-specific identifiers.

During further experiments with U-Boot, `bootdelay` was changed to `-1`. This disabled automatic Android boot. The exact cause of the initial hang after attempting to boot from microSD was not established.

Verification:

```bash
printenv bootdelay
printenv bootcmd
```

Result:

```text
bootdelay=-1
bootcmd=run storeboot
```

At this stage, the lack of automatic boot was explained by `bootdelay=-1`. As subsequent testing showed, Android itself remained functional.

I was able to start the original system manually:

```bash
run bootcmd
```

After testing Android, I restored automatic boot with a three-second delay:

```bash
setenv bootdelay 3
saveenv
reset
```

Android booted normally again. The delay also provided enough time to interrupt autoboot with Ctrl+C.

Setting `bootdelay=-1` is not necessary to reproduce the procedure described here.

### Stock bootloader specifics

Analysis of the environment variables showed that the stock U-Boot uses its own boot and system update sequence.

The default Android boot command:

```text
bootcmd=run storeboot
```

In the saved U-Boot environment, the variables `checkupdate`, `recovery_from_sdcard` and `recovery_from_udisk` referenced `auto_update.ubt` and `factory_update_param.ubt`. These are files used by the operator's standard update procedure.

The boot log with the microSD inserted confirmed that the bootloader actually attempted to read the first of these files:

```text
check auto update...
reading auto_update.ubt
** Unable to read file auto_update.ubt **
```

The standard Armbian boot mechanism using `aml_autoscript` did not work in this case.

Instead of replacing the stock bootloader, I decided to use chainloading: launching a secondary U-Boot directly from RAM.

## 3. Preparing the microSD card

The following Armbian Community image was used:

```text
Armbian_community_26.11.0-trunk.137_Aml-s9xx-box_trixie_current_6.18.64_minimal.img.xz
```

- Debian 13 Trixie
- ARM64
- Linux 6.18.64-current-meson64
- Minimal

Source: [Armbian — Amlogic S9xx TV Boxes](https://www.armbian.com/boards/aml-s9xx-box/)

The image was written to a 32 GB microSD card.

On the FAT boot partition, create a copy of the file:

```text
u-boot-s905x-s912
```

under the name:

```text
u-boot.ext
```

When choosing a Device Tree, I used the GXL/S905X platform previously identified via ADB and UART as a reference. The stock U-Boot log also contained a list of embedded DTBs:

```text
aml_dt soc: S905X platform: GTBXBM variant: 2G
  dtb 0 soc: S905D   plat: GTBXBM   vari: 2G
  dtb 1 soc: S905D   plat: GTBXQM   vari: 2G
  dtb 2 soc: S905X   plat: GTBXBM   vari: 2G
  dtb 3 soc: gxl   plat: p212   vari: 2g
Find match dtb: 2
```

The stock firmware selected its own GTBXBM DTB, while P212 was listed among the alternatives. For Armbian, I used the P212 DTB for S905X available in the image. Its suitability was confirmed by successfully booting the system, not merely by its presence in the log.

The following Device Tree was selected in `extlinux/extlinux.conf`:

```text
/dtb/amlogic/meson-gxl-s905x-p212.dtb
```

Working configuration:

```text
label Armbian_community
  kernel /Image
  initrd /uInitrd
  fdt /dtb/amlogic/meson-gxl-s905x-p212.dtb
  append root=UUID=<ROOT_UUID> rootflags=data=writeback console=ttyAML0,115200n8 console=tty0 rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0
```

Replace `<ROOT_UUID>` with the root partition UUID from the image's original configuration.

## 4. First Armbian boot

After inserting the microSD card, enter the stock U-Boot console.

Check the available storage devices:

```bash
mmc list
```

Result:

```text
SDIO Port B: 0
SDIO Port C: 1
```

The devices were identified using `mmc dev 0`, `mmcinfo` and `mmc dev 1`, `mmcinfo`. The first was detected as a 29.5 GiB SD card, and the second as a 7.3 GiB MMC 5.1 device (`8GTF4`).

Thus, in the stock U-Boot, MMC 0 is the microSD card and MMC 1 is the eMMC. This numbering is specific to this device.

Check the memory card and the contents of the boot partition:

```bash
mmc dev 0
mmcinfo
fatls mmc 0:1 /
```

The saved `fatls` output contained both files, with identical sizes:

```text
646455   u-boot-s905x-s912
646455   u-boot.ext
```

Load the secondary U-Boot into RAM at address `0x1000000`. This address also appears in the stock log and environment as `dtb_mem_addr`; its suitability for chainloading was verified by actually booting:

```bash
fatload mmc 0:1 0x1000000 u-boot.ext
```

Once the file has been read successfully, transfer control to it:

```bash
go 0x1000000
```

Armbian successfully booted from the microSD card. The stock U-Boot and Android partitions were still in place at this stage.

![Armbian welcome screen](images/armbian-welcome.png)

## 5. Restoring Broadcom BCM4354 Wi-Fi

Wi-Fi did not work after booting Armbian.

Diagnostics:

```bash
dmesg | grep -Ei 'brcm|firmware|wlan'
ip link
```

To identify the exact chip and its factory configuration, I used the previously saved Android boot log captured via UART (see Section 5.2). It confirmed the BCM4354 and the NVRAM path. Linux required firmware from Debian and the original NVRAM configuration from Android.

Further operations on system files were performed as root:

```bash
sudo -i
```

### 5.1. Extracting firmware from Debian

The following package was used:

```text
firmware-brcm80211_20250410-2_all.deb
```

Source: [Debian — firmware-brcm80211](https://packages.debian.org/trixie/firmware-brcm80211)

The package was downloaded separately and transferred to the box. Installing the entire package was unnecessary because Armbian already included its own `armbian-firmware` package.

Extract the DEB package:

```bash
mkdir -p /tmp/brcm-firmware

dpkg-deb -x firmware-brcm80211_20250410-2_all.deb \
  /tmp/brcm-firmware
```

Check the required files:

```bash
ls -l /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio*
```

Copy the firmware files:

```bash
mkdir -p /lib/firmware/brcm

cp -L /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio.bin \
  /lib/firmware/brcm/

cp -L /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio.clm_blob \
  /lib/firmware/brcm/
```

The `-L` option dereferences symbolic links to the Cypress firmware files.

### 5.2. Extracting the original NVRAM from Android

To find the appropriate Wi-Fi configuration, I returned to the original Android boot log that I had previously captured via UART. It contained the following lines:

```text
[   24.053683@2] F1 signature OK, socitype:0x1 chip:0x4354 rev:0x1 pkg:0x0
[   24.071452@2] Final fw_path=/vendor/etc/wifi/WT6354/fw_bcm4354a1_ag.bin
[   24.077984@2] Final nv_path=/vendor/etc/wifi/WT6354/nvram_ap6354.txt
[   24.084330@2] Final clm_path=/vendor/etc/wifi/WT6354/clm.blob
[   24.175169@2] dhd_os_open_image1: /vendor/etc/wifi/WT6354/nvram_ap6354.txt (3313 bytes) open success
```

This revealed not only the BCM4354 chip model but also the exact name and location of the original NVRAM file.

In the same log, the Android kernel displayed the factory eMMC partition layout. The following line described the `vendor` partition:

```text
[    2.811209@0] meson-mmc: [mmcblk0p16]               vendor  offset 0x00005d600000, size 0x000010000000
```

These details were also confirmed by the partition table obtained earlier in the stock U-Boot:

```bash
mmc dev 1
mmcinfo
mmc part
```

Excerpt from the `mmc part` output (other partitions omitted):

```text
Partition Map for MMC device 1  --   Partition Type: AML

Part   Start     Sect x Size Type  name
 15 3059712 524288    512 U-Boot vendor
```

Starting sector: 3059712, sector count: 524288, sector size: 512 bytes. Converting to bytes confirms the values from the Android log:

```text
Offset: 3059712 × 512 = 1566572544 = 0x5d600000
Size:    524288 × 512 =  268435456 = 0x10000000 (256 MiB)
```

In Armbian, checking with `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS` showed that the eMMC was available as a whole device, `/dev/mmcblk1`, without individual Android partitions: the factory Amlogic partition table was not recognized as a standard MBR/GPT table. Note that `/dev/mmcblk0p16` in the Android log refers to the stock system, not to the storage device numbering in Armbian.

Rather than accessing a nonexistent block partition, I mounted the Vendor filesystem directly from the eMMC via a loop device, using the offset and size obtained above. At this stage, the original Android installation was still present in the internal storage.

In Armbian:

```bash
mkdir -p /mnt/android-vendor

mount -t ext4 \
  -o ro,noload,loop,offset=$((0x5d600000)),sizelimit=$((0x10000000)) \
  /dev/mmcblk1 /mnt/android-vendor
```

The partition is mounted read-only, without replaying the EXT4 journal.

> [!IMPORTANT]
> The Vendor offset is specific to the factory partition layout of this box. Check the partition table before using it on a different device.

Copy the original NVRAM configuration:

```bash
cp /mnt/android-vendor/etc/wifi/WT6354/nvram_ap6354.txt \
  /lib/firmware/brcm/brcmfmac4354-sdio.txt
```

Additionally, save the Bluetooth firmware:

```bash
find /mnt/android-vendor -type f -name 'BCM4354.hcd'
```

Copy the located `BCM4354.hcd` file to `/lib/firmware/brcm/`, using the path returned by `find`.

Final set of files:

| File | Source |
|---|---|
| brcmfmac4354-sdio.bin | Debian |
| brcmfmac4354-sdio.clm_blob | Debian |
| brcmfmac4354-sdio.txt | Android: nvram_ap6354.txt |
| BCM4354.hcd | Android |

Bluetooth functionality was not tested separately.

Unmount the Vendor partition:

```bash
umount /mnt/android-vendor
```

### 5.3. Reloading the Wi-Fi driver

```bash
modprobe -r brcmfmac
modprobe brcmfmac
ip link set wlan0 up
```

Verification:

```bash
ip link show wlan0
iw dev wlan0 scan | grep SSID
```

The interface was now able to detect wireless networks.

### 5.4. Configuring the connection

Netplan with systemd-networkd was used to configure Wi-Fi.

Example `/etc/netplan/99-wifi.yaml` file:

```yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlan0:
      dhcp4: true
      access-points:
        "YOUR_SSID":
          password: "YOUR_PASSWORD"
```

Apply the configuration:

```bash
chmod 600 /etc/netplan/99-wifi.yaml
netplan generate
netplan apply
```

Check the connection:

```bash
hostname -I
ping -c 3 google.com
```

Enable SSH:

```bash
systemctl enable --now ssh
```

Further work can be done remotely.

## 6. Backing up Android

Before repartitioning the eMMC, I created a complete backup image of the internal storage. Individual service areas had previously been backed up via U-Boot, but a full image makes separate copies of these areas unnecessary.

The backup was created from Armbian running on microSD.

Check the storage devices:

```bash
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /root
```

In my case:

```text
/dev/mmcblk0    — microSD
/dev/mmcblk0p2  — Armbian root filesystem
/dev/mmcblk1    — eMMC
```

The eMMC partitions must not be mounted. At least 8 GiB of free space is required on the microSD card.

Create a directory:

```bash
mkdir -p /root/android-backup
```

Copy the eMMC user area:

```bash
dd if=/dev/mmcblk1 \
  of=/root/android-backup/emmc-full.img \
  bs=4M status=progress conv=fsync
```

Copy the hardware boot partitions:

```bash
dd if=/dev/mmcblk1boot0 \
  of=/root/android-backup/emmc-boot0.img \
  bs=1M conv=fsync
```

```bash
dd if=/dev/mmcblk1boot1 \
  of=/root/android-backup/emmc-boot1.img \
  bs=1M conv=fsync
```

Verify the main image byte by byte:

```bash
cmp /dev/mmcblk1 /root/android-backup/emmc-full.img \
  && echo "BACKUP OK"
```

Checksums:

```bash
cd /root/android-backup
sha256sum *.img > SHA256SUMS
sha256sum -c SHA256SUMS
ls -lh
sync
```

The total backup size was approximately 7.3 GiB.

### Transferring the backup to a computer

Initially, I considered copying via USB storage or SSH. In the end, it was more convenient to remove the microSD card and read it directly on a Windows computer using DiskInternals Linux Reader.

After copying, the checksums were verified again in PowerShell:

```powershell
Get-FileHash .\emmc-full.img -Algorithm SHA256
Get-FileHash .\emmc-boot0.img -Algorithm SHA256
Get-FileHash .\emmc-boot1.img -Algorithm SHA256
```

All checksums matched.

The backup was created before repartitioning the eMMC, but after changing some U-Boot variables.

The RPMB area is not included in the backup. Restoring the complete Android image has not yet been tested.

## 7. Automatic boot from microSD

Before installing Armbian on the eMMC, automatic boot from microSD was configured while retaining the default Android boot command.

In the stock U-Boot console:

```bash
setenv boot_sd 'mmc dev 0; fatload mmc 0:1 0x1000000 u-boot.ext && go 0x1000000'
```

```bash
setenv bootcmd 'run boot_sd; run storeboot'
```

```bash
setenv bootdelay 3
printenv bootdelay boot_sd bootcmd
```

Save the settings:

```bash
saveenv
reset
```

The box now automatically booted Armbian from the prepared microSD card.

## 8. Preparing the eMMC

The build used here did not include the `armbian-install` command, but the `/root` directory contained an installation script:

```text
install-aml.sh
```

The script can be inspected with:

```bash
cat /root/install-aml.sh
```

The script creates an MBR, preserves the first 442 bytes and the bootloader area from after the first sector up to the 4 MiB mark, and transfers the boot files and root filesystem. I used this approach as a basis but did not run the script automatically: its partition layout left more space unused, and copying all of `/root` would have included the Android backup image.

### 8.1. Factory eMMC partition layout

The new partition layout was calculated using the full table saved earlier while investigating the stock U-Boot (see Section 5.2):

```bash
mmc dev 1
mmcinfo
mmc part
```

The output specifies `Partition Type: AML`. The sector size is 512 bytes.

| Partition | Starting sector | Sector count |
|---|---:|---:|
| bootloader | 0 | 8192 |
| reserved | 73728 | 131072 |
| cache | 221184 | 2293760 |
| env | 2531328 | 16384 |
| logo | 2564096 | 16384 |
| recovery | 2596864 | 49152 |
| misc | 2662400 | 16384 |
| dtbo | 2695168 | 16384 |
| cri_data | 2727936 | 16384 |
| param | 2760704 | 32768 |
| boot | 2809856 | 32768 |
| rsv | 2859008 | 32768 |
| metadata | 2908160 | 32768 |
| vbmeta | 2957312 | 4096 |
| tee | 2977792 | 65536 |
| vendor | 3059712 | 524288 |
| odm | 3600384 | 262144 |
| system | 3878912 | 2283520 |
| product | 6178816 | 262144 |
| data | 6457344 | 8812544 |

The most important areas for preserving the stock bootloader:

| Area | Location |
|---|---|
| Bootloader | 0–4 MiB |
| Reserved | 36–100 MiB |
| Cache | 108–1228 MiB |
| Environment | 1236–1244 MiB |
| Logo | 1252–1260 MiB |
| Recovery | 1268–1292 MiB |
| Android Boot | 1372–1388 MiB |

The boundaries in MiB were calculated from the starting sectors and sector counts: each sector occupies 512 bytes, and 1 MiB corresponds to 2048 sectors. For example, `env` starts at `2531328 / 2048 = 1236 MiB` and has a size of `16384 / 2048 = 8 MiB`.

The location of the U-Boot environment was also confirmed by the boot log:

```text
mmc env offset: 0x4d400000
```

### 8.2. New partition layout

The Linux boot partition was placed within the area previously used by Android Cache.

| Area | Start | End | Size |
|---|---:|---:|---:|
| Service area | 0 MiB | 128 MiB | 128 MiB |
| BOOT_EMMC (FAT32) | 128 MiB | 1152 MiB | 1 GiB |
| Service area | 1152 MiB | 1536 MiB | 384 MiB |
| ROOT_EMMC (EXT4) | 1536 MiB | End of eMMC | 5.8 GiB |

This layout keeps the stock bootloader, Reserved and the U-Boot environment outside the new filesystems.

The FAT32 partition was set to start at 128 MiB (`262144` sectors), with a size of 1024 MiB (`2097152` sectors). It fits entirely within the former Cache area and ends before `env`. The root partition starts at 1536 MiB (`3145728` sectors), beyond the service areas listed above.

A total of 512 MiB was left outside the Linux partitions. Keeping Android functional was not a goal: part of Vendor will also be overwritten.

## 9. Creating the new partition table

> [!CAUTION]
> The following commands modify the contents of the eMMC. Before running them, make sure you have a verified backup on a separate storage device. Check the block device names at each stage.

Make sure the system is running from microSD and the eMMC partitions are not mounted:

```bash
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Save the first 4 MiB of the eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/emmc-boot-current.bin \
  bs=1M count=4
```

Create a new DOS/MBR partition table:

```bash
printf 'label: dos\nunit: sectors\nstart=262144,size=2097152,type=c\nstart=3145728,type=83\n' \
  | sfdisk --wipe never --wipe-partitions never /dev/mmcblk1
```

### 9.1. Verifying bootloader integrity

Despite using `--wipe never` and `--wipe-partitions never`, several bytes in the first sector of the eMMC were modified.

Verification:

```bash
cmp -n 442 /root/emmc-boot-current.bin /dev/mmcblk1
```

Result:

```text
/root/emmc-boot-current.bin /dev/mmcblk1 differ: byte 441, line 1
```

Identify the exact changes:

```bash
cmp -l -n 446 /root/emmc-boot-current.bin /dev/mmcblk1
```

Actual result:

```text
441   0 346
442   0 356
443   0 337
```

`cmp -l` displays byte values in octal notation.

In hexadecimal notation:

| Byte number | Before | After |
|---|---|---|
| 441 | 00 | E6 |
| 442 | 00 | EE |
| 443 | 00 | DF |

The changes occurred in the MBR disk identifier area.

Check the remaining portion of the first 4 MiB after the first sector:

```bash
cmp -i 512 -n 4193792 \
  /root/emmc-boot-current.bin /dev/mmcblk1
```

No differences were found.

### 9.2. Restoring the first 442 bytes

Following the approach used in the original `install-aml.sh` installer, restore the first 442 bytes:

```bash
dd if=/root/emmc-boot-current.bin \
  of=/dev/mmcblk1 \
  bs=1 count=442 conv=notrunc,fsync
```

Repeat the checks:

```bash
cmp -n 442 /root/emmc-boot-current.bin /dev/mmcblk1
```

```bash
cmp -i 512 -n 4193792 \
  /root/emmc-boot-current.bin /dev/mmcblk1
```

Both commands completed without reporting any differences.

Bytes 441 and 442 were restored. Modified byte 443 remained as part of the new disk identifier. Do not restore the entire first sector, as this would destroy the new partition table.

Check the resulting partition layout:

```bash
sfdisk -d /dev/mmcblk1
```

Result:

```text
label: dos
label-id: 0x00df0000
device: /dev/mmcblk1
unit: sectors
sector-size: 512

/dev/mmcblk1p1 : start=262144, size=2097152, type=c
/dev/mmcblk1p2 : start=3145728, size=12124160, type=83
```

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

```text
mmcblk1        7.3G
├─mmcblk1p1      1G
└─mmcblk1p2    5.8G
```

## 10. Formatting and transferring the system

### 10.1. Creating filesystems

```bash
mkfs.vfat -F 32 -n BOOT_EMMC /dev/mmcblk1p1
```

```bash
mkfs.ext4 -L ROOT_EMMC -m 0 /dev/mmcblk1p2
```

The `-m 0` option disables the reservation of EXT4 blocks for the privileged user.

Mount the partitions:

```bash
mkdir -p /mnt/emmc
mount /dev/mmcblk1p2 /mnt/emmc

mkdir -p /mnt/emmc/boot
mount /dev/mmcblk1p1 /mnt/emmc/boot
```

Verification:

```bash
findmnt /mnt/emmc
findmnt /mnt/emmc/boot
```

### 10.2. Transferring the root filesystem

The transfer was performed using `rsync`.

If necessary:

```bash
apt install rsync
```

Copy the system while preserving file ownership, permissions, hard links, ACLs and extended attributes:

```bash
rsync -aHAXx --numeric-ids --info=progress2 \
  --exclude='/root/android-backup/' \
  --exclude='/var/log.hdd/' \
  --exclude='/mnt/*' \
  --exclude='/tmp/*' \
  --exclude='/boot/*' \
  / /mnt/emmc/
```

The Android backup image is excluded from the copy because it is larger than the available space on the eMMC root partition. Any other large backups must also be excluded. During the transfer, PuTTY displayed repeated `rsync` progress lines; after completion, I checked the actual contents and space used on the destination partition.

Check the result:

```bash
df -h /mnt/emmc
ls /mnt/emmc
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk1p2  5.7G  1.5G  4.2G  26% /mnt/emmc
```

### 10.3. Transferring boot files

```bash
findmnt /mnt/emmc/boot
```

```bash
rsync -rt --exclude='*.bin' /boot/ /mnt/emmc/boot/
```

The `*.bin` exclusion was used to skip backups of individual Android areas previously saved in `/boot`.

With other builds, check the contents of the boot partition before using this exclusion.

Create a copy of the secondary bootloader:

```bash
cp /mnt/emmc/boot/u-boot.ext \
  /mnt/emmc/boot/u-boot.emmc
```

### 10.4. Configuring extlinux

Change the root filesystem parameter:

```bash
sed -i 's/root=UUID=[^ ]*/root=LABEL=ROOT_EMMC/' \
  /mnt/emmc/boot/extlinux/extlinux.conf
```

Final configuration:

```text
label Armbian_community
  kernel /Image
  initrd /uInitrd
  fdt /dtb/amlogic/meson-gxl-s905x-p212.dtb
  append root=LABEL=ROOT_EMMC rootflags=data=writeback console=ttyAML0,115200n8 console=tty0 rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0
```

### 10.5. Configuring fstab

```bash
mkdir -p /mnt/emmc/var/log.hdd /mnt/emmc/tmp
chmod 1777 /mnt/emmc/tmp
```

```bash
printf 'LABEL=ROOT_EMMC / ext4 defaults,noatime,errors=remount-ro 0 1\nLABEL=BOOT_EMMC /boot vfat defaults 0 2\ntmpfs /tmp tmpfs defaults,nosuid 0 0\n' \
  > /mnt/emmc/etc/fstab
```

Contents of `/mnt/emmc/etc/fstab`:

```fstab
LABEL=ROOT_EMMC / ext4 defaults,noatime,errors=remount-ro 0 1
LABEL=BOOT_EMMC /boot vfat defaults 0 2
tmpfs /tmp tmpfs defaults,nosuid 0 0
```

### 10.6. Checks before booting

```bash
sync
cat /mnt/emmc/etc/fstab
cat /mnt/emmc/boot/extlinux/extlinux.conf
df -h /mnt/emmc /mnt/emmc/boot
```

Result:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk1p2  5.7G  1.5G  4.2G  26% /mnt/emmc
/dev/mmcblk1p1 1022M  140M  883M  14% /mnt/emmc/boot
```

Unmount the partitions and shut down the box:

```bash
sync
umount /mnt/emmc/boot
umount /mnt/emmc
poweroff
```

Remove the microSD card.

## 11. First boot from eMMC

The first boot was performed manually, without saving a new automatic boot configuration.

In the stock U-Boot console:

```bash
mmc dev 1 0
fatls mmc 1:1 /
```

Load the secondary U-Boot:

```bash
fatload mmc 1:1 0x1000000 u-boot.emmc
```

After successfully reading the file:

```bash
go 0x1000000
```

Armbian successfully booted without the microSD card.

Check the location of the root filesystem:

```bash
findmnt -n -o SOURCE /
lsblk
df -h /
```

Result:

```text
/dev/mmcblk1p2
```

The root filesystem is located on the internal eMMC.

## 12. Automatic boot from eMMC

After the successful manual boot, persistent automatic boot was configured, giving microSD priority for emergency recovery.

In the stock U-Boot console:

```bash
setenv boot_sd 'mmc dev 0; fatload mmc 0:1 0x1000000 u-boot.ext && go 0x1000000'
```

```bash
setenv boot_emmc 'mmc dev 1 0; fatload mmc 1:1 0x1000000 u-boot.emmc && go 0x1000000'
```

```bash
setenv bootcmd 'run boot_sd; run boot_emmc'
setenv bootdelay 3
```

Check the settings:

```bash
printenv bootdelay boot_sd boot_emmc bootcmd
```

Save:

```bash
saveenv
reset
```

After rebooting, the box automatically started Armbian from its internal storage.

If a prepared microSD card is present, the box first attempts to boot from it.

### Network verification

```bash
hostname -I
ping -c 3 google.com
python3 --version
```

Result:

```text
3 packets transmitted, 3 received, 0% packet loss
Python 3.13.5
```

Wi-Fi and SSH worked after transferring the system, without any further configuration.

## 13. Updating the system

The Armbian Community build used here is connected to the Beta repository and uses `trunk` packages.

To avoid disrupting the tested hardware configuration, I decided to temporarily hold back updates to the kernel, DTB, BSP and firmware.

Check available updates:

```bash
apt update
apt list --upgradable
```

Check the installed components:

```bash
dpkg -l | grep -E 'linux-image|linux-dtb|linux-u-boot|armbian|firmware'
apt-mark showhold
```

Place the packages on hold:

```bash
apt-mark hold \
  linux-image-current-meson64 \
  linux-dtb-current-meson64 \
  armbian-firmware \
  armbian-bsp-cli-aml-s9xx-box-current
```

```bash
apt-mark showhold
```

Update the remaining packages:

```bash
apt upgrade
apt clean
reboot
```

After rebooting:

```bash
uname -r
cat /etc/debian_version
hostname -I
ping -c 3 google.com
df -h /
apt-mark showhold
```

Armbian version after the update (confirmed by the final Fastfetch screenshot):

```text
26.11.0-trunk.167
```

The kernel remained unchanged:

```text
6.18.64-current-meson64
```

Holding packages is a temporary measure. New kernel and firmware versions should preferably be tested on microSD first. Use `apt-mark unhold` to remove the hold.

## 14. Backing up the installed Armbian system

After completing the installation, I created a second full eMMC backup image, this time containing the configured Armbian system.

The box was booted from microSD again.

Check the storage devices:

```bash
sudo -i
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /root
```

Before copying, make sure the eMMC partitions are not mounted and there is enough free space on the microSD card for the second image.

Create a directory:

```bash
mkdir -p /root/armbian-backup
```

Copy the eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/armbian-backup/emmc-full.img \
  bs=4M status=progress conv=fsync
```

Copy the hardware boot partitions:

```bash
dd if=/dev/mmcblk1boot0 \
  of=/root/armbian-backup/emmc-boot0.img \
  bs=1M conv=fsync
```

```bash
dd if=/dev/mmcblk1boot1 \
  of=/root/armbian-backup/emmc-boot1.img \
  bs=1M conv=fsync
```

Verify:

```bash
cmp /dev/mmcblk1 /root/armbian-backup/emmc-full.img \
  && echo "BACKUP OK"
```

```bash
cd /root/armbian-backup
sha256sum *.img > SHA256SUMS
sha256sum -c SHA256SUMS
ls -lh
sync
```

Both backup images, Android and Armbian, are stored separately from the box's internal storage.

The bootable microSD card was kept for diagnostics and recovery. Restoring the complete images has not yet been tested.

## 15. Result

![Fastfetch and eMMC partitions](images/fastfetch-emmc.png)

The box operates without external storage. The stock U-Boot is preserved, and Wi-Fi and SSH work.

Bluetooth and hardware video decoding were not tested separately.

## Reproducibility note

The excerpts from the stock UART log, the partition table, the MBR verification results and the location of the root filesystem are taken from actual output. Full logs and backup images are not published. Some intermediate commands (DEB package extraction, file transfer and network configuration) are provided in a reproducible form based on the saved results, rather than as a verbatim transcript of the entire terminal session.

## Useful links

- [Armbian — aml-s9xx-box](https://www.armbian.com/boards/aml-s9xx-box/)
- [Armbian Forum — Amlogic CPU Boxes](https://forum.armbian.com/forum/192-amlogic-cpu-boxes/)
- [Armbian Build Framework](https://github.com/armbian/build)
- [U-Boot documentation](https://docs.u-boot.org/en/v2024.01/usage/environment.html)
- [Debian — firmware-brcm80211](https://packages.debian.org/trixie/firmware-brcm80211)
- [Contents of the firmware-brcm80211 package](https://packages.debian.org/trixie/all/firmware-brcm80211/filelist)
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)
- [DiskInternals Linux Reader](https://www.diskinternals.com/linux-reader/)

## License

The original content of this article and the photographs are licensed under [CC BY 4.0](LICENSE). Third-party materials remain subject to their respective licenses.
