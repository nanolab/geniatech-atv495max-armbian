# Встановлення Armbian на Geniatech ATV495Max (Go3 / BITĖ)

[English](README.md) | [Lietuvių](README.lt.md) | **Українська**

Встановлення Linux у внутрішню пам’ять eMMC зі збереженням заводського U-Boot та відновленням роботи Wi-Fi.

## Передісторія

До мене потрапила телевізійна приставка Geniatech ATV495Max, яку використовували для перегляду інтернет-телебачення Go3 / BITĖ у Литві. Я вирішив встановити на неї Linux і використовувати як невеликий домашній сервер.

![Geniatech ATV495Max](images/device.jpg)

## Апаратні характеристики

| Компонент | Характеристики |
|---|---|
| Модель | Geniatech ATV495Max |
| SoC | Amlogic S905X |
| CPU | 4 × ARM Cortex-A53, 64-bit |
| Частота CPU | До 1,51 ГГц |
| GPU | Mali-450 |
| RAM | 2 ГБ |
| eMMC | 8 ГБ |
| Wi-Fi | Broadcom BCM4354 |
| Заводська ОС | Android 9 |
| Ревізія плати | RMN171128_V1.3 |
| Маркування дати на платі | 2018-10-19 |
| Ідентифікатор плати | S905X_GTBXBM_2G |
| U-Boot | 2015.01-g3c0f2bc |
| Дата збірки U-Boot | 2023-06-15 |
| Живлення | DC 5 V |

## 1. Перші спроби завантаження та підключення UART

Спочатку я спробував звичайний спосіб запуску Armbian із зовнішнього накопичувача. Спроба з USB-флешкою не вдалася. Потім я вставив підготовлену microSD, затиснув кнопку Reset і підключив живлення. На цьому етапі я не вводив жодних команд і навмисно нічого не записував у внутрішню пам’ять.

Після цієї спроби приставка залишалася на заставці й перестала нормально завантажувати навіть оригінальний Android.

Під час початкових експериментів, поки Android ще був доступний, відомості про платформу вдалося отримати через ADB. У Windows:

```powershell
adb shell getprop | findstr /i "gxl p212 amlogic hardware board bootloader"
```

Фрагмент виводу:

```text
[ro.board.platform]: [gxl]
[ro.boot.boardname]: [S905X_GTBXBM_2G]
[ro.boot.hardware]: [amlogic]
[ro.product.board]: [TriaPlayBox]
```

Отримати розмітку та журнал recovery через ADB не вдалося:

```powershell
adb shell cat /proc/partitions
adb shell cat /cache/recovery/last_log
```

Обидві команди повертали `Permission denied`. Для діагностики зависання й доступу до завантажувача довелося розібрати приставку та підключитися через UART.

### Лицьовий бік плати

![Лицьовий бік плати](images/pcb-front.jpg)

### Зворотний бік плати

![Зворотний бік плати](images/pcb-back.jpg)

Описаний спосіб перевірено на апаратній ревізії RMN171128_V1.3. Інші ревізії пристрою можуть відрізнятися.

Контакти UART розташовані між двома USB-роз’ємами. Я використовував USB–UART адаптер FT232RL і три дроти Dupont. Підключення вдалося виконати без паяння.

![USB–UART адаптер](images/uart-adapter.jpg)

Підійде й інший USB–UART адаптер із логічними рівнями 3,3 В (не 5 В). TX і RX з’єднуються перехресно, GND — безпосередньо. VCC не підключається, приставка живиться від власного блока живлення.

![Підключення UART](images/uart-connected.jpg)

Для роботи з послідовною консоллю використовувався PuTTY. Параметри підключення: **115200, 8N1, Flow control: None**.

> [!WARNING]
> Встановлення Armbian у внутрішню пам’ять знищує працездатну систему Android. Перед зміною розмітки eMMC необхідно створити повний резервний образ і зберегти його на окремому накопичувачі.

## 2. Заводський U-Boot і відновлення Android

Під час увімкнення приставки через UART відображається журнал завантаження. Автоматичне завантаження можна перервати натисканням Ctrl+C, якщо це дозволяє конфігурація завантажувача.

Заводський завантажувач виводить повідомлення:

```text
Hit Enter or space or Ctrl+C key to stop autoboot -- :
```

Після переривання завантаження з’являється запрошення консолі:

```text
gxl_stvs9_v1#
```

Вивчення журналу UART дало змогу підтвердити модель платформи, обсяг пам’яті та версію завантажувача:

