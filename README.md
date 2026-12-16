# Curtain OS for Samsung Galaxy Tab A 10.1 (SM-T510 / gta3xlwifi)

Custom Android build featuring **Google Apps (GApps)**, **TWRP Recovery**, and a custom gold-and-yellow falling-curtain boot animation.

---

## Required Windows Flashing Tools
Download these tools on your Windows PC before flashing:

* **Samsung Android USB Drivers:** https://samsung.com
* **Odin3 Flashing Tool (v3.14.4):** https://xdaforums.com
* **7-Zip (to pack `recovery.img` into `recovery.tar`):** https://7-zip.org

---

## Installation Guide & Compatibility (SM-T510)

> **Warning:** Unlocking the bootloader and flashing a custom ROM will **wipe all data** on your tablet. Back up your files first and charge to at least **60%**.

### What Works & What Doesn't After Installing

**✅ What Works:**
* **Display & Touch:** Full 1200×1920 screen resolution, multi-touch, and brightness control.
* **Wi-Fi & Bluetooth:** 2.4 GHz & 5 GHz Wi-Fi and Bluetooth audio/accessories (requires latest Samsung Android 11 stock firmware underneath).
* **Audio & Speakers:** Stereo speakers, 3.5mm headphone jack, and microphone.
* **Cameras & Sensors:** Front/rear cameras, auto-rotate, and ambient light sensor.
* **Google Apps & Setup Wizard:** Full Google Setup Wizard on first boot, Google Account sign-in, Play Store, YouTube, Gmail, and Chrome.
* **Battery & Charging:** USB-C charging and battery percentage tracking.
* **Curtain OS Customizations:** Custom gold-and-yellow falling-curtain boot animation, Curtain OS branding in *About tablet*, and TWRP recovery.

**❌ What Doesn't Work (Limitations):**
* **Google Wallet & Strict Banking/Anti-Cheat Apps:** Fails Google Play Integrity by default due to the unlocked bootloader and test-key signing.
* **Widevine L1 (HD Streaming):** Unlocking the bootloader permanently downgrades Widevine DRM to L3 (Netflix, Disney+, and Prime Video stream in SD 480p instead of 1080p).
* **Samsung Proprietary Features:** Samsung Knox, Secure Folder, Samsung DeX, and Samsung Cloud do not exist in AOSP-based ROMs.
* **Miracast / Wi-Fi Direct Casting:** Standard Chromecast works, but Miracast wireless display casting is unsupported.

---

### Step 1: Prepare Files on Windows
1. Download **`Curtain-OS-TWRP-SM-T510`** and **`Curtain-OS-ROM-SM-T510`** from the **Actions** tab (under **Artifacts** of a completed green workflow run).
2. Extract `recovery.img` from the TWRP zip.
3. Right-click `recovery.img` → **7-Zip** → **Add to archive...** → set **Archive format** to `tar` → click **OK** to create `recovery.tar`.

### Step 2: Unlock the Bootloader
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

### Step 4: Install Curtain OS in TWRP
1. In TWRP, tap **Wipe → Format Data**, type `yes`, and confirm.
2. Go back to TWRP's main menu and tap **Reboot → Recovery**.
3. Copy your **Curtain OS `.zip`** file from Windows onto the tablet's **Internal Storage**.
4. In TWRP, tap **Install**, select your **Curtain OS `.zip`**, and **Swipe to confirm Flash**.
5. Tap **Reboot System** to boot into **Curtain OS**.
