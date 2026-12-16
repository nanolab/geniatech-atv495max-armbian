# Armbian diegimas į Geniatech ATV495Max (Go3 / BITĖ)

[English](README.md) | **Lietuvių** | [Українська](README.uk.md)

Linux diegimas į vidinę eMMC atmintį, išsaugant gamyklinę U-Boot įkrovos programą ir atkuriant Wi-Fi veikimą.

## Priešistorė

Į mano rankas pateko Geniatech ATV495Max televizijos priedėlis, kuris Lietuvoje buvo naudojamas Go3 / BITĖ internetinei televizijai žiūrėti. Nusprendžiau į jį įdiegti Linux ir naudoti kaip nedidelį namų serverį.

![Geniatech ATV495Max](images/device.jpg)

## Aparatinės įrangos charakteristikos

| Komponentas | Charakteristikos |
|---|---|
| Modelis | Geniatech ATV495Max |
| SoC | Amlogic S905X |
| CPU | 4 × ARM Cortex-A53, 64-bit |
| CPU dažnis | Iki 1,51 GHz |
| GPU | Mali-450 |
| RAM | 2 GB |
| eMMC | 8 GB |
| Wi-Fi | Broadcom BCM4354 |
| Gamyklinė OS | Android 9 |
| Plokštės revizija | RMN171128_V1.3 |
| Datos žymėjimas ant plokštės | 2018-10-19 |
| Plokštės identifikatorius | S905X_GTBXBM_2G |
| U-Boot | 2015.01-g3c0f2bc |
| U-Boot kompiliavimo data | 2023-06-15 |
| Maitinimas | DC 5 V |

## 1. Pirmieji paleidimo bandymai ir UART prijungimas

Pirmiausia išbandžiau įprastą Armbian paleidimo iš išorinės laikmenos būdą. Bandymas su USB atmintine nepavyko. Tada įdėjau paruoštą microSD kortelę, nuspaudžiau ir laikiau Reset mygtuką bei prijungiau maitinimą. Šiame etape neįvedžiau jokių komandų ir sąmoningai nieko neįrašiau į vidinę atmintį.

Po šio bandymo priedėlis užstrigo ties pradžios logotipu ir nebegalėjo įprastai paleisti net originalios Android sistemos.

Per pirmuosius bandymus, kol Android dar buvo pasiekiama, platformos informaciją pavyko gauti per ADB. Windows aplinkoje:

```powershell
adb shell getprop | findstr /i "gxl p212 amlogic hardware board bootloader"
```

Išvesties fragmentas:

```text
[ro.board.platform]: [gxl]
[ro.boot.boardname]: [S905X_GTBXBM_2G]
[ro.boot.hardware]: [amlogic]
[ro.product.board]: [TriaPlayBox]
```

Per ADB nepavyko gauti skaidinių išdėstymo ir atkūrimo žurnalo:

```powershell
adb shell cat /proc/partitions
adb shell cat /cache/recovery/last_log
```

Abi komandos grąžino `Permission denied`. Norint nustatyti strigimo priežastį ir pasiekti įkrovos programą, teko išardyti priedėlį ir prisijungti per UART.

### Priekinė plokštės pusė

![Priekinė plokštės pusė](images/pcb-front.jpg)

### Galinė plokštės pusė

![Galinė plokštės pusė](images/pcb-back.jpg)

Aprašytas būdas išbandytas su aparatinės įrangos revizija RMN171128_V1.3. Kitos įrenginio revizijos gali skirtis.

UART kontaktai yra tarp dviejų USB jungčių. Naudojau FT232RL USB–UART adapterį ir tris Dupont laidus. Juos pavyko prijungti be litavimo.

![USB–UART adapteris](images/uart-adapter.jpg)

Tinka ir kitas USB–UART adapteris su 3,3 V loginiais lygiais (ne 5 V). TX ir RX jungiami kryžmai, GND – tiesiogiai. VCC nejungiamas, priedėlis maitinamas iš savo maitinimo šaltinio.

![UART prijungimas](images/uart-connected.jpg)

Darbui su nuosekliąja konsole naudojau PuTTY. Ryšio parametrai: **115200, 8N1, Flow control: None**.

> [!WARNING]
> Įdiegus Armbian į vidinę atmintį, veikianti Android sistema bus sunaikinta. Prieš keičiant eMMC skaidinių išdėstymą būtina sukurti visą atsarginį atvaizdą ir išsaugoti jį atskiroje laikmenoje.

## 2. Gamyklinis U-Boot ir Android atkūrimas

Įjungus priedėlį, per UART rodomas paleidimo žurnalas. Automatinį paleidimą galima nutraukti paspaudus Ctrl+C, jei tai leidžia įkrovos programos konfigūracija.

Gamyklinė įkrovos programa pateikia tokį pranešimą:

```text
Hit Enter or space or Ctrl+C key to stop autoboot -- :
```

Nutraukus automatinį paleidimą pasirodo konsolės eilutė:

```text
gxl_stvs9_v1#
```

