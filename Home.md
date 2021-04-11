# Welcome to the GenBerry wiki
![logo GenBerry: a gentoo logo with raspberry texture](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GenBerry.webp)

Here you can find several information about GenBErry

## What is it ?

GenBerry build a minimal Gentoo system for several Raspberry Pi boards.
Actually the tested models are:

* Pi Zero v1.3 (2015)
* Pi ZeroW v1.1 (2017)
* Pi 1B v2 (2011,12)
* Pi 1B+ (20??)
* Pi 2B v1.1 (2014)
* Pi 3B v1.2 (2015)
* Pi 3B+ v? (20??)
* Pi 4B (2018)

GenBerry is basically a bash script which use only common tools found on every Linux distribution or BSD system. Only the name of the cross toolchains used could change depending on the distribution used and the use of qemu (not mandatory) which require a gentoo host.

## Configuration

You can customize the final image using the CLI options, the configuration files and/or the templates.

### Command line options

In this [page](Options) you will find the complete description of the several options. You have the short options which require an argument and the long options which doesn't. As you will notice, the command line you will have to use to generate a specific system could be very long. To shorten it, you could use the configuration files.

You can use the charts on [this page](Which-options-to-use-%3F)

### Configuration files

All the configuration files are located in the [Configs](../blob/develop/Configs) directory. There are three types of configuration files:
1. [GenBerry.cfg](../blob/develop/Configs/GenBerry.cfg): Here you can fully customize your future image. It allow you to fix the localization, the networking, the device, the partition scheme, the filesystems used, etc. All the modifications registered in this file are permanent (well until another config modification). You can use it to fix the values you will use for all your rpi boards (as localization for instance) and use the CLI options for the specifics details. 

2. [firstRun.start](../blob/develop/Configs/firstRun.start): This is the script executed during the first boot if you didn't used the `--use-qemu` option and if your rpi has a network access (`eth0` or `wlan0`). By default, it setup the connections , fix the time, delete itself and reboot. You can customize it but keep in mind that as it doesn't have a stop script, this "service" is meant to be used only one time. If you want something permanent, just write your own `/etc/local.d/` scripts.

3. `rpi*.conf`: Those are several files which describe each raspberry pi boards handled by the script. It is a good idea not to touch those values but you can experiment and fix the `CFLAGS` for instance.

### Templates

With the two other solutions above, you will have a basic working gentoo image. But if you have a lot of installation work to do (aka compilation) this could be time consuming especially if you have several copies to do but with different boards.

The solution is to build a template which will be executed during the generation of the image. All the compilation work will be executed on a chroot on the host machine. At the end, you will have a complete working image ready to use.

As an example i wrote a [pidp11 template](../blob/develop/Templates/pidp11) which turn your raspberry pi in a PDP11 (work based on the awesome work from [Oscar Vermeulen](https://obsolescence.wixsite.com/obsolescence/pidp-11-building-instructions) :)

[Here](../wiki/Templates) you will find a more detailed about the existing templates

## [Several ways to build the system](../wiki/Several-ways-to-build-the-system) ##

## Acces to the Pi ##

| |[Wireless](Networking#wireless)|[Ethernet](Networking#ethernet-connection)|[USB tethering](Networking#usb-tethering)|[Serial](Serial-console)|
|:----:|:---:|:---:|:-----------:|:----:|
|Need ssh| X | X | X | |
|Internet access| X | X | X | |
|Watch live boot messages| | | | X |
|Connection| |![Ethernet connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_ethernet.webp)|![USB connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_usb.webp)|![Serial connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_serial.webp)|

## [Localize your Pi](Localization) ##

## [Use of qemu](Use-of-qemu) ##

## About building time

Some test about the duration of the build process. Bare in mind that when you use qemu, the tasks of the firstRun.start will be executed during the chroot time. That explain the duration differences between with and without qemu.

### Basic install on a sdcard for a pi Zero:

```bash
time ./GenBerry -b 0 -d /dev/sda --enable-usb-tether --enable-sshd -m ./Work -u dervishe
```

  - without pre-existing install files (first run)

```bash
real	19m38,726s
user	90m44,391s
sys 	8m19,119s
```

  - with pre-existing install files

```bash
real	4m36,102s
user	1m2,188s
sys	0m28,701s
```

### Basic install on a sdcard for a pi Zero with qemu:

```bash
time ./GenBerry -b 0 -d /dev/sda --enable-usb-tether --enable-sshd -m ./Work -u dervishe -f f2fs --use-qemu
```

  - without pre-existing install files (first run)

```bash
real	113m2,517s
user	255m12,556s
sys	33m47,822s
```

  - with pre-existing install files

```bash
real	97m8,086s
user	159m54,596s
sys	17m28,860s
```