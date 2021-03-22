If you have a screen and a keyboard plugged in your Pi, you can access directly to it. This is in case you do not have the required devices.

Following your needs and the raspberry pi model, you will have to communicate with it. As wpa_supplicant isn't include in the stage 3, you can't use Wifi connection after the first boot if the `--use-qemu` isn't used for the build. But we have three others way to do it.

## Ethernet connection
When the Pi board allows it (that is to say: it have an Ethernet port), this is the default behavior. Your Pi needs to be connected via Ethernet cable. Once the first boot is done, the local runlevel `firstRun.start` script will be run. The content of this script is defined in the [GenBerry.cfg](../blob/master/GenBerry.cfg) file.
```bash
#!/usr/bin/env bash
busybox udhcpc -i eth0
rc-service busybox-ntpd restart
emerge dhcpcd
rm /etc/local.d/firstRun.start
reboot
```
Basically, it will fix the Ethernet network for you with dhcpcd, delete himself after a success and reboot the pi.
To communicate with the pi, you will need ssh. Thus, when you will build the image, you must use the `--enable-sshd` option.
```bash
sudo GenBerry --enable-sshd
```
This `--enable-sshd` option, will register `sshd` in the default runlevel and will tune the login options:
1. if it find a public ssh key, it will import it and config the `sshd` to allow root connection only with his key,
2. It will allow root connections with a password.

## USB Tethering
For the raspberry pi Zero and ZeroW, you can use USB networking. For this, you have to use the `--enable-usb-tether` option. Here again, you will also need the ssh connection (`--enable-sshd`).
```bash
sudo GenBerry --enable-usb-tether --enable-sshd
```
 Once the image built, you plug it in the pi, and connect the pi to your computer via a USB cable plugged in the pi on the second USB port (NOT in the one for the power). After a certain time, you will be able to connect to the pi via ssh.
```bash
ifconfig usb0 10.0.1.1 netmask 255.255.255.0
route add 10.0.1.2 usb0
```

## Serial console
For all the model, this is a direct way to access to the system. You have to use the `--enable-serial` option. This method allow you to watch live boot messages and could be useful for debugging, but it didn't provide access to internet (which is not the case for the other methods).

This option might disable the bluetooth on Pi 3B, 3B+ and 4.
```bash
sudo GenBerry --enable-serial
```

## Overview

| |Ethernet|USB tethering|Serial|
|:----:|:------:|:-----------:|:----:|
|Need ssh| X | X | |
|Internet access| X | X | |
|Watch live boot| | | X |
|Connection|![Ethernet connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_ethernet.webp)|![USB connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_usb.webp)|![Serial connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_serial.webp)|