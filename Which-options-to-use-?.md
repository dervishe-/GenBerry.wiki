To help you to correctly choose your options, here's some charts i done:

## The board, the system and the media

![Choose your board, system and install type](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/options_install_1.webp)

## The kernel

![Options about the kernel](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/options_install_2.webp)

The command to retrieve the list of usable kernel branch is:
```bash
git ls-remote https://github.com/raspberrypi/linux | grep -v "pull\|patch" | grep head | cut -d '/' -f 3 | grep "^rpi-[0-9].*y$" | sort -rV
``` 

## The network

![Options about networking](https://raw.githubusercontent.com/dervishe-/GenBerry/develop/Medias/options_install_3.webp)

## The localization
