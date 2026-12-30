# TECNO Spark 30 4G (KL6): TWRP, Magisk root и GSI (LineageOS 21 / PixelOS)

Практический гайд: как получить **TWRP 3.7.1**, **root (Magisk 31.1)**, попробовать GSI через **DSU** (без стирания данных) и поставить **LineageOS 21 (Android 14) как основную систему** на TECNO Spark 30 4G (KL6).

Проверено на устройстве:

| | |
|---|---|
| Модель | TECNO Spark 30 4G, **KL6** (product `kl6_h6935`, device `TECNO-KL6`) |
| SoC | MediaTek Helio G91 (MT6768), arm64-v8a |
| Сток | Android 14, HiOS 14.5, сборка `KL6-H6935AB-U-RU-260709V1745` |
| Ядро | `5.10.237-android12-9-00014-gf82f7360927e-ab14119954` |
| Разметка | A/B, dynamic partitions, `virtual_ab_device`; `super` = 10 569 646 080 байт (0x276000000) |
| Итог | **LineageOS 21 (Android 14) в `system_a`**, TWRP в `vendor_boot_a`, Magisk в `boot_a` |

<p>
<img src="images/lineage_home.png" width="260" alt="LineageOS 21 — рабочий стол">
<img src="images/lineage_version.png" width="260" alt="Версия LineageOS 21">
<img src="images/magisk_superuser.png" width="260" alt="Magisk Superuser: root для Оболочки">
</p>

> Скриншоты сняты с этого же телефона уже после установки LineageOS 21 (ADB `screencap`).

## Скачать одним архивом

