# Nothing OS 5.0 Port v1.0 (Android 17) for POCO X2 / Redmi K30 4G (`phoenix` / `phoenixin`)

> **Unofficial Community Port**

**Maintainer:** TechyNoob  
**Device:** POCO X2 (`phoenixin`) / Redmi K30 4G (`phoenix`)  
**Android Version:** 17 (Nothing OS 5.0 Port)  
**SELinux:** Enforcing  
**Kernel:** `4.14.357-tnb` (ThinLTO + EROFS)  
**Build File:** `NothingOS5-Port-phoenix-Techynoob-v1.0.zip`

---

## Features & Highlights
- **Nothing OS 5.0** UI, launcher, widgets, lock screen customization, and Nothing apps (`Nothing Gallery`, `Weather`, `Sound Recorder`, etc.)
- **120Hz Display & Dynamic Refresh Rate** support with `libperfmgr` AIDL Power HAL, Double Tap to Wake (DT2W), and tuned `schedutil` & `SurfaceFlinger` responsiveness
- **Built-in Leica 5.0 Camera** (`MiuiCamera`) adapted for Android 17
- **Performance Hub** (`TnbPerformance`):
  - Live CPU, GPU & physical 6 GB RAM gauges + persistent background telemetry history (`15M` / `1H` / `ALL`)
  - **Battery Stats** (`mA`, `mV`, `W`, `°C`, `Deep Sleep %`, `Awake %`, Screen-On/Off drain rate & history graph)
  - Kernel Profiles (`Battery`, `Balanced`, `Performance`, `Gaming`), `120Hz Lock`, `Window Blur` & `Animation Scale` controls
  - **Built-in GitHub OTA Updater** (downloads, verifies SHA-256, flashes via TWRP without wiping data, and auto-deletes the OTA zip afterward)
- **SELinux Enforcing:** Clean `Enforcing` SELinux policy out of the box
- **NFC SKU Gating:** Automatically disables NFC HAL on POCO X2 (`INDIA` / `phoenixin`) while keeping NFC active on Redmi K30 4G (`phoenix`)

---

## Requirements
- Unlocked Bootloader
- **Latest Official TWRP for `phoenix`** (required for dynamic partitions & EROFS):
  - **Direct Download:** [https://dl.twrp.me/phoenix/](https://dl.twrp.me/phoenix/)

---

## How to Download & Merge the ROM Parts

Because GitHub Releases cap individual files at 2 GiB, `NothingOS5-Port-phoenix-Techynoob-v1.0.zip` is split into parts (`*.part_00`, `*.part_01`, `*.part_02`) alongside `SHA256SUMS.txt`.

Download all `NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_*` files and `SHA256SUMS.txt` into the same folder, then merge them using the command for your OS:

### Linux
```bash
sha256sum -c <(grep '\.part_' SHA256SUMS.txt)
cat NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_* > NothingOS5-Port-phoenix-Techynoob-v1.0.zip
sha256sum -c <(grep 'Techynoob-v1\.0\.zip$' SHA256SUMS.txt)
```

### macOS
```bash
shasum -a 256 -c <(grep '\.part_' SHA256SUMS.txt)
cat NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_* > NothingOS5-Port-phoenix-Techynoob-v1.0.zip
shasum -a 256 -c <(grep 'Techynoob-v1\.0\.zip$' SHA256SUMS.txt)
```

### Termux (Android)
```bash
cd /sdcard/Download
sha256sum -c <(grep '\.part_' SHA256SUMS.txt)
cat NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_* > NothingOS5-Port-phoenix-Techynoob-v1.0.zip
sha256sum -c <(grep 'Techynoob-v1\.0\.zip$' SHA256SUMS.txt)
```

### Windows (Command Prompt / CMD)
```cmd
copy /b NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_00 + NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_01 + NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_02 NothingOS5-Port-phoenix-Techynoob-v1.0.zip
certutil -hashfile NothingOS5-Port-phoenix-Techynoob-v1.0.zip SHA256
```
*(Compare the `certutil` output with the final line in `SHA256SUMS.txt`.)*

### Windows (PowerShell)
```powershell
cmd /c copy /b NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_00+NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_01+NothingOS5-Port-phoenix-Techynoob-v1.0.zip.part_02 NothingOS5-Port-phoenix-Techynoob-v1.0.zip
Get-FileHash .\NothingOS5-Port-phoenix-Techynoob-v1.0.zip -Algorithm SHA256
```

---

## Installation Guide

### Clean Flash (Recommended when coming from another ROM)
1. Install the latest official TWRP from [https://dl.twrp.me/phoenix/](https://dl.twrp.me/phoenix/).
2. Reboot into **TWRP Recovery**.
3. Go to **Wipe → Format Data**, type `yes`, and confirm *(backs up internal storage first — this erases `/data`)*.
4. Reboot back to **Recovery** (`Reboot → Recovery`).
5. Flash `NothingOS5-Port-phoenix-Techynoob-v1.0.zip`:
   - **Via ADB Sideload:** In TWRP go to **Advanced → ADB Sideload**, swipe to start, then run on your PC:
     ```bash
     adb sideload NothingOS5-Port-phoenix-Techynoob-v1.0.zip
     ```
   - **Via Internal Storage / OTG:** Tap **Install**, select `NothingOS5-Port-phoenix-Techynoob-v1.0.zip`, and swipe to flash.
6. Tap **Reboot System**. First boot takes 1–3 minutes.

### Updating (Dirty Flash / Built-in OTA)
- **Built-in System OTA:** Open **Performance Hub → System Update (ROM OTA)**, download the update, and tap **Reboot to Recovery & Install (No Wipe)**. TWRP flashes the update keeping all your data and deletes the OTA zip automatically.
- **Built-in App Update:** Open **Performance Hub → App Update (Hub APK)** to update Performance Hub directly without re-flashing the full ROM.
- **Manual Dirty Flash:** Boot to TWRP and flash/sideload the new ZIP directly without formatting `/data`, then reboot.

### Optional Root (KernelSU-Next — For Rooted Users Only)
> **Note:** The ROM ships **unrooted** by default with the stock `4.14.357-tnb` kernel. Only follow these steps if you want root access.
1. Download `tnb-kernel-sm6150-ksun-v3.4.0-phoenix-*.zip` and `KernelSU_Next_v3.4.2_33355-release.apk` from the **Releases** page.
2. Reboot to **TWRP Recovery** and flash `tnb-kernel-sm6150-ksun-v3.4.0-phoenix-*.zip` (no wipe needed).
3. Reboot to Android and install `KernelSU_Next_v3.4.2_33355-release.apk` to manage root.
