name: Build Curtain OS (SM-T510, TWRP & PC Emulator)

on:
  workflow_dispatch:
    inputs:
      build_target:
        description: 'Select what to compile'
        required: true
        default: 'sm-t510-only'
        type: choice
        options:
          - sm-t510-only
          - emulator-only
          - all

env:
  GH: "https://github.com"
  GL: "https://gitlab.com"
  GIT_TERMINAL_PROMPT: "0"

jobs:
  # JOB 1: Build Custom TWRP Recovery for SM-T510
  build-twrp:
    if: github.event.inputs.build_target == 'sm-t510-only' || github.event.inputs.build_target == 'all'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Curtain OS Custom Assets
        uses: actions/checkout@v4

      - name: Free Up Disk Space
        run: |
          sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache
          docker system prune -af || true

      - name: Install Build Dependencies
        run: |
          sudo DEBIAN_FRONTEND=noninteractive apt-get update
          sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
            git-core git-lfs gnupg flex bison build-essential zip curl zlib1g-dev \
            libc6-dev-i386 x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev \
            libxml2-utils xsltproc unzip fontconfig python3 python-is-python3 m4 cpio repo ccache
          git lfs install

      - name: Configure Git
        run: |
          git config --global user.name "CurtainOS-Builder"
          git config --global user.email "builder@curtainos.local"
          git config --global color.ui false

      - name: Sync TWRP Minimal Manifest & SM-T510 Device Tree
        run: |
          mkdir -p ~/twrp && cd ~/twrp
          repo init --depth=1 -u "${GH}/minimal-manifest-twrp/platform_manifest_twrp_aosp.git" -b twrp-11
          repo sync -c --no-clone-bundle --no-tags -j$(nproc)
          git clone --depth=1 "${GH}/gta3xlwifi-dev/android_device_samsung_gta3xlwifi_twrp.git" -b twrp-11 device/samsung/gta3xlwifi

      - name: Compile TWRP Recovery Image
        run: |
          cd ~/twrp
          export ALLOW_MISSING_DEPENDENCIES=true
          source build/envsetup.sh
          lunch twrp_gta3xlwifi-eng
          mka recoveryimage -j$(nproc)

      - name: Upload SM-T510 TWRP Recovery
        uses: actions/upload-artifact@v4
        with:
          name: Curtain-OS-TWRP-SM-T510
          path: ~/twrp/out/target/product/gta3xlwifi/recovery.img

  # JOB 2: Build Curtain OS ROM (Standalone, No Built-in GApps) for SM-T510
  build-rom:
    if: github.event.inputs.build_target == 'sm-t510-only' || github.event.inputs.build_target == 'all'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Curtain OS Custom Assets
        uses: actions/checkout@v4

      - name: Free Up Disk Space
        run: |
          sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache
          docker system prune -af || true

      - name: Install Build Dependencies
        run: |
          sudo DEBIAN_FRONTEND=noninteractive apt-get update
          sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
            git-core git-lfs gnupg flex bison build-essential zip curl zlib1g-dev \
            libc6-dev-i386 x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev \
            libxml2-utils xsltproc unzip fontconfig python3 python-is-python3 m4 cpio repo ccache
          git lfs install

      - name: Configure Git
        run: |
          git config --global user.name "CurtainOS-Builder"
          git config --global user.email "builder@curtainos.local"
          git config --global color.ui false

      - name: Sync LineageOS & SM-T510 Trees
        run: |
          mkdir -p ~/curtain_rom && cd ~/curtain_rom
          repo init --depth=1 --git-lfs -u "${GH}/LineageOS/android.git" -b lineage-19.1
          repo sync -c --no-clone-bundle --no-tags -j$(nproc)

          # Clone SM-T510 Device Tree & Kernel
          git clone --depth=1 "${GH}/gta3xlwifi-dev/device_samsung_gta3xlwifi.git" -b lineage-19.1 device/samsung/gta3xlwifi
          git clone --depth=1 "${GH}/gta3xlwifi-dev/android_kernel_gta3xlwifi.git" kernel/samsung/gta3xlwifi

          # Clone gta3xlwifi Vendor Blobs into vendor/samsung/gta3xlwifi
          git clone --depth=1 "${GH}/exynos5420/proprietary_vendor_samsung.git" /tmp/vendor_samsung
          mkdir -p vendor/samsung
          cp -r /tmp/vendor_samsung/gta3xlwifi vendor/samsung/gta3xlwifi
          rm -rf /tmp/vendor_samsung

          # Remove existing system/bpf and system/netd so vendorsetup.sh can clone the Exynos eBPF-patched versions
          rm -rf system/bpf system/netd
          bash device/samsung/gta3xlwifi/vendorsetup.sh

          # Fix missing AndroidProducts.mk so lunch finds lineage_gta3xlwifi
          cat << 'EOF' > device/samsung/gta3xlwifi/AndroidProducts.mk
          PRODUCT_MAKEFILES := \
              $(LOCAL_DIR)/lineage_gta3xlwifi.mk
          COMMON_LUNCH_CHOICES := \
              lineage_gta3xlwifi-userdebug \
              lineage_gta3xlwifi-eng
          EOF

      - name: Apply Curtain OS Branding & Falling-Curtain Boot Animation
        run: |
          cd ~/curtain_rom
          sed -i 's/LineageOS/Curtain OS/g' vendor/lineage/config/version.mk || true
          mkdir -p vendor/lineage/bootanimation
          if [ -f "$GITHUB_WORKSPACE/custom/bootanimation.zip" ]; then
            cp "$GITHUB_WORKSPACE/custom/bootanimation.zip" vendor/lineage/bootanimation/bootanimation.zip
          elif [ -f "$GITHUB_WORKSPACE/.github/workflows/custom/bootanimation.zip" ]; then
            cp "$GITHUB_WORKSPACE/.github/workflows/custom/bootanimation.zip" vendor/lineage/bootanimation/bootanimation.zip
          fi

      - name: Compile Curtain OS ROM ZIP
        run: |
          cd ~/curtain_rom
          source build/envsetup.sh
          lunch lineage_gta3xlwifi-userdebug
          mka bacon -j$(nproc)

      - name: Upload Curtain OS ROM ZIP
        uses: actions/upload-artifact@v4
        with:
          name: Curtain-OS-ROM-SM-T510
          path: ~/curtain_rom/out/target/product/gta3xlwifi/lineage-*.zip

  # JOB 3: Build x86_64 PC Emulator Images
  build-emulator:
    if: github.event.inputs.build_target == 'emulator-only' || github.event.inputs.build_target == 'all'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Curtain OS Custom Assets
        uses: actions/checkout@v4

      - name: Free Up Disk Space
        run: |
          sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache
          docker system prune -af || true

      - name: Install Build Dependencies
        run: |
          sudo DEBIAN_FRONTEND=noninteractive apt-get update
          sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
            git-core git-lfs gnupg flex bison build-essential zip curl zlib1g-dev \
            libc6-dev-i386 x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev \
            libxml2-utils xsltproc unzip fontconfig python3 python-is-python3 m4 cpio repo ccache
          git lfs install

      - name: Configure Git
        run: |
          git config --global user.name "CurtainOS-Builder"
          git config --global user.email "builder@curtainos.local"
          git config --global color.ui false

      - name: Sync LineageOS Source for Emulator
        run: |
          mkdir -p ~/curtain_emu && cd ~/curtain_emu
          repo init --depth=1 --git-lfs -u "${GH}/LineageOS/android.git" -b lineage-19.1
          repo sync -c --no-clone-bundle --no-tags -j$(nproc)

      - name: Apply Curtain OS Branding & Falling-Curtain Boot Animation
        run: |
          cd ~/curtain_emu
          sed -i 's/LineageOS/Curtain OS/g' vendor/lineage/config/version.mk || true
          mkdir -p vendor/lineage/bootanimation
          if [ -f "$GITHUB_WORKSPACE/custom/bootanimation.zip" ]; then
            cp "$GITHUB_WORKSPACE/custom/bootanimation.zip" vendor/lineage/bootanimation/bootanimation.zip
          elif [ -f "$GITHUB_WORKSPACE/.github/workflows/custom/bootanimation.zip" ]; then
            cp "$GITHUB_WORKSPACE/.github/workflows/custom/bootanimation.zip" vendor/lineage/bootanimation/bootanimation.zip
          fi

      - name: Compile x86_64 Emulator Images
        run: |
          cd ~/curtain_emu
          source build/envsetup.sh
          lunch lineage_x86_64-userdebug
          mka systemimage vendorimage ramdisk -j$(nproc)

      - name: Upload Windows Emulator Images
        uses: actions/upload-artifact@v4
        with:
          name: Curtain-OS-Windows-Emulator-x86_64
          path: |
            ~/curtain_emu/out/target/product/generic_x86_64/system.img
            ~/curtain_emu/out/target/product/generic_x86_64/vendor.img
            ~/curtain_emu/out/target/product/generic_x86_64/ramdisk.img
          if-no-files-found: warn
