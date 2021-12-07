# QEMU

**Actually, this apply only for gentoo hosts, because you need to create de gentoo package for static qemu.**

If you use a raspberry pi version prior to 4, you may want to make your own tuning and compilations on your host instead of on your board. The `--use-qemu` option will allow that. In order to use this option, you will need the package `app-emulation/qemu`.

## Setup your host

You have to install qemu compiled statically and built as a package. As root do the following:
```bash
echo app-emulation/qemu static-user qemu_user_targets_aarch64 qemu_user_targets_arm >> /etc/portage/package.use/qemu
emerge qemu
quickpkg qemu
```
Then make sure your kernel have the binfmt options activated (built into or as modules)
```bash
CONFIG_BINFMT_ELF=y # or =m
CONFIG_COMPAT_BINFMT_ELF=y # or =m
CONFIG_BINFMT_SCRIPT=y # or =m
CONFIG_BINFMT_MISC=y # or =m
```
and that's all.

## Make it do what you want

GenBerry will use this [template file](../blob/develop/Templates/default) to perform some compilation tasks on the host after the first boot. You can modify it and add some other operations to it. Or if you want a cleaner solution, write a [template](Templates) and use it.
If you want to add some operations, just add one action by line.

## Caveats

In order to circumvent this [bug](https://gitlab.com/qemu-project/qemu/-/issues/172) the script will add `FEATURES="-pid-sandbox"` to the `make.conf` file in the chrooted environment. Once the card has booted, **you can get rid of this option**.

If you use the 32bit mode (with `-M 32` or selecting a pi 0, 0W, 1 or 2) you have to use the f2fs filesystem with `-f f2fs` to bypass this [bug](https://bugs.gentoo.org/681790#c10)

## Debug

This part of the GenBerry work could be very long depending on the content of the `default` template. Thus you could have the impression the the script is stuck. To verify, do not hesitate to check the logs with:
```bash
tail -f /the/location/to/builder.log
```
The location of this log file is indicated in the script announce at the beginning.