# Summary

Gentoo is designed to compile native for system the compiling process is going on. Therefore the best way to compile packages for other system is to emulate the other system and then compile in emulator. Because any emulation is slow comparing to native execution, it is possible to move some compiling tasks back to the native host with cross-compiler.

# Set up qemu emulator
Kernel is required with `CONFIG_BINFMT_MISC` is set.

The qemu needs to be compiled with static-user USE-flag and the Switch-compatible target "aarch64"
```
echo 'app-emulation/qemu static-user' > /etc/portage/package.use/qemu
echo 'QEMU_USER_TARGETS="aarch64"' >> /etc/portage/make.conf
emerge app-emulation/qemu
/etc/init.d/qemu-binfmt start # Done in "./qemu-chroot.sh" script
```
The trick is to copy /usr/bin/qemu-aarch64 to an aarch64 root, then you can chroot this root like native, and work with the emulated target arch aarch64. See the "./qemu-chroot.sh" script for more details.
