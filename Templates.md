Templates are a simple way to customize your images. Here's the list of the existing ones:

## [Default](../blob/develop/Templates/default)

This templates is used as soon as you choose to use the `--use-qemu` option. It is a kind of post installation script.

## [PiDP-11](../blob/develop/Templates/pidp11)

This template allow you to build a ready to use sdcard with the PiDP-11 device made by [Oscar Vermeulen](https://obsolescence.wixsite.com/obsolescence). 

To build this template you have to use the 32bit mode and the f2fs file system:
```bash
./GenBerry -M 32 -T pidp11 --use-qemu --enable-sshd -f f2fs
```
Options Description:
* **-m 32**: Use the 32bit mode as pidp11 is in 32bit mode.
* **-T pidp11**: Use the pidp11 template.
* **--use-qemu**: Allow the compilation on the host (quicker).
* **--enable-sshd**: Useful to communicate with your pi except if you have keyboard and a screen.
* **-f f2fs**: Use the f2fs filesystem. This is a mitigation for this [bug](https://bugs.gentoo.org/681790#c10).

To use it, you will have to set a password for the pi user via your first root connection. Then login as `pi` with the new password
and you will normally see this:

![pidp11 boot screen](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/pidp11_boot.webp) 