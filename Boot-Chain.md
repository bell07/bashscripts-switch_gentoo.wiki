# Boot Chain for Gentoo on Nintendo Switch

1. You need an exploitable Switch. See https://gbatemp.net/threads/firmware-status.495078/
2. SD-Card. The original system is not touched by gentoo, the installation runs "Live" from SD-Card
   1. The SD-Card need at least 2x partitions: 1. fvat for hombrew part, and 2. for Gentoo root
3. Hekate or similar homebrew bootloader https://gbatemp.net/threads/rcm-payload-hekate-ctcaer-mod.502604/
4. The Coreboot "BIOS" is loaded as homebrew payload ("part1:/gentoo/coreboot.rom file).
5. Inside the Coreboot the built in u-boot bootloader runs and read the "part1:/gentoo/boot.scr" for boot configuration
6. u-boot loads Linux kernel, DTB-file and (optional) initramfs as defined in boot.src from part1:/gentoo/, and boot them
7. Linux kernel mount the second partition on SD-Card as root and boots Gentoo Linux

Steps 4-7 are available as ebuilds in our overlay. The part1:/gentoo/ needs to be updated manually with files installed in /boot.