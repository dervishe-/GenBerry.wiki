Following your needs and the raspberry pi model, you will have to communicate with it. As we only use cross-compilation for the kernel, and wpa_supplicant isn't include in the stage 3, we can't use Wifi connection after the first boot. But we have three others way to do it.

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
To communicate with the pi, you will need ssh. Thus, when you will build the image, you must use the `-S` option.
```bash
sudo GenBerry -S
```
This `-S` option, will register `sshd` in the default runlevel and will tune the login options:
1. if it find a public ssh key, it will import it and config the `sshd` to allow root connection only with his key,
2. It will allow root connections with a password.

## USB Tethering
For the raspberry pi Zero and ZeroW, you can use USB networking. For this, you have to use the `-U` option. Here again, you will also need the ssh connection (`-S`).
```bash
sudo GenBerry -U -S
```
 Once the image built, you plug it in the pi, and connect the pi to your computer via a USB cable plugged in the pi on the second USB port (NOT in the one for the power). After a certain time, you will be able to connect to the pi via ssh.
```bash
ifconfig usb0 10.0.1.1 netmask 255.255.255.0
route add 10.0.1.2 usb0
```

## Serial console
For all the model, this is a direct way to access to the system. You have to use the `-u` option. This option might disable the bluetooth on Pi 3B, 3B+ and 4.
```bash
sudo GenBerry -u
```