```text
U-Boot 2015.01-g3c0f2bc (Jun 15 2023 - 12:04:27)
DRAM:  2 GiB
chipset=S905X
boardname=S905X_GTBXBM_2G
```

Для вивчення конфігурації використовувалася команда:

```bash
printenv
```

Повний вивід я зберіг локально: він містить, зокрема, індивідуальні ідентифікатори пристрою.

Під час подальших експериментів з U-Boot значення `bootdelay` було змінено на `-1`. Це вимкнуло автоматичний запуск Android. Точну причину початкового зависання після спроби завантаження з microSD не встановлено.

Перевірка:

```bash
printenv bootdelay
printenv bootcmd
```

Результат:

```text
bootdelay=-1
bootcmd=run storeboot
```

На цьому етапі відсутність автоматичного завантаження пояснювалася значенням `bootdelay=-1`. Сам Android, як показала подальша перевірка, залишався працездатним.

Оригінальну систему вдалося запустити вручну:

```bash
run bootcmd
```

Після перевірки Android було відновлено автоматичне завантаження із затримкою в три секунди:

```bash
setenv bootdelay 3
saveenv
reset
```

Android знову почав завантажуватися нормально. Затримка також дала змогу без поспіху переривати завантаження через Ctrl+C.

Встановлювати `bootdelay=-1` для повторення описаної процедури не потрібно.

### Особливості заводського завантажувача

Аналіз змінних середовища показав, що заводський U-Boot використовує власну послідовність завантаження й оновлення системи.

Штатна команда завантаження Android:

```text
bootcmd=run storeboot
```

У збереженому середовищі U-Boot змінні `checkupdate`, `recovery_from_sdcard` та `recovery_from_udisk` містили звернення до `auto_update.ubt` і `factory_update_param.ubt`. Це штатні файли операторської процедури оновлення.

Журнал запуску зі встановленою microSD підтвердив, що завантажувач справді намагався прочитати перший із них:

```text
check auto update...
reading auto_update.ubt
** Unable to read file auto_update.ubt **
```

Стандартний механізм запуску Armbian через `aml_autoscript` у цьому випадку не спрацював.

Замість заміни заводського завантажувача було вирішено використати chainloading — запуск додаткового U-Boot безпосередньо з оперативної пам’яті.

## 3. Підготовка microSD

Використовувався такий образ Armbian Community:

```text
Armbian_community_26.11.0-trunk.137_Aml-s9xx-box_trixie_current_6.18.64_minimal.img.xz
```

- Debian 13 Trixie
- ARM64
- Linux 6.18.64-current-meson64
- Minimal

