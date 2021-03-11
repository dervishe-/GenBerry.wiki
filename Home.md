# [DRAFT] Welcome to the GenBerry wiki! [DRAFT]

## What is it ?

GenBerry build a minimal Gentoo system for several Raspberry Pi board models.
Actually the tested models are:

* Pi Zero v1.3 (2015)
* Pi ZeroW v1.1 (2017)
* Pi 1B v2 (2011,12)
* Pi 2B v1.1 (2014)
* Pi 3B v1.2 (2015)
* Pi 3B+ v? (20??)
* Pi 4B (2018)

GenBerry is basically a bash script which use only common tools found on every Linux distribution or BSD system. Only the name of the cross toolchains used could change depending on the system used. It is self sufficient, no dependencies.

## Several way to make the system

You can build the Gentoo system following three different ways:
1. **Create a sdcard**: you plug a sdcard in your computer and execute the script. At the end, you will have a working system on the card. Just plug the card in the raspberry, boot and voilà ! Well, you have one or two steps to do after the first boot. If you just have to make on card, you should use this solution.

For this method, you will have to use the `-d` option:
```bash
sudo GenBerry -m /dev/YOUR_DEVICE
```

2. **Create an image**: The script will build for you an image to put on a sdcard with `dd`. The size of the sdcard is fixed in the parameter of the script. This solution use loop devices. Once the system has boot, you will have to resize the main partition to fit the size of the sdard. If you have a lot of cards to do, generate an image one time and burn it on each card. You should use this solution. 

For this method, you will have to use the `-i` option:
```bash
sudo GenBerry -i
```

3. **Create a tarball**: The script will generate the complete system for you and make a tarball with it. As there's no sdcard provided, you will have to provide a valid fstab file to the script. Once the tarball generated, you have to partition your sdcard, formate it and mount it. Then you just have to expand the tarball in the card. If you want to tune the partitions, with a lot of card to do and don't want (as the previous solution) to expand the partition and filesystem, you should use this solution.

For this method, you will have to use the `-T` and `-F` options:
```bash
sudo GenBerry -T -F /YOUR/FSTAB_FILE
```

## Access to the Pi

Following your needs and the raspberry pi model, you will have to communicate with it. As we only use cross-compilation for the kernel, and wpa_supplicant isn't include in the stage 3, we can't use Wifi connection after the first boot. But we have three others way to do it:

1. **Ethernet connection**: On raspberry pi models with ethernet port, the script will install on the pi a firstrun script and register it in the `local` service. This script will launch `udhcpc` on `eth0`, start the `busybox-ntpd` service, install `dhcpcd`, delete itself and reboot. To communicate with the pi, you will need ssh. The `-S` option will register sshd in the default level.
```bash
sudo GenBerry -S
```
2. **USB Tethering***: For the raspberry pi Zero and ZeroW, you can use USB networking. For this, you have to use the `-U` option. Here again, you will also need the ssh connection (`-S`).
```bash
sudo GenBerry -U -S
```
 Once the image built, you plug it in the pi, and connect the pi to your computer via a USB cable plugged in the pi on the second USB port (NOT in the one for the power). After a certain time, you will be able to connect to the pi via ssh.
```bash
ifconfig usb0 10.0.1.1 netmask 255.255.255.0
route add 10.0.1.2 usb0
```

3. **Serial console**: for all the model, this is a direct way to access to the system. You have to use the `-u` option. This option might disable the bluetooth on Pi 3B, 3B+ and 4.
```bash
sudo GenBerry -u
```

## What you need ?

## Options

## Use cases