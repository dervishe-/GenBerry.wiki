You can build the Gentoo system following three different ways:
## Use a device ##
Plug a sdcard in your computer and execute the script. At the end, you will have a working system on the card. Just plug the card in the raspberry, boot and voilà ! Well, you have one or two steps to do after the first boot. 

If you just have to make one card, you should use this solution.

For this method, you will have to use the `-d` option:
```bash
sudo GenBerry -d /dev/YOUR_DEVICE
```

## Create an image to burn ##
The script will build for you an image to put on a sdcard with `dd`. The size of the sdcard is fixed in the parameter of the script. This solution use loop devices. Once the system has boot, you will have to resize the main partition to fit the size of the sdard. 

If you have a lot of cards to do, generate an image one time and burn it on each card. You should use this solution. 

For this method, you will have to use the `-i` option:
```bash
sudo GenBerry -i
```
To verify the image after the creation:
```bash
sudo losetup -fP yourImage.img
```
The you will have `/dev/loopXpY` partitions that you can mount.

## Create a tarball ##
The script will generate the complete system for you and make a tarball with it. As there's no sdcard provided, you will have to provide a valid `fstab` file to the script. Once the tarball generated, you have to partition your sdcard, format it and mount it. Then you just have to expand the tarball in the card.

If you want to tune the partitions, with a lot of card to do and don't want (as the previous solution) to expand the partition and filesystem, you should use this solution. This solution provide also the lightest result between the three methods for the size.

For this method, you will have to use the `-T` and `-F` options:
```bash
sudo GenBerry -T -F /YOUR/FSTAB_FILE
```
Here is an example of tarball creation (accelerated 4 times and final tarball creation duration reduced by half approx):

![Tarball creation usecase](https://github.com/dervishe-/GenBerry/blob/master/Medias/GenBerry_tarball.gif)