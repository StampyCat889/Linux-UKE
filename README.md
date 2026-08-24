# Xiaomi Pad 7 Linux snapshot

This is an experimental Debian/GNOME Linux build for the Xiaomi Pad 7
(`uke`). It packages the working custom boot chain, internal Linux filesystem,
device drivers, desktop configuration, and required stock firmware components.
It is intended for informed testing and development, not as a stable daily-use
release.

## Important warnings for testers

- Use this package only on the Xiaomi Pad 7 with product name `uke`. Do not
  flash it to the Pad 7 Pro or another Xiaomi/Qualcomm device.
- Flashing `userdata.img` erases the existing Android/Linux userdata
  partition. Back up everything important before proceeding.
- An unlocked bootloader is required. Unlocking and flashing reduce device
  security and may affect warranty, DRM, banking apps, and future stock OTAs.
- Charge the tablet, use a reliable direct USB data cable, and do not
  disconnect it while an image is being written.
- The working Linux boot path is slot A. If Fastboot reports slot A as
  unbootable, run `fastboot set_active a` and reboot. Slot B is not the working
  Linux slot.
- Do not manually flash the included GPT, `persist`, modemst, fsg, keystore,
  or FRP artifacts. They may contain device-unique calibration or security data
  and are intentionally excluded by `flash-linux.sh`.
- Hardware support remains experimental. Keep official stock firmware and a
  tested recovery method available before flashing.
- The current `userdata.img` is the proven installation with only saved Wi-Fi
  profiles, credentials, and leases cleared. It retains other private state,
  including Bluetooth, SSH, browser-backup, logs, caches, and machine identity.
  Treat it as a private test build; do not publish it as a sanitized image.

This package reproduces the customized Xiaomi Pad 7 Linux installation as of
2026-08-24. `images/boot.img`, `images/init_boot.img`, and
`images/userdata.img` are the current Linux images. The other files in
`images/` come from official OS3.0.302.0.WOZCNXM firmware.

The userdata image retains installed applications, GNOME themes, icons,
wallpaper, extensions and settings, drivers, GPU/audio/touch/power/charging
services, system optimizations, and the rest of the proven installation. Only
saved Wi-Fi profiles, WPA credentials, and DHCP lease state were removed.

## Flashing

Requirements: Xiaomi Pad 7 (`uke`), unlocked bootloader, charged battery,
working `fastboot`, and a direct reliable USB data cable.

On Linux, run `./flash-linux.sh` from this directory.

On Windows, install the official Google Android Platform Tools so
`fastboot.exe` is available, then double-click `flash-linux-windows.bat` or run
it from Command Prompt. Windows PowerShell is used for SHA-256 verification.

Both scripts verify every image, check the product and unlock state, require an
explicit confirmation phrase, use slot A, and then reboot.

The script does not flash device-unique `persist`, modemst, fsg, keystore, FRP,
or GPT data even though some stock support files are included for archival
completeness.

Wi-Fi begins without a saved network. Log in locally as `kitkat` with password
`129129`, open Wi-Fi settings, and save the network password manually.
