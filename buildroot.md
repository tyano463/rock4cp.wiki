`make menuconfig`


- FileSystem images > exact size  
128M -> 512M
- Target Packages > TextEditors and viewers > vim
- Target Packages > TextEditors and viewers > less
- Target Packages > Shell and utilities > bash
- Target Packages > Shell and utilities > sudo
- Target Packages > Shell and utilities > which
- Target Packages > Networking applications > openssh
- Target Packages > Networking applications > wget
- Target Packages > Graphic libraries and applications > mesa3d > Gallium vc4 driver
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Servers > xorg-server
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Libraries > libXaw
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Applications > xinit
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Applications > xinput
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Applications > xhost
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Applications > xkill
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Applications > xcalc(テスト用)
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Drivers > xf86-input-fbdev
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Drivers > xf86-input-mouse
- Target Packages > Graphic libraries and applications > X.org X Window System > X11R7 Drivers > xf86-input-vesa
- Target Packages > Graphic libraries and applications > mupdf
- Target Packages > Graphic libraries and applications > openbox
- Target Packages > Graphic libraries and applications > xterm
- Target Packages > Development tools > binutils > binutils binaries
- Target Packages > Development tools > gawk
- Target Packages > Development tools > git
- Target Packages > Development tools > grep
- Target Packages > Development tools > make
- Target Packages > Development tools > patch
- Target Packages > Development tools > pkgconf
- Target Packages > Development tools > sed
- System configuration > Path to the users table  
board/[board name]/[user table file]  
sample is berow  
```
tyano -1 tyano -1 =password /home/tyano /bin/bash - 
```
- xxx

# build device tree
手動コンパイル
```
LINUX_SRC=/path/to/buildroot/output/build/linux-custom; \
DTS_SRC_FILE=${LINUX_SRC}/arch/arm64/boot/dts/rockchip/rk3399-rock-4c-plus.dts; \
DTB_OUT_FILE=rk3399-rock-4c-plus.dtb; \
 gcc -E -P -x assembler-with-cpp \
 -I ${LINUX_SRC}/arch/arm/boot/dts \
 -I ${LINUX_SRC}/include \
 -I ${LINUX_SRC}/scripts/dtc/include-prefixes ${DTS_SRC_FILE} \
 | dtc -I dts -O dtb -i ${DTS_SRC_FILE} -o ${DTB_OUT_FILE}
```

逆変換
```
dtc -o rk3399-rock-4c-plus.dts rk3399-rock-4c-plus.dtb
```

# GNU除外
gnuに接続出来ない場合に修正する箇所

1. Config.in
```
 288     default "http://ftpmirror.gnu.org"
```
例えば以下のようにする。
```
default "https://ftp.jaist.ac.jp/pub/GNU"
```

2. package

以下の2箇所で繋がらなくなるため、
- download.savannah.gnu.org
- download.savannah.nongnu.org

置換する
```
find . -type f -name "*.mk" -exec sed -i.bak 's|http://download.savannah.nongnu.org/releases|https://sources.buildroot.net|g; s|https://download.savannah.nongnu.org/releases|https://sources.buildroot.net|g' {} +

find . -type f -name "*.mk" -exec sed -i.bak 's|http://download.savannah.gnu.org/releases|https://sources.buildroot.net|g; s|https://download.savannah.gnu.org/releases|https://sources.buildroot.net|g' {} +
```

