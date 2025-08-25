# About

Instructions to make a radxa zero3 device image

# Building

## Enter the environment

To get the environment going, just do

```shell
$ export PATH="$PWD/src/bin:$PWD/node_modules/.bin:$PATH"
$ rsdk devcon up
$ rsdk devcon
```

## Building the rsetup deb

First, clone the rsetup repo

```shell
$ https://github.com/radxa-pkg/rsetup
```

enter the devenvironment as per above with 'rsdk devcon' and make any modifications to 'config/before.txt', to finally build the debs

```shell
$ make deb
```

and copy the .deb files into the rsdk folder

```
$ cd ../rsdk
$ mkdir debs
$ mv ../*.deb debs/
```

and you can now build the image

```
$ rsdk build --debs ./debs/ --no-vendor-packages radxa-zero3 bookworm cli
```

# Flashing

Use the rkdeveloptool to check if there is a device in maskroom connected

```shell
$ sudo rkdeveloptool ld
DevNo=1	Vid=0x2207id=0x350a,LocationID=104	Maskrom
```

Then, simply flash the boot image

```shell
$ sudo rkdeveloptool db rk356x_spl_loader_ddr1056_v1.12.109_no_check_todly.bin
Downloading bootloader succeeded.
```

And finally just flash the actual image
```shell
$ sudo rkdeveloptool wl 0 [IMAGE_FILE]
Write LBA from file (xx%)
```

# Resources

* [RSDK Setup](https://docs.radxa.com/en/compute-module/cm3j/low-level-dev/rsdk)
* [EMMC Flashing](https://forum.radxa.com/t/flashing-of-emmc-on-radxa-zero-3w-fails/19692/12)
* [USB Networking](https://docs.radxa.com/en/compute-module/cm3j/radxa-os/usbnet#enable-ncm-services)