- **[TECNO-Spark-30-KL6-guide.zip — Google Диск](https://drive.google.com/file/d/1ehc__pfKzJeua-3ksbDREN278HPF7OBA/view?usp=sharing)** — 40.86 МиБ: этот README, `LICENSE`, 8 скриншотов, `boot\boot-stock-hios.img` и `boot\boot-magisk-hios.img`.
  SHA-256 архива: `3dab1de41a252e1e7a83a6c7fa70fbe3bd544661f8ad3abc7aa6c58cb0cbfcb2`
- Полный архив с разделами (`super.img` 10.57 ГБ + `boot`/`vendor_boot`/`vbmeta`/`dtbo` и т.д., 8.06 ГиБ) — собирается по инструкции из раздела «Бэкапы».

---

## ⚠️ Сначала прочти

- **Всё, что ты делаешь — на свой риск.** Разблокировка загрузчика и Format Data **стирают данные**. Перед любыми изменениями сделай бэкап (раздел «Бэкапы»).
- **Только для KL6 с проверенной сборкой** `KL6-H6935AB-U-RU-260709V1745` (Android 14). Образы от других моделей/сборок не прошивай.
- **Заряд телефона > 50%** (лучше 60%+) и исправный USB-кабель. В fastbootd телефон быстро разряжается.
- **Не блокируй загрузчик** (`fastboot flashing lock` — запрещено), иначе получишь кирпич с кастомным boot/TWRP.
- **Не используй** `fastboot erase`, `fastboot format`, `mtk w`, Format All + Download — для KL6 это лишний риск.
- Автор TWRP (ddurov) **не проверял** установку кастомных ROM/LineageOS как основной системы. У нас всё получилось, но путь не гарантирован: **обязательно сохрани `super.img`** — это твой билет назад на HiOS.

---

## Что понадобится

1. **Windows 10/11 x64**, USB-кабель, platform-tools (`adb.exe`, `fastboot.exe`).
2. **TWRP 3.7.1 для KL6** из поста **ddurov** на 4PDA (тема «Tecno Spark 30 4G — обсуждение», `showtopic=1100115`, страница/пост с вложением `TWRP-KL6-3.7.1-ddurov-Windows.zip`):
   <https://4pda.to/forum/index.php?showtopic=1100115&st=1340#entry145813655>
   - `vendor_boot.img` (TWRP), 64 МиБ, SHA-256:
     `48e1898ab02cee2a4b1d35f3bee7ee4b07c35d8d2d00287d0e989eea758b0f3b`
   - В комплекте лежат драйверы MediaTek ADB и LeMobile ADB/Fastboot, `Install-Drivers.cmd`.
3. **Magisk v31.1** (официальный APK): <https://github.com/topjohnwu/Magisk/releases>
4. **GSI-образы** (Android 14, `arm64` + A/B):
   - LineageOS 21.0 (Andy Yan, `lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img`):
     <https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/>
   - PixelOS 14 (MisterZtr, `PixelOS_treble_arm64_bN-14.0-20240824.img`):
     <https://sourceforge.net/projects/misterztr-gsi/files/PixelOS/Android%2014/>

---

## Скриншоты

| | |
|---|---|
| ![](images/lineage_home.png) | ![](images/settings.png) |
| LineageOS 21 — рабочий стол (Android 14) | Настройки LineageOS |
| ![](images/lineage_version.png) | ![](images/build_number.png) |
| «Об устройстве» → Версия LineageOS `21-20261220-UNOFFICIAL-arm64_bgN` | Номер сборки `lineage_arm64_bgN-userdebug 14 UQ1A.240205.004` |
| ![](images/about_device.png) | ![](images/magisk_grant_shell.png) |
| «Об устройстве» (имя устройства в GSI — TrebleDroid with GApps) | Magisk: выдача root для «Оболочки» (`com.android.shell`) |
| ![](images/magisk_superuser.png) | ![](images/hios_dsu_notification.png) |
| Magisk Superuser: доступ для «Оболочки» включён | HiOS: уведомление DSU «Динамическое обновление системы готово» |

---

## 1. Разблокировка загрузчика (если ещё не разблокирован)

У нас телефон уже был разблокирован. Официальный путь (подробно — в `GUIDE-RU.txt` из комплекта ddurov):

1. В HiOS: «Для разработчиков» → включить **Отладка по USB** и **OEM unlocking** (нужен аккаунт TECNO и интернет; иногда ждать ~14 дней).
2. `adb reboot bootloader` → `fastboot devices` → `fastboot flashing unlock`.
3. На телефоне подтвердить **Volume Up**. Данные будут стёрты.

Проверка: `fastboot getvar unlocked` → `unlocked: yes`, `fastboot getvar product` → `kl6_h6935`.

---

## 2. Бэкапы (делать до всего!)

Лучше всего — с root в HiOS (`su` через ADB после установки Magisk, см. шаг 4) или из TWRP.

### 2.1. Разделы

```bash
adb shell "su -c 'mkdir -p /data/local/tmp/kl6bk'"
# мелкие разделы
adb shell "su -c 'dd if=/dev/block/by-name/boot_a of=/data/local/tmp/kl6bk/boot_a.img bs=1M'"
adb pull /data/local/tmp/kl6bk/boot_a.img
# ... так же остальные из списка
# super (10.57 ГБ)
adb shell "su -c 'dd if=/dev/block/by-name/super of=/data/local/tmp/kl6bk/super.img bs=4M'"
adb pull /data/local/tmp/kl6bk/super.img super.img
```

Что сохранить:

| Раздел | Размер | Зачем |
|---|---|---|
| `super` | 10 569 646 080 Б | вся система HiOS (system, product, system_ext, vendor, tr_*, cow) — **главный бэкап для отката** |
| `boot_a`, `boot_b` | 32 МиБ | ядро+ramdisk (стоковый boot до Magisk — обязательно!) |
| `vendor_boot_a`, `vendor_boot_b` | 64 МиБ | recovery/vendor ramdisk; стоковый `vendor_boot_a` перезапишет TWRP, поэтому храни стоковый `vendor_boot_b` и/или заводской пакет |
| `init_boot_a/b` | 8 МиБ | в этой разметке пустые (нули) |
| `vbmeta_a/b`, `vbmeta_system_a/b`, `vbmeta_vendor_a/b` | по 8 МиБ | проверка загрузки/откат |
| `dtbo_a/b` | по 8 МиБ | — |

Проверь хэши: `Get-FileHash <файл> -Algorithm SHA256`.

### 2.2. Внутренняя память (`/sdcard`)

Быстро и надёжно — одним tar-архивом:

```bash
adb shell "su -c 'tar -cf /data/local/tmp/kl6bk/sdcard.tar -C /data/media/0 .'"
adb pull /data/local/tmp/kl6bk/sdcard.tar
```

---

## 3. Установка TWRP 3.7.1 в `vendor_boot_a`

```bash
adb reboot bootloader
fastboot devices
fastboot getvar product          # kl6_h6935
fastboot getvar unlocked         # yes
fastboot getvar is-userspace     # no (это загрузчик, не fastbootd)
fastboot flash vendor_boot_a <путь>\vendor_boot.img
fastboot reboot recovery
```

Проверка: `adb devices` → `… recovery product:twrp_KL6 model:TECNO_KL6 device:KL6`.
TWRP устанавливается **только в `vendor_boot` активного слота (a)**. `boot` и `vbmeta` не трогаем.

Если fastboot не видит телефон — установи драйверы из комплекта ddurov (ПКМ по `Install-Drivers.cmd` → «Запуск от имени администратора»).

---

## 4. Root: Magisk 31.1

В этой прошивке **ramdisk лежит в `boot`** (`init_boot` пустой), поэтому патчится `boot_a`.

### Вариант A (использован у нас): установка через TWRP

1. Скачай официальный `Magisk-v31.1.apk` и переименуй/скопируй его в `Magisk-v31.1.zip`.
2. `adb push Magisk-v31.1.zip /sdcard/`
3. TWRP → **Install** → выбрать `Magisk-v31.1.zip` → свайп. В логе должно быть:
   `Stock boot image detected` → `Patching ramdisk` → `Repacking boot image` → `Flashing new boot image` → `Done`, `RC=0`.
4. Reboot → System.

### Вариант B (официальный): патч boot в приложении Magisk

1. Установи Magisk APK, в карточке Magisk → «Установить» → «Выбрать и пропатчить файл» → выбери `boot.img`, снятый со своего телефона (не из интернета!).
2. Забери `magisk_patched-*.img` на ПК.
3. `adb reboot bootloader` → `fastboot flash boot_a magisk_patched.img` → `fastboot reboot`.

### Выдача root для ADB-оболочки

Magisk 31.1 **не показывает всплывающих запросов** — root нужно выдать заранее:

**Magisk → вкладка Superuser → «+» (справа внизу) → выбрать «Оболочка / SharedUID / com.android.shell»**.

Проверка:

```bash
adb shell su -v          # 31.1:MAGISKSU
adb shell su -c id       # uid=0(root) gid=0(root) ... context=u:r:magisk:s0
```

---

## 5. Временная GSI через DSU (без стирания HiOS)

DSU (Dynamic System Updates) — «гостевая» система в `/data/gsi/dsu`: HiOS и данные не трогаются, перезагрузка возвращает в HiOS. **Идеально, чтобы пощупать GSI перед основной установкой.**

### Что важно знать (проверено на KL6)

- Нужен образ **GSI (только `system.img`)** под **arm64 + A/B (arm64_ab / arm64_bN)** и Android 14 (вендор Android 14).
- **DSU запускает только образы с AVB-подписью!** В `gsi_tool status` у `system_gsi` должен появиться `AVB public key (sha1): cdbb77…` — это AOSP testkey (`testkey_rsa2048`). Образы без AVB-футера (`[NONE]`) не стартуют: `fastbootd` показывает предупреждение «Your device has been unlocked… boot in 5 seconds» и телефон возвращается в HiOS.
- У `gsi_tool` один слот DSU: новая GSI заменяет предыдущую (`gsi_tool wipe`).
- Файл образа кладём **не в `/data/local/tmp`**, а в `/data/gsi/` и ставим SELinux-метку `gsi_data_file`, иначе `gsid` не прочитает (`avc: denied … shell_data_file`).

### Команды (из HiOS, с root)

```bash
# 1. образ на телефон
adb push lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img /data/gsi/lineage.img
# 2. метка SELinux (иначе gsid не прочитает файл)
adb shell "su -c 'chcon u:object_r:gsi_data_file:s0 /data/gsi/lineage.img'"
# 3. установка (размер = точный размер .img в байтах; userdata 8 ГиБ)
adb shell "su -c 'gsi_tool install --gsi-size 3205677056 --userdata-size 8589934592 --no-reboot < /data/gsi/lineage.img'"
adb shell "su -c 'gsi_tool status'"
# 4. перезагрузка в гостевую (режим одного запуска)
adb reboot
```

После установки включается запуск **на один раз**: следующая перезагрузка вернёт в HiOS. Если хочешь остаться в GSI после перезагрузок — включи «липкий» режим (`su -c 'gsi_tool enable'`), а чтобы выйти — уведомление «Динамическое обновление системы» → «Перезагрузка системы» (или `su -c 'gsi_tool disable'` + перезагрузка). Удалить гостевую: `su -c 'gsi_tool wipe'`.

В HiOS будет висеть уведомление **«Динамическое обновление системы готово. Чтобы начать его использовать, перезагрузите устройство»** с кнопками **«Не сохранять»** (удалить DSU) и **«Перезапуск»** (загрузить гостевую). Смахнуть можно, но после перезагрузки оно вернётся, пока DSU установлена.

### Результаты тестов (на KL6)

| GSI | Android | Итог |
|---|---|---|
| **PixelOS** (MisterZtr, `arm64_bN`) | 14 | ✅ загрузилась, плавно; без Google-кошелька не проверяли |
| **LineageOS 21.0** (Andy Yan, `arm64_bgN-signed`) | 14 | ✅ загрузилась, с GApps |
| **VoltageOS 3.2** (`arm64-ab`) | 14 | ✅ загрузилась (первый запуск долгий, >4 мин), **без GApps** — очень плавно |
| **DerpFest 14** `arm64_bgN-mini` | 14 | ✅ загрузилась (со слов владельца — «не понравилась») |
| crDroid 10.13 (`arm64_bgN`) | 14 | ❌ нет AVB-футера (`[NONE]`), вернулась в HiOS |
| HyperOS 14 (Mystic GSI, `system.img` из zip) | 14 | ❌ не стартует (и без AVB, и после подписи AOSP-ключом) |
| OneUI 7 (AxisGSI) | 15 | ❌ не стартует (даже с AVB-ключом `cdbb77…`, база Android 15) |
| crDroid/DerpFest и др. | | crDroid можно попробовать подписать `testkey_rsa2048` — не проверяли |

**Вывод:** для DSU на KL6 бери **signed**-образы (AVB-футер с AOSP testkey `cdbb77…`): LineageOS 21, PixelOS, VoltageOS, DerpFest. На Android 14 вендоре GSI на Android 15/16 и OEM-порты (HyperOS/OneUI/Flyme) лучше не мучить.

---

## 6. LineageOS 21 как основная система (вместо HiOS)

Это то, что в итоге сделано у нас. **HiOS стирается** (раздел `system_a`), данные телефона — тоже (Format Data). Бэкапы `super.img` и `/sdcard` обязательны.

### 6.1. Подготовка

- Батарея > 50–60%.
- Бэкап `super.img` + `/sdcard` (см. шаг 2).
- `adb` работает (в HiOS или TWRP).
- Образ LineageOS 21 (`lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img`, 3 205 677 056 байт) на ПК.

### 6.2. В fastbootd

```bash
adb reboot bootloader
fastboot devices
fastboot reboot fastboot          # вход в fastbootd (is-userspace: yes)
fastboot getvar is-userspace      # yes
fastboot getvar is-logical:system_a    # yes
fastboot getvar partition-size:system_a # у нас было 0x36CC9000 (919 МБ)
```

> **Драйвер для fastbootd.** В fastbootd телефон определяется как `USB\VID_18D1&PID_4EE0` («Android Bootloader Interface»). Если Windows пишет ошибку 28 (нет драйвера) — установи драйверы из комплекта ddurov: ПКМ по `Install-Drivers.cmd` → «Запуск от имени администратора».

В `super` (10.57 ГБ) **не было свободного места** — его занимали разделы HiOS + `*-cow` снимки virtual A/B. Поэтому освобождаем место под system:

```bash
fastboot delete-logical-partition product_a     # ~1.78 ГБ
fastboot delete-logical-partition system_ext_a  # ~2.60 ГБ
fastboot reboot fastboot                        # перезапуск fastbootd (сброс очереди ответов)
```

Прошиваем LineageOS в `system_a` (fastbootd сам переразмерит раздел; заняло ~128 с):

```bash
fastboot flash system lineage-21.0-20261220-UNOFFICIAL-arm64_bgN-signed.img
fastboot getvar partition-size:system_a   # 0xBF12C000 = 3 205 677 056
```

`vendor_a`, `tr_*`, `*-cow` не трогали (LineageOS использует вендор HiOS).

### 6.3. Format Data (обязательно!)

Без Format Data LineageOS стартует на старых зашифрованных данных HiOS: мастер настройки показывает «Проверка аккаунта»/запрос **старого графического ключа** (`CheckUserUnlock`), а CE-хранилище не расшифровывается (FallbackHome «Device is starting…»). Обычный **Wipe** и «Выборочная очистка» (Data/Internal Storage) **не сбрасывают FBE-ключи** — нужен именно **Format Data**.

1. Из fastbootd: `fastboot reboot recovery` → TWRP.
2. TWRP → **Очистка (Wipe)** → **Форматировать Data (Format Data)** → на клавиатуре ввести `yes` → **Enter** (правый нижний угол клавиатуры) → дождаться **Data Format Complete**.
   - Важно: именно кнопка **«Форматировать Data»**, а не «Swipe to Factory Reset» и не «Выборочная очистка».
3. Если GUI/CLI TWRP с форматированием капризничает, рабочий способ из TWRP-шелла (root):

```bash
adb shell
# в TWRP-шелле можно так (проверено у нас):
umount /data/user/0; umount /data
lptools unmap userdata              # снять dm-устройство userdata
make_f2fs -f -g android -O project_quota,extra_attr /dev/block/by-name/userdata
# проверка: magic f2fs по смещению 1024 = 10 20 f5 f2
```

4. `adb reboot` → **LineageOS 21** (первая загрузка 2–3 мин: TECNO → GApps Setup Wizard).

### 6.4. Root после установки LineageOS

`su` уже в `boot_a` (Magisk пропатчил его ещё в HiOS), но в новом `/data` нет приложения Magisk. Установи `Magisk-v31.1.apk`, открой → **Superuser → «+» → «Оболочка» (`com.android.shell`)** → проверь: `adb shell su -c id` → `uid=0(root)`.

### Что не сработало (честно)

- **PixelOS как основная** — не загрузился (хотя в DSU работал и образ с AVB). После `fastboot flash system` и Format Data телефон вернулся в TWRP. Возможно, особенность GSI; не выясняли.
- GSI на Android 15/16 (OneUI 7, HyperOS) и OEM-порты не стартуют.
- Автор TWRP не гарантирует работу LineageOS как основной системы — у нас зашло.

---

## 7. Откат на стоковую HiOS

Если LineageOS не нужна — возвращаемся на HiOS из бэкапа `super.img` (TWRP уже в `vendor_boot_a`, `boot_a` — тот, что был).

```bash
adb reboot bootloader
fastboot devices
fastboot getvar is-userspace     # no
fastboot flash super super.img   # 10 569 646 080 Б, ~79 sparse-чанков, ~8 минут
fastboot reboot recovery         # TWRP
```

Затем в TWRP сделать **Format Data** (тем же способом, что в 6.3), и `Reboot → System`. Получишь чистую HiOS (как после сброса) с Magisk и TWRP. Данные `/sdcard` верни из `sdcard.tar`. Если хочешь полностью сток без root — дополнительно `fastboot flash boot_a boot_stock.img` (снятый до Magisk).

> `vendor_boot_a` (TWRP) останется, пока не перезапишешь его стоковым образом от своей сборки.

---

## 8. Полезные команды и диагностика

```bash
adb devices -l
adb shell getprop ro.build.display.id
adb shell getprop ro.build.version.release
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.boot.flash.locked          # 0 — загрузчик разблокирован
adb shell getprop ro.boot.verifiedbootstate     # orange
adb shell getprop ro.crypto.state               # encrypted
adb shell dumpsys battery | grep -E 'level|status|temperature'

fastboot getvar product          # kl6_h6935
fastboot getvar current-slot     # a
fastboot getvar is-userspace     # no — загрузчик; yes — fastbootd
fastboot getvar is-logical:system_a
fastboot getvar partition-size:system_a
```

- ADB может «моргнуть» (`device not found`) — просто повтори команду через 2–3 секунды.
- `fastboot getvar all` в этом fastbootd падает с `Unable to query battery data` — запрашивай переменные по одной.
- В DSU-режиме в LineageOS `/sdcard/Download` может не быть — это нормально для гостевой системы.

---

## 9. Контрольные суммы (SHA-256)

| Файл | SHA-256 |
|---|---|
| `vendor_boot.img` (TWRP 3.7.1 ddurov) | `48e1898ab02cee2a4b1d35f3bee7ee4b07c35d8d2d00287d0e989eea758b0f3b` |
| `vendor_boot_b.img` (сток, слот b) | `72069f1fe5cbfa3f796aa00b982d37cdf75a7f5cd46c112be9e15497e8ee4c96` |
| `boot_a.img` (сток HiOS до Magisk) | `010971ad7b0351c7244a1316acb603e2140fcfe04691a77deab9a72c0c054282` |
| `boot_a.img` (HiOS + Magisk) | `41f3c2bd404ae3433c3033cb522bf9acf654de22655fd3ceea26fa349fad2391` |
| `LineageOS 21 img` (`arm64_bgN-signed`) | `747a2a186bd8fef3c208ca6860a3176a10e6d513779c86c017e09c71bc7c2951` |
| `PixelOS 14 img` (`arm64_bN`) | `e1b3ef88617594e390a2b8783656fa12413f6e69b094413eeee165a5e43b748a` |
| `super.img` (наш HiOS-бэкап) | `0c24b165c42a12a735ef6b46513c8627d4e5011788b06b5edc9d12c048d53cbf` |

Хэши твоих разделов/образов могут отличаться (другая сборка/дамп) — сверяй перед прошивкой.

---

## 10. Ссылки и благодарности

- **ddurov** — TWRP 3.7.1 для KL6, инструкция `GUIDE-RU.txt` и комплект для Windows (4PDA, тема `showtopic=1100115`).
- **mehanik6** — база сборки TWRP.
- **topjohnwu** — Magisk.
- **Andy Yan** — LineageOS GSI (`andyyan-gsi` на SourceForge).
- **MisterZtr** — PixelOS 14 GSI (`misterztr-gsi`).
- **phhusson / TrebleDroid** — патчи для GSI.
- 4PDA — тема «GSI-прошивки» (`showtopic=892755`) и «Tecno Spark 30 4G» (`showtopic=1100115`).

---

## Дисклеймер

Материал предоставлен «как есть», без гарантий. Автор гайда не несёт ответственности за bricks, потерю данных и банковских приложений. Перед прошивкой убедись, что у тебя есть рабочий бэкап (`super.img`, `boot`, `/sdcard`) и ты готов восстанавливать телефон через fastboot/TWRP.
