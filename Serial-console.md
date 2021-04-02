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