Джерело: [Armbian — Amlogic S9xx TV Boxes](https://www.armbian.com/boards/aml-s9xx-box/)

Образ було записано на карту microSD обсягом 32 ГБ.

На завантажувальному розділі FAT необхідно створити копію файла:

```text
u-boot-s905x-s912
```

під назвою:

```text
u-boot.ext
```

Під час вибору Device Tree я орієнтувався на платформу GXL/S905X, раніше визначену через ADB та UART. У журналі заводського U-Boot також був список вбудованих DTB:

```text
aml_dt soc: S905X platform: GTBXBM variant: 2G
  dtb 0 soc: S905D   plat: GTBXBM   vari: 2G
  dtb 1 soc: S905D   plat: GTBXQM   vari: 2G
  dtb 2 soc: S905X   plat: GTBXBM   vari: 2G
  dtb 3 soc: gxl   plat: p212   vari: 2g
Find match dtb: 2
```

Заводська прошивка вибирала власний DTB GTBXBM, а P212 був серед альтернатив. Для Armbian я використав доступний в образі DTB P212 для S905X. Його придатність підтвердилася успішним запуском системи, а не лише наявністю рядка в журналі.

У файлі `extlinux/extlinux.conf` вибрано Device Tree:

```text
/dtb/amlogic/meson-gxl-s905x-p212.dtb
```

Робоча конфігурація:

```text
label Armbian_community
  kernel /Image
  initrd /uInitrd
  fdt /dtb/amlogic/meson-gxl-s905x-p212.dtb
  append root=UUID=<ROOT_UUID> rootflags=data=writeback console=ttyAML0,115200n8 console=tty0 rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0
```

Замість `<ROOT_UUID>` зберігається UUID кореневого розділу з початкової конфігурації образу.

## 4. Перший запуск Armbian

Після встановлення microSD необхідно увійти до консолі заводського U-Boot.

Перевіряємо доступні накопичувачі:

```bash
mmc list
```

Результат:

```text
SDIO Port B: 0
SDIO Port C: 1
```

Призначення накопичувачів перевірено через `mmc dev 0`, `mmcinfo` та `mmc dev 1`, `mmcinfo`. Перший визначався як SD-карта обсягом 29,5 ГіБ, другий — як MMC 5.1 обсягом 7,3 ГіБ (`8GTF4`).

Отже, у заводському U-Boot MMC 0 — microSD, MMC 1 — eMMC. Це нумерація цього пристрою.

Перевіряємо карту пам’яті та вміст завантажувального розділу:

```bash
mmc dev 0
mmcinfo
fatls mmc 0:1 /
```

У збереженому виводі `fatls` були обидва однакового розміру файли:

```text
646455   u-boot-s905x-s912
646455   u-boot.ext
```

Завантажуємо додатковий U-Boot в оперативну пам’ять за адресою `0x1000000`. Така адреса також фігурує в заводському журналі та середовищі як `dtb_mem_addr`; працездатність її використання для chainloading перевірено безпосередньо запуском:

```bash
fatload mmc 0:1 0x1000000 u-boot.ext
```

Після успішного читання файла передаємо йому керування:

```bash
go 0x1000000
```

Armbian успішно завантажився з microSD. Заводський U-Boot і розділи Android на цьому етапі залишалися на своїх місцях.

![Вітальний екран Armbian](images/armbian-welcome.png)

## 5. Відновлення Wi-Fi Broadcom BCM4354

Після запуску Armbian бездротова мережа не працювала.

Діагностика:

```bash
dmesg | grep -Ei 'brcm|firmware|wlan'
ip link
```

Для визначення точного чипа та його заводської конфігурації використовувався раніше збережений через UART журнал завантаження Android (див. розділ 5.2). Він підтвердив BCM4354 і шлях до NVRAM. Для Linux знадобилися мікропрограми з Debian та оригінальна конфігурація NVRAM з Android.

Подальші операції із системними файлами виконувалися від root:

```bash
sudo -i
```

### 5.1. Видобування мікропрограм із Debian

Використовувався пакет:

```text
firmware-brcm80211_20250410-2_all.deb
```

Джерело: [Debian — firmware-brcm80211](https://packages.debian.org/trixie/firmware-brcm80211)

Пакет було завантажено окремо й перенесено на приставку. Встановлювати його повністю не знадобилося, оскільки в Armbian уже був власний пакет `armbian-firmware`.

Розпаковування DEB-пакета:

```bash
mkdir -p /tmp/brcm-firmware

dpkg-deb -x firmware-brcm80211_20250410-2_all.deb \
  /tmp/brcm-firmware
```

Перевіряємо потрібні файли:

```bash
ls -l /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio*
```

Копіюємо мікропрограми:

```bash
mkdir -p /lib/firmware/brcm

cp -L /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio.bin \
  /lib/firmware/brcm/

cp -L /tmp/brcm-firmware/usr/lib/firmware/brcm/brcmfmac4354-sdio.clm_blob \
  /lib/firmware/brcm/
```

Параметр `-L` використовується для розіменування символічних посилань на файли мікропрограм Cypress.

### 5.2. Видобування оригінальної NVRAM з Android

Для пошуку відповідної конфігурації Wi-Fi я повернувся до журналу завантаження оригінального Android, який раніше зберіг через UART. У ньому виявилися такі рядки:

```text
[   24.053683@2] F1 signature OK, socitype:0x1 chip:0x4354 rev:0x1 pkg:0x0
[   24.071452@2] Final fw_path=/vendor/etc/wifi/WT6354/fw_bcm4354a1_ag.bin
[   24.077984@2] Final nv_path=/vendor/etc/wifi/WT6354/nvram_ap6354.txt
[   24.084330@2] Final clm_path=/vendor/etc/wifi/WT6354/clm.blob
[   24.175169@2] dhd_os_open_image1: /vendor/etc/wifi/WT6354/nvram_ap6354.txt (3313 bytes) open success
```

Таким чином, вдалося визначити не лише модель чипа BCM4354, а й точну назву та розташування оригінального файла NVRAM.

У цьому ж журналі ядро Android виводило заводську розмітку eMMC. Для розділу `vendor` був такий рядок:

```text
[    2.811209@0] meson-mmc: [mmcblk0p16]               vendor  offset 0x00005d600000, size 0x000010000000
```

Ці дані також підтверджувалися таблицею розділів, отриманою раніше в заводському U-Boot:

```bash
mmc dev 1
mmcinfo
mmc part
```

Фрагмент виводу `mmc part` (решту розділів пропущено):

```text
Partition Map for MMC device 1  --   Partition Type: AML

Part   Start     Sect x Size Type  name
 15 3059712 524288    512 U-Boot vendor
```

Початковий сектор — 3059712, кількість секторів — 524288, розмір сектора — 512 байтів. Перерахунок у байти підтверджує значення з журналу Android:

```text
Offset: 3059712 × 512 = 1566572544 = 0x5d600000
Size:    524288 × 512 =  268435456 = 0x10000000 (256 МіБ)
```

В Armbian перевірка через `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS` показала, що eMMC доступна як цілий пристрій `/dev/mmcblk1`, без окремих розділів Android: заводська таблиця розділів Amlogic не розпізнавалася як стандартна MBR/GPT. Важливо, що назва `/dev/mmcblk0p16` із журналу Android стосується заводської системи, а не нумерації накопичувачів в Armbian.

Тому замість звернення до відсутнього блокового розділу я підключив файлову систему Vendor безпосередньо з eMMC через loop-пристрій, використовуючи отримані зміщення та розмір. Оригінальний Android на цьому етапі ще зберігався у внутрішній пам’яті.

В Armbian:

```bash
mkdir -p /mnt/android-vendor

mount -t ext4 \
  -o ro,noload,loop,offset=$((0x5d600000)),sizelimit=$((0x10000000)) \
  /dev/mmcblk1 /mnt/android-vendor
```

Розділ підключається лише для читання, без відтворення журналу EXT4.

> [!IMPORTANT]
> Зміщення Vendor стосується заводської розмітки цієї приставки. Перед використанням на іншому пристрої необхідно перевірити таблицю розділів.

Копіюємо оригінальну конфігурацію NVRAM:

```bash
cp /mnt/android-vendor/etc/wifi/WT6354/nvram_ap6354.txt \
  /lib/firmware/brcm/brcmfmac4354-sdio.txt
```

Додатково зберігаємо мікропрограму Bluetooth:

```bash
find /mnt/android-vendor -type f -name 'BCM4354.hcd'
```

Знайдений файл `BCM4354.hcd` копіюється до `/lib/firmware/brcm/` за шляхом, отриманим через `find`.

Підсумковий набір файлів:

| Файл | Джерело |
|---|---|
| brcmfmac4354-sdio.bin | Debian |
| brcmfmac4354-sdio.clm_blob | Debian |
| brcmfmac4354-sdio.txt | Android: nvram_ap6354.txt |
| BCM4354.hcd | Android |

Працездатність Bluetooth окремо не перевірялася.

Відключаємо розділ Vendor:

```bash
umount /mnt/android-vendor
```

### 5.3. Перезапуск драйвера Wi-Fi

```bash
modprobe -r brcmfmac
modprobe brcmfmac
ip link set wlan0 up
```

Перевірка:

```bash
ip link show wlan0
iw dev wlan0 scan | grep SSID
```

Після цього інтерфейс почав виявляти бездротові мережі.

### 5.4. Налаштування підключення

Для налаштування Wi-Fi використовувався Netplan із systemd-networkd.

Приклад файла `/etc/netplan/99-wifi.yaml`:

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

Застосовуємо конфігурацію:

```bash
chmod 600 /etc/netplan/99-wifi.yaml
netplan generate
netplan apply
```

Перевіряємо підключення:

```bash
hostname -I
ping -c 3 google.com
```

Активуємо SSH:

```bash
systemctl enable --now ssh
```

Подальшу роботу можна виконувати віддалено.

## 6. Резервне копіювання Android

Перед зміною розмітки eMMC було створено повний резервний образ внутрішньої пам’яті. Раніше через U-Boot також зберігалися окремі службові області, проте повний образ робить окремі копії цих областей необов’язковими.

Резервне копіювання виконувалося з Armbian, запущеного з microSD.

Перевіряємо накопичувачі:

```bash
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /root
```

У моєму випадку:

```text
/dev/mmcblk0    — microSD
/dev/mmcblk0p2  — коренева файлова система Armbian
/dev/mmcblk1    — eMMC
```

Розділи eMMC не повинні бути змонтовані. На microSD необхідно мати щонайменше 8 ГіБ вільного місця.

Створюємо каталог:

```bash
mkdir -p /root/android-backup
```

Копіюємо користувацьку область eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/android-backup/emmc-full.img \
  bs=4M status=progress conv=fsync
```

Копіюємо апаратні завантажувальні розділи:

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

Побайтова перевірка основного образу:

```bash
cmp /dev/mmcblk1 /root/android-backup/emmc-full.img \
  && echo "BACKUP OK"
```

Контрольні суми:

```bash
cd /root/android-backup
sha256sum *.img > SHA256SUMS
sha256sum -c SHA256SUMS
ls -lh
sync
```

Загальний обсяг резервної копії становив приблизно 7,3 ГіБ.

### Перенесення резервної копії на комп’ютер

Спочатку розглядалися варіанти копіювання через USB-накопичувач і SSH. Зрештою зручніше виявилося вийняти microSD і прочитати її безпосередньо на комп’ютері з Windows через DiskInternals Linux Reader.

Після копіювання контрольні суми було повторно перевірено в PowerShell:

```powershell
Get-FileHash .\emmc-full.img -Algorithm SHA256
Get-FileHash .\emmc-boot0.img -Algorithm SHA256
Get-FileHash .\emmc-boot1.img -Algorithm SHA256
```

Усі контрольні суми збіглися.

Резервну копію створено до зміни розмітки eMMC, але після зміни деяких змінних U-Boot.

Область RPMB до резервної копії не входить. Зворотний запис повного образу Android поки не перевірявся.

## 7. Автоматичне завантаження з microSD

До встановлення Armbian на eMMC було налаштовано автоматичне завантаження з microSD зі збереженням штатної команди запуску Android.

У консолі заводського U-Boot:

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

Зберігаємо налаштування:

```bash
saveenv
reset
```

Приставка почала автоматично завантажувати Armbian із підготовленої microSD.

## 8. Підготовка eMMC

У використаній збірці була відсутня команда `armbian-install`, проте в каталозі `/root` був інсталяційний скрипт:

```text
install-aml.sh
```

Вміст скрипту можна переглянути командою:

```bash
cat /root/install-aml.sh
```

У скрипті передбачено створення MBR, збереження перших 442 байтів і області завантажувача після першого сектора до позначки 4 МіБ, а також перенесення завантажувальних файлів та кореневої системи. Я використав цю схему як основу, але не запускав скрипт автоматично: його розмітка залишала більше простору невикористаним, а перенесення всього `/root` охопило б резервний образ Android.

### 8.1. Заводська розмітка eMMC

Для розрахунку нової розмітки використовувалася повна таблиця, збережена ще під час дослідження заводського U-Boot (див. розділ 5.2):

```bash
mmc dev 1
mmcinfo
mmc part
```

У виводі зазначено `Partition Type: AML`. Розмір сектора — 512 байтів.

| Розділ | Початковий сектор | Кількість секторів |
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

Найважливіші області для збереження заводського завантажувача:

| Область | Розташування |
|---|---|
| Bootloader | 0–4 МіБ |
| Reserved | 36–100 МіБ |
| Cache | 108–1228 МіБ |
| Environment | 1236–1244 МіБ |
| Logo | 1252–1260 МіБ |
| Recovery | 1268–1292 МіБ |
| Android Boot | 1372–1388 МіБ |

Межі областей у МіБ розраховано з початкових секторів і кількості секторів: кожен сектор займає 512 байтів, а 1 МіБ відповідає 2048 секторам. Наприклад, початок `env`: `2531328 / 2048 = 1236 МіБ`, розмір: `16384 / 2048 = 8 МіБ`.

Розташування середовища U-Boot також підтверджувалося журналом завантаження:

```text
mmc env offset: 0x4d400000
```

### 8.2. Нова розмітка

Завантажувальний розділ Linux було розміщено всередині області, яку раніше використовував Android Cache.

| Область | Початок | Кінець | Розмір |
|---|---:|---:|---:|
| Службова область | 0 МіБ | 128 МіБ | 128 МіБ |
| BOOT_EMMC (FAT32) | 128 МіБ | 1152 МіБ | 1 ГіБ |
| Службова область | 1152 МіБ | 1536 МіБ | 384 МіБ |
| ROOT_EMMC (EXT4) | 1536 МіБ | Кінець eMMC | 5,8 ГіБ |

Таке розташування дає змогу залишити за межами нових файлових систем заводський завантажувач, Reserved і середовище U-Boot.

Початок FAT32 вибрано на позначці 128 МіБ (`262144` сектори), розмір — 1024 МіБ (`2097152` сектори). Розділ повністю вміщується в колишньому Cache і закінчується до області `env`. Кореневий розділ починається на позначці 1536 МіБ (`3145728` сектори), за межами перелічених вище службових областей.

Загалом поза розділами Linux залишено 512 МіБ. Збереження працездатності Android не передбачалося: зокрема, буде перезаписано частину Vendor.

## 9. Створення нової таблиці розділів

> [!CAUTION]
> Наступні команди змінюють вміст eMMC. Перед їх виконанням необхідно мати перевірену резервну копію на окремому накопичувачі. Назви блокових пристроїв слід перевіряти на кожному етапі.

Переконуємося, що систему запущено з microSD, а розділи eMMC не змонтовано:

```bash
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Зберігаємо перші 4 МіБ eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/emmc-boot-current.bin \
  bs=1M count=4
```

Створюємо нову таблицю розділів DOS/MBR:

```bash
printf 'label: dos\nunit: sectors\nstart=262144,size=2097152,type=c\nstart=3145728,type=83\n' \
  | sfdisk --wipe never --wipe-partitions never /dev/mmcblk1
```

### 9.1. Перевірка цілісності завантажувача

Попри використання параметрів `--wipe never` та `--wipe-partitions never`, кілька байтів у першому секторі eMMC було змінено.

Перевірка:

```bash
cmp -n 442 /root/emmc-boot-current.bin /dev/mmcblk1
```

Результат:

```text
/root/emmc-boot-current.bin /dev/mmcblk1 differ: byte 441, line 1
```

Визначаємо конкретні зміни:

```bash
cmp -l -n 446 /root/emmc-boot-current.bin /dev/mmcblk1
```

Фактичний результат:

```text
441   0 346
442   0 356
443   0 337
```

`cmp -l` виводить значення байтів у вісімковій системі числення.

У шістнадцятковому поданні:

| Номер байта | Було | Стало |
|---|---|---|
| 441 | 00 | E6 |
| 442 | 00 | EE |
| 443 | 00 | DF |

Зміни відбулися в області ідентифікатора диска MBR.

Перевіряємо решту початкових 4 МіБ після першого сектора:

```bash
cmp -i 512 -n 4193792 \
  /root/emmc-boot-current.bin /dev/mmcblk1
```

Відмінностей не виявлено.

### 9.2. Відновлення перших 442 байтів

За аналогією з алгоритмом оригінального інсталятора `install-aml.sh` відновлюємо перші 442 байти:

```bash
dd if=/root/emmc-boot-current.bin \
  of=/dev/mmcblk1 \
  bs=1 count=442 conv=notrunc,fsync
```

Повторюємо перевірки:

```bash
cmp -n 442 /root/emmc-boot-current.bin /dev/mmcblk1
```

```bash
cmp -i 512 -n 4193792 \
  /root/emmc-boot-current.bin /dev/mmcblk1
```

Обидві команди завершилися без повідомлень про відмінності.

Відновлено байти 441 і 442. Змінений байт 443 залишився частиною нового ідентифікатора диска. Відновлювати весь перший сектор не можна, оскільки це знищить нову таблицю розділів.

Перевіряємо підсумкову розмітку:

```bash
sfdisk -d /dev/mmcblk1
```

Результат:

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

## 10. Форматування та перенесення системи

### 10.1. Створення файлових систем

```bash
mkfs.vfat -F 32 -n BOOT_EMMC /dev/mmcblk1p1
```

```bash
mkfs.ext4 -L ROOT_EMMC -m 0 /dev/mmcblk1p2
```

Параметр `-m 0` вимикає резервування блоків EXT4 для привілейованого користувача.

Монтуємо розділи:

```bash
mkdir -p /mnt/emmc
mount /dev/mmcblk1p2 /mnt/emmc

mkdir -p /mnt/emmc/boot
mount /dev/mmcblk1p1 /mnt/emmc/boot
```

Перевірка:

```bash
findmnt /mnt/emmc
findmnt /mnt/emmc/boot
```

### 10.2. Перенесення кореневої файлової системи

Для перенесення використовувався `rsync`.

За потреби:

```bash
apt install rsync
```

Копіюємо систему зі збереженням власників файлів, прав доступу, жорстких посилань, ACL та розширених атрибутів:

```bash
rsync -aHAXx --numeric-ids --info=progress2 \
  --exclude='/root/android-backup/' \
  --exclude='/var/log.hdd/' \
  --exclude='/mnt/*' \
  --exclude='/tmp/*' \
  --exclude='/boot/*' \
  / /mnt/emmc/
```

Резервний образ Android виключено з копіювання, оскільки його розмір перевищує доступний простір кореневого розділу eMMC. Якщо є інші великі резервні копії, їх також необхідно виключити. Під час перенесення в PuTTY повторювалися рядки прогресу `rsync`; після завершення я перевірив фактичний вміст і зайнятий простір на цільовому розділі.

Перевіряємо результат:

```bash
df -h /mnt/emmc
ls /mnt/emmc
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk1p2  5.7G  1.5G  4.2G  26% /mnt/emmc
```

### 10.3. Перенесення завантажувальних файлів

```bash
findmnt /mnt/emmc/boot
```

```bash
rsync -rt --exclude='*.bin' /boot/ /mnt/emmc/boot/
```

Виключення `*.bin` використовувалося для пропуску резервних копій окремих областей Android, раніше збережених у `/boot`.

В інших збірках слід перевірити вміст завантажувального розділу перед використанням цього виключення.

Створюємо копію додаткового завантажувача:

```bash
cp /mnt/emmc/boot/u-boot.ext \
  /mnt/emmc/boot/u-boot.emmc
```

### 10.4. Налаштування extlinux

Змінюємо параметр кореневої файлової системи:

```bash
sed -i 's/root=UUID=[^ ]*/root=LABEL=ROOT_EMMC/' \
  /mnt/emmc/boot/extlinux/extlinux.conf
```

Підсумкова конфігурація:

```text
label Armbian_community
  kernel /Image
  initrd /uInitrd
  fdt /dtb/amlogic/meson-gxl-s905x-p212.dtb
  append root=LABEL=ROOT_EMMC rootflags=data=writeback console=ttyAML0,115200n8 console=tty0 rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0
```

### 10.5. Налаштування fstab

```bash
mkdir -p /mnt/emmc/var/log.hdd /mnt/emmc/tmp
chmod 1777 /mnt/emmc/tmp
```

```bash
printf 'LABEL=ROOT_EMMC / ext4 defaults,noatime,errors=remount-ro 0 1\nLABEL=BOOT_EMMC /boot vfat defaults 0 2\ntmpfs /tmp tmpfs defaults,nosuid 0 0\n' \
  > /mnt/emmc/etc/fstab
```

Вміст `/mnt/emmc/etc/fstab`:

```fstab
LABEL=ROOT_EMMC / ext4 defaults,noatime,errors=remount-ro 0 1
LABEL=BOOT_EMMC /boot vfat defaults 0 2
tmpfs /tmp tmpfs defaults,nosuid 0 0
```

### 10.6. Перевірка перед запуском

```bash
sync
cat /mnt/emmc/etc/fstab
cat /mnt/emmc/boot/extlinux/extlinux.conf
df -h /mnt/emmc /mnt/emmc/boot
```

Результат:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk1p2  5.7G  1.5G  4.2G  26% /mnt/emmc
/dev/mmcblk1p1 1022M  140M  883M  14% /mnt/emmc/boot
```

Відмонтовуємо розділи та вимикаємо приставку:

```bash
sync
umount /mnt/emmc/boot
umount /mnt/emmc
poweroff
```

Виймаємо microSD.

## 11. Перший запуск з eMMC

Перший запуск виконувався вручну, без збереження нової конфігурації автоматичного завантаження.

У консолі заводського U-Boot:

```bash
mmc dev 1 0
fatls mmc 1:1 /
```

Завантажуємо додатковий U-Boot:

```bash
fatload mmc 1:1 0x1000000 u-boot.emmc
```

Після успішного читання файла:

```bash
go 0x1000000
```

Armbian успішно завантажився без microSD.

Перевіряємо розташування кореневої файлової системи:

```bash
findmnt -n -o SOURCE /
lsblk
df -h /
```

Результат:

```text
/dev/mmcblk1p2
```

Коренева файлова система розташована на внутрішній eMMC.

## 12. Автоматичне завантаження з eMMC

Після успішного ручного запуску було налаштовано постійне автоматичне завантаження з пріоритетом microSD для аварійного відновлення.

У консолі заводського U-Boot:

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

Перевіряємо налаштування:

```bash
printenv bootdelay boot_sd boot_emmc bootcmd
```

Зберігаємо:

```bash
saveenv
reset
```

Після перезавантаження приставка автоматично запустила Armbian із внутрішньої пам’яті.

За наявності підготовленої microSD спочатку здійснюється спроба завантаження з неї.

### Перевірка мережі

```bash
hostname -I
ping -c 3 google.com
python3 --version
```

Результат:

```text
3 packets transmitted, 3 received, 0% packet loss
Python 3.13.5
```

Wi-Fi та SSH після перенесення системи працювали без додаткового налаштування.

## 13. Оновлення системи

Використана збірка Armbian Community підключена до Beta-репозиторію та використовує пакети `trunk`.

Щоб не порушити роботу перевіреної апаратної конфігурації, я вирішив тимчасово виключити оновлення ядра, DTB, BSP та мікропрограм.

Перевірка доступних оновлень:

```bash
apt update
apt list --upgradable
```

Перевірка встановлених компонентів:

```bash
dpkg -l | grep -E 'linux-image|linux-dtb|linux-u-boot|armbian|firmware'
apt-mark showhold
```

Заморожуємо пакети:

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

Оновлюємо решту пакетів:

```bash
apt upgrade
apt clean
reboot
```

Після перезавантаження:

```bash
uname -r
cat /etc/debian_version
hostname -I
ping -c 3 google.com
df -h /
apt-mark showhold
```

Версія Armbian після оновлення (підтверджується підсумковим скриншотом Fastfetch):

```text
26.11.0-trunk.167
```

Ядро залишилося незмінним:

```text
6.18.64-current-meson64
```

Заморожування пакетів є тимчасовим заходом. Нові версії ядра та мікропрограм бажано спочатку перевіряти на microSD. Для зняття обмеження використовується `apt-mark unhold`.

## 14. Резервне копіювання встановленого Armbian

Після завершення встановлення було створено другий повний резервний образ eMMC — вже з налаштованим Armbian.

Приставку знову було завантажено з microSD.

Перевірка накопичувачів:

```bash
sudo -i
findmnt -n -o SOURCE /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /root
```

Перед копіюванням необхідно переконатися, що розділи eMMC не змонтовано, а на microSD достатньо вільного місця для другого образу.

Створюємо каталог:

```bash
mkdir -p /root/armbian-backup
```

Копіюємо eMMC:

```bash
dd if=/dev/mmcblk1 \
  of=/root/armbian-backup/emmc-full.img \
  bs=4M status=progress conv=fsync
```

Копіюємо апаратні завантажувальні розділи:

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

Перевіряємо:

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

Обидва резервні образи — Android та Armbian — збережено окремо від внутрішньої пам’яті приставки.

Завантажувальну microSD залишено для діагностики та відновлення. Процедуру зворотного запису повних образів поки не перевірено.

## 15. Результат

![Fastfetch and eMMC partitions](images/fastfetch-emmc.png)

Приставка працює без зовнішніх накопичувачів. Заводський U-Boot збережено, Wi-Fi та SSH працюють.

Bluetooth та апаратне декодування відео окремо не тестувалися.

## Примітка щодо відтворюваності

Наведені фрагменти заводського журналу UART, таблицю розділів, результати перевірок MBR та розташування кореневої файлової системи взято з фактичних виводів. Повні журнали та резервні образи не публікуються. Деякі проміжні команди (розпакування DEB-пакета, перенесення файлів і налаштування мережі) наведено у відтворюваному вигляді за збереженими результатами, а не як дослівний запис усієї термінальної сесії.

## Корисні посилання

- [Armbian — aml-s9xx-box](https://www.armbian.com/boards/aml-s9xx-box/)
- [Armbian Forum — Amlogic CPU Boxes](https://forum.armbian.com/forum/192-amlogic-cpu-boxes/)
- [Armbian Build Framework](https://github.com/armbian/build)
- [Документація U-Boot](https://docs.u-boot.org/en/v2024.01/usage/environment.html)
- [Debian — firmware-brcm80211](https://packages.debian.org/trixie/firmware-brcm80211)
- [Вміст пакета firmware-brcm80211](https://packages.debian.org/trixie/all/firmware-brcm80211/filelist)
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)
- [DiskInternals Linux Reader](https://www.diskinternals.com/linux-reader/)

## Ліцензія

Авторські матеріали статті та фотографії поширюються за ліцензією [CC BY 4.0](LICENSE). Сторонні матеріали зберігають свої ліцензії.