Išanalizavus UART žurnalą pavyko patvirtinti platformos modelį, atminties talpą ir įkrovos programos versiją:

```text
U-Boot 2015.01-g3c0f2bc (Jun 15 2023 - 12:04:27)
DRAM:  2 GiB
chipset=S905X
boardname=S905X_GTBXBM_2G
```

Konfigūracijai patikrinti naudota komanda:

```bash
printenv
```

Visą išvestį išsaugojau vietoje, nes joje yra ir individualių įrenginio identifikatorių.

Tolesnių eksperimentų su U-Boot metu `bootdelay` reikšmė buvo pakeista į `-1`. Tai išjungė automatinį Android paleidimą. Tiksli pirminio strigimo po bandymo paleisti iš microSD priežastis liko nenustatyta.

Patikra:

```bash
printenv bootdelay
printenv bootcmd
```

Rezultatas:

```text
bootdelay=-1
bootcmd=run storeboot
```

Šiame etape automatinio paleidimo nebuvimą paaiškino `bootdelay=-1` reikšmė. Kaip parodė vėlesnė patikra, pati Android sistema liko veikianti.

Originalią sistemą pavyko paleisti rankiniu būdu:

```bash
run bootcmd
```

Patikrinęs Android, atkūriau automatinį paleidimą su trijų sekundžių delsa:

```bash
setenv bootdelay 3
saveenv
reset
```

Android vėl buvo paleidžiama įprastai. Delsa taip pat leido neskubant nutraukti paleidimą paspaudus Ctrl+C.

Norint pakartoti aprašytą procedūrą, nustatyti `bootdelay=-1` nereikia.

### Gamyklinės įkrovos programos ypatumai

Aplinkos kintamųjų analizė parodė, kad gamyklinis U-Boot naudoja savą sistemos paleidimo ir atnaujinimo seką.

Numatytoji Android paleidimo komanda:

```text
bootcmd=run storeboot
```

Išsaugotoje U-Boot aplinkoje kintamieji `checkupdate`, `recovery_from_sdcard` ir `recovery_from_udisk` kreipėsi į `auto_update.ubt` ir `factory_update_param.ubt`. Tai standartinės operatoriaus atnaujinimo procedūros failai.

Paleidimo žurnalas su įdėta microSD patvirtino, kad įkrovos programa iš tiesų bandė perskaityti pirmąjį iš jų:

```text
check auto update...
reading auto_update.ubt
** Unable to read file auto_update.ubt **
```

Standartinis Armbian paleidimo mechanizmas per `aml_autoscript` šiuo atveju nesuveikė.

Užuot pakeitęs gamyklinę įkrovos programą, nusprendžiau naudoti grandininį paleidimą (chainloading) – paleisti papildomą U-Boot tiesiai iš operatyviosios atminties.

## 3. microSD kortelės paruošimas

Naudotas šis Armbian Community atvaizdas:

```text
Armbian_community_26.11.0-trunk.137_Aml-s9xx-box_trixie_current_6.18.64_minimal.img.xz
```

- Debian 13 Trixie
- ARM64
- Linux 6.18.64-current-meson64
- Minimal

