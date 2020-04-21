# Welcome to the yocto wiki!
## In this pages, it shows how to do below tasks:

* set up the yocto and build an image for raspberry Pi 3+
* set up the root password, create a user with user name and password
* enable the serial port
* create a simple application and put into filesystem

## set up the yocto and build an image for raspberry Pi 3+
```
git clone -b pyro git://git.yoctoproject.org/poky.git
mkdir sources
cd sources
git clone -b pyro git://git.openembedded.org/meta-openembedded
git clone -b pyro https://github.com/agherzan/meta-raspberrypi.git
cd ..
source poky/oe-init-build-env rpi-estei-build
bitbake-layers add-layer ../sources/meta-raspberrypi  
bitbake-layers add-layer ../sources/meta-openembedded/meta-oe/
bitbake-layers add-layer ../sources/meta-openembedded/meta-python/
bitbake-layers add-layer ../sources/meta-openembedded/meta-networking.
```

Change the machine to raspberryPi 3.
edit >  conf/local.conf
and change 
> MACHINE? = "qemux86" by MACHINE? = "raspberrypi3"
change EXTRA_IMAGE_FEATURES like:
> EXTRA_IMAGE_FEATURES? = 'package-management debug-tweaks'
adding below to enable usart
> ENABLE_UART = "1"
## set up the root password, create a user with user name and password
> INHERIT += "extrausers"
> EXTRA_USERS_PARAMS = "usermod -P xxx root;useradd -P user xxx;"

## Create a simple application and put that into file system
adding a new layer called pjiang, under poky folder:
```
yocto-layer create pjiang
bitbake-layers add-layer "../meta-pjiang"
```
change the poky/meta-pjiang/recipes-pjiang/pjiang/pjiang_1.0.bb as below
```
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"
DESCRIPTION = "Example pjiang application for Yocto build."
SECTION = "pjiang"
DEPENDS = ""
SRC_URI = "file://test.c"
S = "${WORKDIR}"
do_compile() {
    ${CC} test.c -o pjiang ${CFLAGS}
}
do_install() {
    install -d ${D}${bindir}
    install -m 0755 pjiang ${D}${bindir}
}
INSANE_SKIP_${PN} = "ldflags"
#For dev packages only
INSANE_SKIP_${PN}-dev = "ldflags"
```

create a folder name pjiang and put test.c as below in that folder:
```
#include "stdio.h"
void main()
{
 printf("hello world\n");
}
```

change the layer config file "poky/meta-pjiang/conf/layer.conf"
here can use IMAGE_INSTALL_append to install all required file to filesystem, for example pjiang and vim, you can put configure file as well.

```
BBPATH := "${BBPATH}:${LAYERDIR}"
# We have a packages directory, add to BBFILES 
BBFILES := "${BBFILES} ${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"
BBFILE_COLLECTIONS += "pjiang"
BBFILE_PATTERN_pjiang := "^${LAYERDIR}/"
BBFILE_PRIORITY_pjiang := "5"
IMAGE_INSTALL_append = " vim pjiang"
```

Finally add the layer to build system.
edit 'rpi-estei-build/conf/bblayers.conf'
change like below:
```
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  /mydrive/build/mypi/poky/meta \
  /mydrive/build/mypi/poky/meta-poky \
  /mydrive/build/mypi/poky/meta-yocto-bsp \
  /mydrive/build/mypi/sources/meta-raspberrypi \
  /mydrive/build/mypi/sources/meta-openembedded/meta-oe \
  /mydrive/build/mypi/sources/meta-openembedded/meta-python \
  /mydrive/build/mypi/sources/meta-openembedded/meta-networking \
  **/mydrive/build/mypi/poky/meta-pjiang** \
```
Last step is to build the system, it will take very long time:
from folder rpi-estei-build
`bitbake rpi-basic-image`

## Burn SDcard (from rpi-estei-build/tmp/deploy/images/raspberrypi3)
`sudo dd if=rpi-basic-image-raspberrypi3-xxx.rootfs.rpi-sdimg of=/dev/sdc bs=1M`

Put the sdcard to raspberry Pi, and login with root/xxx , when you run pjiang, you should see hello world.