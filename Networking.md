## Ethernet connection
![Ethernet connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_ethernet.webp)

If the pi has an Ethernet port, no specific option is needed. Just plug the ethernet cable in your pi. Once the first boot is done, the local runlevel `firstRun.start` script will be run if you didn't use the `--use-qemu` option. To communicate with the pi, you will need ssh. Thus, when you will build the image, you must use the `--enable-sshd` option.
```bash
sudo GenBerry --enable-sshd
```

## USB Tethering
![USB connection](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/GB_usb.webp)

For the raspberry pi Zero and ZeroW, you can use USB networking. For this, you have to use the `--enable-usb-tether` option. Here again, you will also need the ssh connection (`--enable-sshd`).
```bash
sudo GenBerry --enable-usb-tether --enable-sshd
```
Once the image built, you plug it in the pi, and connect the pi to your computer via a USB cable plugged in the pi on the second USB port (NOT in the one for the power, see [picture above](./#Overview)).
After the boot, you will be able to connect to the pi via ssh as root.
The ip addresses are defined [here](https://github.com/dervishe-/GenBerry/blob/c39b174c13eec980242c4e1290f653c05d7909b0/Configs/GenBerry.cfg#L54)
```bash
ifconfig usb0 10.0.1.1 netmask 255.255.255.0
route add 10.0.1.2 usb0
```
To allow the pi to access to the outside world:
```bash
iptables -A POSTROUTING -t nat -j MASQUERADE -s 10.0.1.2
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables -P FORWARD ACCEPT
```

## Wireless

If the pi has wifi onboard, you can use it to connect the pi to your network. Just select the `-w` option followed by your wpa_supplicant.conf file.

```bash
sudo GenBerry -w /your/wpa_supplicant.conf --enable-sshd
```
This `--enable-sshd` option, will register `sshd` in the default runlevel and will tune the login options:
1. if it find a public ssh key, it will import it and config the `sshd` to allow root connection only with a key,
2. It will allow root connections with a password.