Šaltinis: [Armbian — Amlogic S9xx TV Boxes](https://www.armbian.com/boards/aml-s9xx-box/)

Atvaizdas įrašytas į 32 GB microSD kortelę.

FAT įkrovos skaidinyje reikia sukurti failo kopiją:

```text
u-boot-s905x-s912
```

pavadinimu:

```text
u-boot.ext
```

Rinkdamasis Device Tree rėmiausi per ADB ir UART anksčiau nustatyta GXL/S905X platforma. Gamyklinio U-Boot žurnale taip pat buvo integruotų DTB sąrašas:

```text
aml_dt soc: S905X platform: GTBXBM variant: 2G
  dtb 0 soc: S905D   plat: GTBXBM   vari: 2G
  dtb 1 soc: S905D   plat: GTBXQM   vari: 2G
  dtb 2 soc: S905X   plat: GTBXBM   vari: 2G
  dtb 3 soc: gxl   plat: p212   vari: 2g
Find match dtb: 2
```

Gamyklinė programinė įranga pasirinko savo GTBXBM DTB, o P212 buvo tarp alternatyvų. Armbian naudojau atvaizde esantį P212 DTB, skirtą S905X. Jo tinkamumą patvirtino sėkmingas sistemos paleidimas, o ne vien įrašas žurnale.

Faile `extlinux/extlinux.conf` pasirinktas šis Device Tree:

```text
/dtb/amlogic/meson-gxl-s905x-p212.dtb
```

Veikianti konfigūracija:

```text
label Armbian_community
  kernel /Image
  initrd /uInitrd
  fdt /dtb/amlogic/meson-gxl-s905x-p212.dtb
  append root=UUID=<ROOT_UUID> rootflags=data=writeback console=ttyAML0,115200n8 console=tty0 rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0
```

Vietoje `<ROOT_UUID>` paliekamas šakninio skaidinio UUID iš pradinės atvaizdo konfigūracijos.

## 4. Pirmasis Armbian paleidimas

Įdėjus microSD kortelę reikia patekti į gamyklinio U-Boot konsolę.

Patikriname pasiekiamas laikmenas:

```bash
mmc list
```

Rezultatas:

```text
SDIO Port B: 0
SDIO Port C: 1
```

Laikmenų paskirtis patikrinta komandomis `mmc dev 0`, `mmcinfo` ir `mmc dev 1`, `mmcinfo`. Pirmoji atpažinta kaip 29,5 GiB SD kortelė, antroji – kaip 7,3 GiB MMC 5.1 įrenginys (`8GTF4`).

Taigi gamykliniame U-Boot MMC 0 yra microSD, o MMC 1 – eMMC. Tokia šio įrenginio numeracija.

Patikriname atminties kortelę ir įkrovos skaidinio turinį:

```bash
mmc dev 0
mmcinfo
fatls mmc 0:1 /
```

Išsaugotoje `fatls` išvestyje buvo abu vienodo dydžio failai:

```text
646455   u-boot-s905x-s912
646455   u-boot.ext
```

Įkeliame papildomą U-Boot į operatyviąją atmintį adresu `0x1000000`. Šis adresas taip pat nurodytas gamykliniame žurnale ir aplinkoje kaip `dtb_mem_addr`; jo tinkamumas grandininiam paleidimui patikrintas praktiškai:

```bash
fatload mmc 0:1 0x1000000 u-boot.ext
```

Sėkmingai perskaičius failą, perduodame jam valdymą:

```bash
go 0x1000000
```

Armbian sėkmingai pasileido iš microSD. Šiame etape gamyklinis U-Boot ir Android skaidiniai dar liko savo vietose.

![Armbian pasveikinimo ekranas](images/armbian-welcome.png)

## 5. Broadcom BCM4354 Wi-Fi veikimo atkūrimas

Paleidus Armbian, belaidis tinklas neveikė.

Diagnostika:

```bash
dmesg | grep -Ei 'brcm|firmware|wlan'
ip link
```

Tiksliai lusto versijai ir gamyklinei konfigūracijai nustatyti naudojau anksčiau per UART išsaugotą Android paleidimo žurnalą (žr. 5.2 skyrių). Jis patvirtino BCM4354 ir NVRAM failo kelią. Linux reikėjo Debian mikroprogramų ir originalios Android NVRAM konfigūracijos.

Tolesni veiksmai su sistemos failais atlikti root teisėmis:

```bash
sudo -i
```

### 5.1. Mikroprogramų išgavimas iš Debian

Naudotas paketas:

```text
firmware-brcm80211_20250410-2_all.deb
```

Šaltinis: [Debian — firmware-brcm80211](https://packages.debian.org/trixie/firmware-brcm80211)

Paketas atsisiųstas atskirai ir perkeltas į priedėlį. Viso paketo diegti nereikėjo, nes Armbian jau turėjo savo paketą `armbian-firmware`.

Išpakuojame DEB paketą:

```bash
mkdir -p /tmp/brcm-firmware

dpkg-deb -x firmware-brcm80211_20250410-2_all.deb \
  /tmp/brcm-firmware
```

Patikriname reikalingus failus:

```bash
ls -l /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio*
```

Nukopijuojame mikroprogramų failus:

```bash
mkdir -p /lib/firmware/brcm

cp -L /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio.bin \
  /lib/firmware/brcm/

cp -L /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio.clm_blob \
  /lib/firmware/brcm/
```

Parinktis `-L` leidžia kopijuoti failus, į kuriuos nukreipia simbolinės nuorodos į Cypress mikroprogramas.

### 5.2. Originalios NVRAM konfigūracijos išgavimas iš Android

Ieškodamas tinkamos Wi-Fi konfigūracijos grįžau prie originalios Android sistemos paleidimo žurnalo, kurį anksčiau išsaugojau per UART. Jame radau šias eilutes:

```text
[   24.053683@2] F1 signature OK, socitype:0x1 chip:0x4354 rev:0x1 pkg:0x0
[   24.071452@2] Final fw_path=/vendor/etc/wifi/WT6354/fw_bcm4354a1_ag.bin
[   24.077984@2] Final nv_path=/vendor/etc/wifi/WT6354/nvram_ap6354.txt
[   24.084330@2] Final clm_path=/vendor/etc/wifi/WT6354/clm.blob
[   24.175169@2] dhd_os_open_image1: /vendor/etc/wifi/WT6354/nvram_ap6354.txt (3313 bytes) open success
```

Taip pavyko nustatyti ne tik BCM4354 lusto modelį, bet ir tikslų originalaus NVRAM failo pavadinimą bei vietą.

Tame pačiame žurnale Android branduolys pateikė gamyklinį eMMC skaidinių išdėstymą. Skaidinį `vendor` aprašė ši eilutė:

```text
[    2.811209@0] meson-mmc: [mmcblk0p16]               vendor  offset 0x00005d600000, size 0x000010000000
```

Šiuos duomenis taip pat patvirtino anksčiau gamykliniame U-Boot gauta skaidinių lentelė:

```bash
mmc dev 1
mmcinfo
mmc part
```

`mmc part` išvesties fragmentas (kiti skaidiniai praleisti):

```text
Partition Map for MMC device 1  --   Partition Type: AML

Part   Start     Sect x Size Type  name
 15 3059712 524288    512 U-Boot vendor
```

Pradinis sektorius – 3059712, sektorių skaičius – 524288, sektoriaus dydis – 512 baitų. Perskaičiavus į baitus gaunamos tos pačios reikšmės kaip Android žurnale:

```text
Offset: 3059712 × 512 = 1566572544 = 0x5d600000
Size:    524288 × 512 =  268435456 = 0x10000000 (256 MiB)
```

Armbian aplinkoje patikrinus su `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS` paaiškėjo, kad eMMC pasiekiama kaip visas įrenginys `/dev/mmcblk1`, be atskirų Android skaidinių: gamyklinė Amlogic skaidinių lentelė nebuvo atpažįstama kaip standartinė MBR/GPT lentelė. Svarbu, kad pavadinimas `/dev/mmcblk0p16` iš Android žurnalo priklauso gamyklinei sistemai, o ne Armbian laikmenų numeracijai.

Todėl vietoje neegzistuojančio blokinio skaidinio Vendor failų sistemą prijungiau tiesiai iš eMMC per loop įrenginį, naudodamas nustatytą poslinkį ir dydį. Šiame etape originali Android sistema dar buvo vidinėje atmintyje.

Armbian aplinkoje:

```bash
mkdir -p /mnt/android-vendor

mount -t ext4 \
  -o ro,noload,loop,offset=$((0x5d600000)),sizelimit=$((0x10000000)) \
  /dev/mmcblk1 /mnt/android-vendor
```

Skaidinys prijungiamas tik skaityti, neatkuriant EXT4 žurnalo operacijų.

> [!IMPORTANT]
> Vendor poslinkis atitinka šio priedėlio gamyklinį skaidinių išdėstymą. Prieš naudojant kitame įrenginyje būtina patikrinti skaidinių lentelę.

Nukopijuojame originalią NVRAM konfigūraciją:

```bash
cp /mnt/android-vendor/etc/wifi/WT6354/nvram_ap6354.txt \
  /lib/firmware/brcm/brcmfmac4354-sdio.txt
```

Papildomai išsaugome Bluetooth mikroprogramą:

```bash
find /mnt/android-vendor -type f -name 'BCM4354.hcd'
```

Rastą failą `BCM4354.hcd` nukopijuojame į `/lib/firmware/brcm/`, naudodami `find` grąžintą kelią.

Galutinis failų rinkinys:

| Failas | Šaltinis |
|---|---|
| brcmfmac4354-sdio.bin | Debian |
| brcmfmac4354-sdio.clm_blob | Debian |
| brcmfmac4354-sdio.txt | Android: nvram_ap6354.txt |
| BCM4354.hcd | Android |

Bluetooth veikimas atskirai netikrintas.

Atjungiame Vendor skaidinį:

```bash
umount /mnt/android-vendor
```

### 5.3. Wi-Fi tvarkyklės įkėlimas iš naujo

```bash
modprobe -r brcmfmac
modprobe brcmfmac
ip link set wlan0 up
```

Patikra:

```bash
ip link show wlan0
iw dev wlan0 scan | grep SSID
```

Po to sąsaja pradėjo aptikti belaidžius tinklus.

### 5.4. Ryšio konfigūravimas

Wi-Fi konfigūruoti naudotas Netplan su systemd-networkd.

Failo `/etc/netplan/99-wifi.yaml` pavyzdys:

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

Pritaikome konfigūraciją:

```bash
chmod 600 /etc/netplan/99-wifi.yaml
netplan generate
netplan apply
```

Patikriname ryšį:

```bash
hostname -I
ping -c 3 google.com
```

Įjungiame SSH:

```bash
systemctl enable --now ssh
```

Toliau galima dirbti nuotoliniu būdu.

## 6. Atsarginės Android kopijos kūrimas

Prieš keičiant eMMC skaidinių išdėstymą sukūriau visą atsarginį vidinės atminties atvaizdą. Anksčiau per U-Boot taip pat buvo išsaugotos atskiros tarnybinės sritys, tačiau turint visą atvaizdą atskirų šių sričių kopijų nebereikia.

Atsarginė kopija sukurta Armbian sistemoje, paleistoje iš microSD.

Patikriname laikmenas:

```bash
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /root
```

Mano atveju:

```text
/dev/mmcblk0    — microSD
/dev/mmcblk0p2  — Armbian šakninė failų sistema
/dev/mmcblk1    — eMMC
```

eMMC skaidiniai neturi būti prijungti. microSD kortelėje turi būti bent 8 GiB laisvos vietos.

Sukuriame katalogą:

```bash
mkdir -p /root/android-backup
```

Kopijuojame eMMC naudotojo sritį:

```bash
dd if=/dev/mmcblk1 \
  of=/root/android-backup/emmc-full.img \
  bs=4M status=progress conv=fsync
```

Kopijuojame aparatinės įkrovos skaidinius:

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

Patikriname pagrindinį atvaizdą baitas po baito:

```bash
cmp /dev/mmcblk1 /root/android-backup/emmc-full.img \
  && echo "BACKUP OK"
```

Kontrolinės sumos:

```bash
cd /root/android-backup
sha256sum *.img > SHA256SUMS
sha256sum -c SHA256SUMS
ls -lh
sync
```

Bendras atsarginės kopijos dydis buvo apie 7,3 GiB.

### Atsarginės kopijos perkėlimas į kompiuterį

Iš pradžių svarsčiau kopijavimą per USB laikmeną arba SSH. Galiausiai patogiau buvo išimti microSD kortelę ir perskaityti ją tiesiogiai Windows kompiuteryje naudojant DiskInternals Linux Reader.

Nukopijavus failus, kontrolinės sumos dar kartą patikrintos per PowerShell:

```powershell
Get-FileHash .\emmc-full.img -Algorithm SHA256
Get-FileHash .\emmc-boot0.img -Algorithm SHA256
Get-FileHash .\emmc-boot1.img -Algorithm SHA256
```

Visos kontrolinės sumos sutapo.

Atsarginė kopija sukurta prieš keičiant eMMC skaidinių išdėstymą, tačiau jau pakeitus kai kuriuos U-Boot kintamuosius.

RPMB sritis į atsarginę kopiją neįtraukta. Viso Android atvaizdo įrašymas atgal dar neišbandytas.

## 7. Automatinis paleidimas iš microSD

Prieš diegiant Armbian į eMMC buvo sukonfigūruotas automatinis paleidimas iš microSD, išlaikant numatytąją Android paleidimo komandą.

Gamyklinio U-Boot konsolėje:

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

Išsaugome nustatymus:

```bash
saveenv
reset
```

Priedėlis pradėjo automatiškai paleisti Armbian iš paruoštos microSD kortelės.

## 8. eMMC paruošimas

Naudotoje versijoje nebuvo komandos `armbian-install`, tačiau kataloge `/root` buvo diegimo scenarijus:

```text
install-aml.sh
```

Scenarijaus turinį galima peržiūrėti komanda:

```bash
cat /root/install-aml.sh
```

Scenarijuje numatytas MBR sukūrimas, pirmųjų 442 baitų ir įkrovos programos srities nuo pirmojo sektoriaus pabaigos iki 4 MiB ribos išsaugojimas, taip pat įkrovos failų ir šakninės failų sistemos perkėlimas. Šią schemą naudojau kaip pagrindą, tačiau automatiškai scenarijaus nevykdžiau: jo skaidinių išdėstymas paliktų daugiau nepanaudotos vietos, o perkeliant visą `/root` būtų nukopijuotas ir atsarginis Android atvaizdas.

### 8.1. Gamyklinis eMMC skaidinių išdėstymas

Naujam skaidinių išdėstymui apskaičiuoti naudota visa lentelė, išsaugota dar tiriant gamyklinį U-Boot (žr. 5.2 skyrių):

```bash
mmc dev 1
mmcinfo
mmc part
```

Išvestyje nurodyta `Partition Type: AML`. Sektoriaus dydis – 512 baitų.

| Skaidinys | Pradinis sektorius | Sektorių skaičius |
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

Svarbiausios sritys gamyklinei įkrovos programai išsaugoti:

| Sritis | Vieta |
|---|---|
| Bootloader | 0–4 MiB |
| Reserved | 36–100 MiB |
| Cache | 108–1228 MiB |
| Environment | 1236–1244 MiB |
| Logo | 1252–1260 MiB |
| Recovery | 1268–1292 MiB |
| Android Boot | 1372–1388 MiB |

Sričių ribos MiB apskaičiuotos pagal pradinius sektorius ir sektorių skaičių: kiekvienas sektorius užima 512 baitų, o 1 MiB atitinka 2048 sektorius. Pavyzdžiui, `env` pradžia – `2531328 / 2048 = 1236 MiB`, dydis – `16384 / 2048 = 8 MiB`.

U-Boot aplinkos vietą taip pat patvirtino paleidimo žurnalas:

```text
mmc env offset: 0x4d400000
```

### 8.2. Naujasis skaidinių išdėstymas

Linux įkrovos skaidinys sukurtas srityje, kurią anksčiau naudojo Android Cache.

| Sritis | Pradžia | Pabaiga | Dydis |
|---|---:|---:|---:|
| Tarnybinė sritis | 0 MiB | 128 MiB | 128 MiB |
| BOOT_EMMC (FAT32) | 128 MiB | 1152 MiB | 1 GiB |
| Tarnybinė sritis | 1152 MiB | 1536 MiB | 384 MiB |
| ROOT_EMMC (EXT4) | 1536 MiB | eMMC pabaiga | 5,8 GiB |

Toks išdėstymas leidžia gamyklinę įkrovos programą, Reserved sritį ir U-Boot aplinką palikti už naujų failų sistemų ribų.

FAT32 skaidinio pradžia pasirinkta ties 128 MiB (`262144` sektoriai), dydis – 1024 MiB (`2097152` sektoriai). Skaidinys visas telpa buvusioje Cache srityje ir baigiasi prieš `env`. Šakninis skaidinys prasideda ties 1536 MiB (`3145728` sektoriai), už anksčiau išvardytų tarnybinių sričių.

Iš viso už Linux skaidinių ribų palikta 512 MiB. Išsaugoti veikiančią Android sistemą nebuvo siekiama: be kita ko, bus perrašyta dalis Vendor srities.

## 9. Naujos skaidinių lentelės kūrimas

> [!CAUTION]
> Toliau pateiktos komandos keičia eMMC turinį. Prieš jas vykdant būtina turėti patikrintą atsarginę kopiją atskiroje laikmenoje. Kiekviename etape reikia patikrinti blokinių įrenginių pavadinimus.

Įsitikiname, kad sistema paleista iš microSD, o eMMC skaidiniai neprijungti:

```bash
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Išsaugome pirmuosius 4 MiB eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/emmc-boot-current.bin \
  bs=1M count=4
```

Sukuriame naują DOS/MBR skaidinių lentelę:

```bash
printf 'label: dos\nunit: sectors\nstart=262144,size=2097152,type=c\nstart=3145728,type=83\n' \
  | sfdisk --wipe never --wipe-partitions never /dev/mmcblk1
```

### 9.1. Įkrovos programos vientisumo patikra

Nepaisant parinkčių `--wipe never` ir `--wipe-partitions never`, keli baitai pirmajame eMMC sektoriuje buvo pakeisti.

Patikra:

```bash
cmp -n 442 /root/emmc-boot-current.bin /dev/mmcblk1
```

Rezultatas:

```text
/root/emmc-boot-current.bin /dev/mmcblk1 differ: byte 441, line 1
```

Nustatome konkrečius pakeitimus:

```bash
cmp -l -n 446 /root/emmc-boot-current.bin /dev/mmcblk1
```

Faktinis rezultatas:

```text
441   0 346
442   0 356
443   0 337
```

`cmp -l` baitų reikšmes pateikia aštuntaine skaičiavimo sistema.

Šešioliktainėje skaičiavimo sistemoje:

| Baito numeris | Prieš | Po |
|---|---|---|
| 441 | 00 | E6 |
| 442 | 00 | EE |
| 443 | 00 | DF |

Pakeitimai atlikti MBR disko identifikatoriaus srityje.

Patikriname likusią pirmųjų 4 MiB dalį po pirmojo sektoriaus:

```bash
cmp -i 512 -n 4193792 \
  /root/emmc-boot-current.bin /dev/mmcblk1
```

Skirtumų nenustatyta.

### 9.2. Pirmųjų 442 baitų atkūrimas

Vadovaudamiesi originalaus diegimo scenarijaus `install-aml.sh` algoritmu, atkuriame pirmuosius 442 baitus:

```bash
dd if=/root/emmc-boot-current.bin \
  of=/dev/mmcblk1 \
  bs=1 count=442 conv=notrunc,fsync
```

Pakartojame patikras:

```bash
cmp -n 442 /root/emmc-boot-current.bin /dev/mmcblk1
```

```bash
cmp -i 512 -n 4193792 \
  /root/emmc-boot-current.bin /dev/mmcblk1
```

Abi komandos baigtos nepranešus apie skirtumus.

441 ir 442 baitai atkurti. Pakeistas 443 baitas liko kaip naujojo disko identifikatoriaus dalis. Viso pirmojo sektoriaus atkurti negalima, nes taip būtų sunaikinta nauja skaidinių lentelė.

Patikriname galutinį skaidinių išdėstymą:

```bash
sfdisk -d /dev/mmcblk1
```

Rezultatas:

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

## 10. Formatavimas ir sistemos perkėlimas

### 10.1. Failų sistemų kūrimas

```bash
mkfs.vfat -F 32 -n BOOT_EMMC /dev/mmcblk1p1
```

```bash
mkfs.ext4 -L ROOT_EMMC -m 0 /dev/mmcblk1p2
```

Parinktis `-m 0` išjungia EXT4 blokų rezervavimą privilegijuotajam naudotojui.

Prijungiame skaidinius:

```bash
mkdir -p /mnt/emmc
mount /dev/mmcblk1p2 /mnt/emmc

mkdir -p /mnt/emmc/boot
mount /dev/mmcblk1p1 /mnt/emmc/boot
```

Patikra:

```bash
findmnt /mnt/emmc
findmnt /mnt/emmc/boot
```

### 10.2. Šakninės failų sistemos perkėlimas

Perkėlimui naudotas `rsync`.

Jei reikia:

```bash
apt install rsync
```

Kopijuojame sistemą išsaugodami failų savininkus, prieigos teises, kietąsias nuorodas, ACL ir išplėstinius atributus:

```bash
rsync -aHAXx --numeric-ids --info=progress2 \
  --exclude='/root/android-backup/' \
  --exclude='/var/log.hdd/' \
  --exclude='/mnt/*' \
  --exclude='/tmp/*' \
  --exclude='/boot/*' \
  / /mnt/emmc/
```

Atsarginis Android atvaizdas nekopijuojamas, nes jo dydis viršija laisvą vietą eMMC šakniniame skaidinyje. Jei yra kitų didelių atsarginių kopijų, jų taip pat nereikia kopijuoti. Perkeliant sistemą PuTTY kartojosi `rsync` eigos eilutės; baigus patikrinau tikrąjį paskirties skaidinio turinį ir užimtą vietą.

Patikriname rezultatą:

```bash
df -h /mnt/emmc
ls /mnt/emmc
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk1p2  5.7G  1.5G  4.2G  26% /mnt/emmc
```

### 10.3. Įkrovos failų perkėlimas

```bash
findmnt /mnt/emmc/boot
```

```bash
rsync -rt --exclude='*.bin' /boot/ /mnt/emmc/boot/
```

`*.bin` išimtis naudota siekiant praleisti atskirų Android sričių atsargines kopijas, anksčiau išsaugotas `/boot`.

Naudojant kitas versijas, prieš taikant šią išimtį reikia patikrinti įkrovos skaidinio turinį.

Sukuriame papildomos įkrovos programos kopiją:

```bash
cp /mnt/emmc/boot/u-boot.ext \
  /mnt/emmc/boot/u-boot.emmc
```

### 10.4. extlinux konfigūravimas

Pakeičiame šakninės failų sistemos parametrą:

```bash
sed -i 's/root=UUID=[^ ]*/root=LABEL=ROOT_EMMC/' \
  /mnt/emmc/boot/extlinux/extlinux.conf
```

Galutinė konfigūracija:

```text
label Armbian_community
  kernel /Image
  initrd /uInitrd
  fdt /dtb/amlogic/meson-gxl-s905x-p212.dtb
  append root=LABEL=ROOT_EMMC rootflags=data=writeback console=ttyAML0,115200n8 console=tty0 rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0
```

### 10.5. fstab konfigūravimas

```bash
mkdir -p /mnt/emmc/var/log.hdd /mnt/emmc/tmp
chmod 1777 /mnt/emmc/tmp
```

```bash
printf 'LABEL=ROOT_EMMC / ext4 defaults,noatime,errors=remount-ro 0 1\nLABEL=BOOT_EMMC /boot vfat defaults 0 2\ntmpfs /tmp tmpfs defaults,nosuid 0 0\n' \
  > /mnt/emmc/etc/fstab
```

Failo `/mnt/emmc/etc/fstab` turinys:

```fstab
LABEL=ROOT_EMMC / ext4 defaults,noatime,errors=remount-ro 0 1
LABEL=BOOT_EMMC /boot vfat defaults 0 2
tmpfs /tmp tmpfs defaults,nosuid 0 0
```

### 10.6. Patikra prieš paleidimą

```bash
sync
cat /mnt/emmc/etc/fstab
cat /mnt/emmc/boot/extlinux/extlinux.conf
df -h /mnt/emmc /mnt/emmc/boot
```

Rezultatas:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk1p2  5.7G  1.5G  4.2G  26% /mnt/emmc
/dev/mmcblk1p1 1022M  140M  883M  14% /mnt/emmc/boot
```

Atjungiame skaidinius ir išjungiame priedėlį:

```bash
sync
umount /mnt/emmc/boot
umount /mnt/emmc
poweroff
```

Išimame microSD kortelę.

## 11. Pirmasis paleidimas iš eMMC

Pirmasis paleidimas atliktas rankiniu būdu, neišsaugant naujos automatinio paleidimo konfigūracijos.

Gamyklinio U-Boot konsolėje:

```bash
mmc dev 1 0
fatls mmc 1:1 /
```

Įkeliame papildomą U-Boot:

```bash
fatload mmc 1:1 0x1000000 u-boot.emmc
```

Sėkmingai perskaičius failą:

```bash
go 0x1000000
```

Armbian sėkmingai pasileido be microSD kortelės.

Patikriname šakninės failų sistemos vietą:

```bash
findmnt -n -o SOURCE /
lsblk
df -h /
```

Rezultatas:

```text
/dev/mmcblk1p2
```

Šakninė failų sistema yra vidinėje eMMC atmintyje.

## 12. Automatinis paleidimas iš eMMC

Po sėkmingo rankinio paleidimo sukonfigūruotas nuolatinis automatinis paleidimas, pirmenybę teikiant microSD avariniam atkūrimui.

Gamyklinio U-Boot konsolėje:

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

Patikriname nustatymus:

```bash
printenv bootdelay boot_sd boot_emmc bootcmd
```

Išsaugome:

```bash
saveenv
reset
```

Paleidus iš naujo, priedėlis automatiškai paleido Armbian iš vidinės atminties.

Jei įdėta paruošta microSD kortelė, pirmiausia bandoma paleisti iš jos.

### Tinklo patikra

```bash
hostname -I
ping -c 3 google.com
python3 --version
```

Rezultatas:

```text
3 packets transmitted, 3 received, 0% packet loss
Python 3.13.5
```

Perkėlus sistemą, Wi-Fi ir SSH veikė be papildomos konfigūracijos.

## 13. Sistemos atnaujinimas

Naudota Armbian Community versija prijungta prie Beta saugyklos ir naudoja `trunk` paketus.

Kad nesutrikdyčiau patikrintos aparatinės įrangos konfigūracijos, nusprendžiau laikinai sustabdyti branduolio, DTB, BSP ir mikroprogramų atnaujinimus.

Patikriname galimus atnaujinimus:

```bash
apt update
apt list --upgradable
```

Patikriname įdiegtus komponentus:

```bash
dpkg -l | grep -E 'linux-image|linux-dtb|linux-u-boot|armbian|firmware'
apt-mark showhold
```

Sustabdome šių paketų atnaujinimą:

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

Atnaujiname likusius paketus:

```bash
apt upgrade
apt clean
reboot
```

Paleidus iš naujo:

```bash
uname -r
cat /etc/debian_version
hostname -I
ping -c 3 google.com
df -h /
apt-mark showhold
```

Armbian versija po atnaujinimo (patvirtinta galutinėje Fastfetch ekrano nuotraukoje):

```text
26.11.0-trunk.167
```

Branduolys liko nepakitęs:

```text
6.18.64-current-meson64
```

Paketų atnaujinimo sustabdymas yra laikina priemonė. Naujas branduolio ir mikroprogramų versijas rekomenduojama pirmiausia išbandyti microSD kortelėje. Apribojimui panaikinti naudojama `apt-mark unhold`.

## 14. Įdiegtos Armbian sistemos atsarginės kopijos kūrimas

Baigęs diegimą sukūriau antrą visą atsarginį eMMC atvaizdą – šį kartą su sukonfigūruota Armbian sistema.

Priedėlis vėl paleistas iš microSD.

Laikmenų patikra:

```bash
sudo -i
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /root
```

Prieš kopijuojant reikia įsitikinti, kad eMMC skaidiniai neprijungti, o microSD kortelėje yra pakankamai laisvos vietos antrajam atvaizdui.

Sukuriame katalogą:

```bash
mkdir -p /root/armbian-backup
```

Kopijuojame eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/armbian-backup/emmc-full.img \
  bs=4M status=progress conv=fsync
```

Kopijuojame aparatinės įkrovos skaidinius:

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

Patikriname:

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

Abu atsarginiai atvaizdai – Android ir Armbian – išsaugoti atskirai nuo priedėlio vidinės atminties.

Įkraunamoji microSD kortelė palikta diagnostikai ir atkūrimui. Visų atvaizdų įrašymas atgal dar neišbandytas.

## 15. Rezultatas

![Fastfetch and eMMC partitions](images/fastfetch-emmc.png)

Priedėlis veikia be išorinių laikmenų. Gamyklinis U-Boot išsaugotas, Wi-Fi ir SSH veikia.

Bluetooth ir aparatinis vaizdo dekodavimas atskirai netikrinti.

## Pastaba dėl atkuriamumo

Pateikti gamyklinio UART žurnalo fragmentai, skaidinių lentelė, MBR patikros rezultatai ir šakninės failų sistemos vieta paimti iš faktinės išvesties. Visi žurnalai ir atsarginiai atvaizdai neskelbiami. Kai kurios tarpinės komandos (DEB paketo išpakavimas, failų perkėlimas ir tinklo konfigūravimas) pateiktos atkuriama forma pagal išsaugotus rezultatus, o ne kaip pažodinis viso terminalo seanso įrašas.

## Naudingos nuorodos

- [Armbian — aml-s9xx-box](https://www.armbian.com/boards/aml-s9xx-box/)
- [Armbian Forum — Amlogic CPU Boxes](https://forum.armbian.com/forum/192-amlogic-cpu-boxes/)
- [Armbian Build Framework](https://github.com/armbian/build)
- [U-Boot dokumentacija](https://docs.u-boot.org/en/v2024.01/usage/environment.html)
- [Debian — firmware-brcm80211](https://packages.debian.org/trixie/firmware-brcm80211)
- [Paketo firmware-brcm80211 turinys](https://packages.debian.org/trixie/all/firmware-brcm80211/filelist)
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)
- [DiskInternals Linux Reader](https://www.diskinternals.com/linux-reader/)

## Licencija

Originali straipsnio medžiaga ir nuotraukos platinamos pagal [CC BY 4.0](LICENSE) licenciją. Trečiųjų šalių medžiagai taikomos atitinkamos jos licencijos.
