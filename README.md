# Curtain OS for Samsung Galaxy Tab A 10.1 (SM-T510 / gta3xlwifi)

Custom Android build featuring **Google Apps (GApps)**, **TWRP Recovery**, and a custom gold-and-yellow falling-curtain boot animation.

---

## Required Windows Flashing Tools
Download these tools on your Windows PC before flashing:

* **Samsung Android USB Drivers:** [Official Samsung Developer Download](https://developer.samsung.com/android-usb-driver)
* **Odin3 Flashing Tool (v3.14.4):** [XDA Forums Odin Thread](https://xdaforums.com/t/odin3-v3-14-4-added-support-flash-firmware-2020-phone-galaxy-s20-galaxy-z-flip.4049565/) *(Note: Odin is proprietary Samsung software; only download from reputable XDA threads)*
* **7-Zip (to pack `recovery.img` into `recovery.tar`):** [7-Zip Official Site](https://7-zip.org)

---

## Installation Guide (SM-T510)

> **Warning:** Unlocking the bootloader and flashing a custom ROM will **wipe all data** on your tablet. Back up your files first and charge to at least **60%**.

### 1. Prepare Files on Windows
1. Download **`Curtain-OS-TWRP-SM-T510`** and **`Curtain-OS-ROM-SM-T510`** from the **Actions** tab (under **Artifacts** of a completed green workflow run).
2. Extract `recovery.img` from the TWRP zip.
3. Right-click `recovery.img` → **7-Zip** → **Add to archive...** → set **Archive format** to `tar` → click **OK** to create `recovery.tar`.

### 2. Unlock the Bootloader
1. On the tablet, go to **Settings → About tablet → Software information** and tap **Build number** 7 times.
2. Open **Settings → Developer options**, connect to Wi-Fi, and turn ON **OEM unlocking**.
3. Power off the tablet completely.
4. Hold **Volume Up + Volume Down** while plugging the USB cable into your Windows PC.
5. At the warning screen, **long-press Volume Up** for a few seconds, then press **Volume Up** once to confirm unlocking (the tablet will wipe and reboot).

### 3. Flash TWRP via Odin
1. Power off the tablet, hold **Volume Up + Volume Down** while plugging in USB, and press **Volume Up** once to enter **Download Mode**.
2. Open **Odin3.exe** on Windows (confirm a blue `COM` box appears under **ID:COM**).
3. Click the **Options** tab and **uncheck `Auto Reboot`**.
4. Click **AP**, select your `recovery.tar` file, and click **Start** until it shows **PASS!**.
5. Immediately hold **Power + Volume Down** (~7 seconds) until the screen goes black, then switch to holding **Power + Volume Up** until **TWRP** loads.

### 4. Install Curtain OS in TWRP
1. In TWRP, tap **Wipe → Format Data**, type `yes`, and confirm.
2. Go back to TWRP's main menu and tap **Reboot → Recovery**.
3. Copy your **Curtain OS `.zip`** file from Windows onto the tablet's **Internal Storage**.
4. In TWRP, tap **Install**, select your **Curtain OS `.zip`**, and **Swipe to confirm Flash**.
5. Tap **Reboot System** to boot into **Curtain OS**.
