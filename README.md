# OrangeFox-Larry-VendorBoot
Unofficial OrangeFox R11.3 vendor_boot recovery port for OnePlus Nord N30 5G (Larry).
OrangeFox R11.3 — Larry Vendor Boot

Unofficial experimental OrangeFox recovery port for the OnePlus Nord N30 5G, adapted from a boot-based recovery to vendor_boot.

Device compatibility

- Device: OnePlus Nord N30 5G
- Model: CPH2513
- Codename: larry
- Hardware: OP5958L1
- Tested ROM: LineageOS 22 / Android 15
- Recovery: OrangeFox R11.3
- Vendor boot header: v4
- Image size: 160 MiB
- Build date: November 27, 2026

Features

- Vendor_boot-based recovery
- Preserves the existing boot partition
- Uses the existing Android kernel
- Retains the working TWRP platform ramdisk and DTB
- Regenerated AVB SHA256 hash footer
- Ported entirely using Termux

Installation

An unlocked bootloader is required. Back up your original vendor_boot partitions and keep a working fastboot host available.

Check your active slot:

"fastboot getvar current-slot"

For active slot A:

"fastboot flash vendor_boot_a LarryOrangeFox_vendor_boot.img"

Reboot into recovery:

"fastboot reboot recovery"

Testing status

- Image structure: Passed
- AVB integrity verification: Passed
- OrangeFox recovery boot: Confirmed
- Data decryption: Pending verification
- Normal Android boot: Pending verification
- Other device variants: Untested

SHA256

"978147dfd0ae00869ee2c06261456fb6835d2e85da40edf61633f33f3d890a72"

Credits

- OrangeFox Recovery Team
- Team Win Recovery Project
- LineageOS Team
- Jolaz — original Larry recovery builds
- Lodakus — vendor_boot adaptation and device testing

Disclaimer

This is an unofficial experimental port. Flash at your own risk. Do not flash both slots during initial testing. Do not install the original boot-based OrangeFox ZIP over this port.

This project is not officially affiliated with OrangeFox.
