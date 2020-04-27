# adding a layer to build go-lang app
```
yocto-layer create mygo
```
edit mypi/poky/meta-mygo/recipes-example/example/mygo_0.1.bb as below
```
SUMMARY = "Simple helloworld application"
SECTION = "examples"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "file://helloworld.go"

export GOROOT="/usr/local/go"
export GOARM="5"
export GOOS="linux"
export GOARCH="arm"
S = "${WORKDIR}"

do_compile() {
	      /usr/local/go/bin/go build helloworld.go
}

do_install() {
	     install -d ${D}${bindir}
             install -m 0755 helloworld ${D}/${bindir}
}
```
edit  mypi/poky/meta-mygo/recipes-example/example/mygo-0.1/helloworld.go as below
```
package main
 
import (
    "fmt"
    "time"
)
 
func main() {
        for  {
        fmt.Println("Hello, world !")
        time.Sleep(2 * time.Second)
     }
}

```
edit the mypi/poky/meta-mygo/conf/layer.conf as below
```
BBPATH .= ":${LAYERDIR}"

# We have recipes-* directories, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
        ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "mygo"
BBFILE_PATTERN_mygo = "^${LAYERDIR}/"
BBFILE_PRIORITY_mygo = "6"
IMAGE_INSTALL_append = "  mygo"
```
Make sure the > /mydrive/build/mypi/poky/meta-mygo in the mypi/rpi-estei-build/conf/bblayer.conf

# Adding this go program into the inittab, to allow it start automatically
edit poky/meta/recipes-core/sysvinit/sysvinit-inittab_2.88dsf.bb
adding below at the end of this file
```
do_install_append(){

    echo "MM:12345:respawn:/usr/bin/helloworld" >> ${D}${sysconfdir}/inittab

}
```
# Burn the SDcard, and the hello world should print to console every 2 second from go program
