## Overview

| |Wireless|Ethernet|USB tethering|Serial|
|:----:|:---:|:---:|:-----------:|:----:|
|Need ssh| X | X | X | |
|Internet access| X | X | X | |
|Watch live boot| | | | X |
|Connection| |![Ethernet connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_ethernet.webp)|![USB connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_usb.webp)|![Serial connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_serial.webp)|


## Wireless

If the pi has wifi onboard, you can use it to connect the pi to your network. Just select the `-w` option followed by your wpa_supplicant.conf file.

```bash
sudo GenBerry -w /your/wpa_supplicant.conf --enable-sshd
```
This `--enable-sshd` option, will register `sshd` in the default runlevel and will tune the login options:
1. if it find a public ssh key, it will import it and config the `sshd` to allow root connection only with his key,
2. It will allow root connections with a password.


## Ethernet connection

If the pi has an Ethernet port, no specific option is needed. Just plug the ethernet cable in your pi. Once the first boot is done, the local runlevel `firstRun.start` script will be run if you didn't use the `--use-qemu` option. To communicate with the pi, you will need ssh. Thus, when you will build the image, you must use the `--enable-sshd` option.
```bash
sudo GenBerry --enable-sshd
```

## USB Tethering
For the raspberry pi Zero and ZeroW, you can use USB networking. For this, you have to use the `--enable-usb-tether` option. Here again, you will also need the ssh connection (`--enable-sshd`).
```bash
sudo GenBerry --enable-usb-tether --enable-sshd
```
Once the image built, you plug it in the pi, and connect the pi to your computer via a USB cable plugged in the pi on the second USB port (NOT in the one for the power, see [picture above](./#Overview)). After a certain time, you will be able to connect to the pi via ssh.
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
To connect your Pi to the computer using the serial console, you have to use a USB-Serial converter like this one:

![picture of the converter](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/USB-Serial.webp)

You only meed 3 connectors (Don't connect the +3.3V and/or +5V):
* GND
* TX
* RX

As always, the `RX` connector of the Pi is linked to the `TX` connector on the USB and vice-versa.
Once you have connected your USB-Serial converter, you will have on your host a device: `/dev/ttyUSBX` or `/dev/ttyAMAX` where `X` stands for 0 or 1, 2 ...
Using this device, you will be able to connect to your pi on your host with for instance `minicom`
```bash
minicom -D /dev/ttyUSB0 -o -b 115200
```
With `CTRL+a+o` access to the `Serial port configuration` and make sure you have the same value (except for the name of the device of course) as the picture below:

![picture of the minicom screen](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/minicom_config.webp)