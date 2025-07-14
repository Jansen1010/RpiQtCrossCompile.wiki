# Raspberry Pi 4 64 bit Qt EGLFS Cross Compile

### Hardware:
Host [PC/Laptop]: Ubuntu 22.04 x86_64 AMD/Intel machine (or virtual machine)<br>
Target Raspberry Pi 4<br>


### Software:
Toolchain: Raspberry Pi 64 bit Cross Compile GCC 10.2.0<br>
Raspberry Pi 4 bullseye server 64 bit<br>

### Others:
Qt framework for Raspberry Pi 4 will be install at host PC here:<br>
~/embedded/qt5.15.17RPiBs64EGLFS/<br>
Assumed Raspberry Pi's IP is 192.168.1.98

## Steps/Settings for Raspberry Pi 4
Raspberry Pi 4 Debian bullseye server image, download page:<br>
https://downloads.raspberrypi.com/raspios_oldstable_lite_arm64/images/raspios_oldstable_lite_arm64-2025-05-07/2025-05-06-raspios-bullseye-arm64-lite.img.xz

Use this image:<br>
**2025-05-06-raspios-bullseye-arm64-lite.img**
<br>

Make bootable SD card by [Balena Etcher](https://etcher.balena.io/) with downloaded image from Raspberry Pi download page. Then insert to Raspberry Pi SD card slot and boot.<br>

After boot up, setup keyboard, sudo user and password, assumed user is 'pi'<br>

Config Raspberry Pi for ssh access:
```
sudo raspi-config
```
Choose 'interface->ssh' set 'enable' then exit raspi-config<br>

Create Raspberry Pi root password:
```
sudo su
passwd
# add your root password
```
Enable Raspberry Pi ssh by root
```
nano /etc/ssh/sshd_config
```
Add following line at the end:
```
PermitRootLogin yes
```
Control-x save and exit nano<br>
Restart ssh deamon:
```
service ssh restart
```
For more convenience to access Raspberry Pi with passwordless login, copy host pc ssh key to Raspberry Pi. This command run at Ubuntu PC:
```
ssh-keygen -t rsa
ssh-copy-id root@192.168.1.98
# input Raspberry Pi root password
```
Now you can login Raspberry Pi root without password.
```
ssh root@192.168.1.98
```

Change Raspberry Pi repos:
```
nano /etc/apt/sources.list
```
Uncomment the deb-src line then control-x to save<br>

Then update the Raspberry Pi Debian:
```
sudo apt update
sudo apt upgrade -y
sudo reboot
```
After boot up, login Raspberry Pi with Ubuntu PC by terminal<br>
Install library for Qt:
```
apt build-dep libqt5gui5 -y

apt install -y libxcb1 libxcb1-dev libx11-xcb1 libx11-xcb-dev \
  libxcb-keysyms1 libxcb-keysyms1-dev libxcb-image0 libxcb-image0-dev \
  libxcb-shm0 libxcb-shm0-dev libxcb-icccm4 libxcb-icccm4-dev \
  libxcb-sync0-dev libxcb-render-util0 libxcb-render-util0-dev \
  libxcb-xfixes0-dev libxrender-dev libxcb-shape0-dev libxcb-randr0-dev \
  libxcb-glx0-dev rsync gdbserver zlib1g-dev libudev-dev libinput-dev \
  libxcb-xinerama0-dev libxcb-xinerama0 libts-dev

# OpenGL EGL support
apt install -y mesa-utils libegl1-mesa libegl1-mesa-dev libgbm-dev libgbm1 \
  libgl1-mesa-dev libgl1-mesa-dri libgl1-mesa-glx libglu1-mesa libglu1-mesa-dev \
  zlib1g-dev libudev-dev libinput-dev libxcb-xinerama0-dev libxcb-xinerama0 libts-dev
```

### Setup Important Symlinks (Important)
```
wget https://raw.githubusercontent.com/abhiTronix/raspberry-pi-cross-compilers/master/utils/SSymlinker
sudo chmod +x SSymlinker
./SSymlinker -s /usr/include/aarch64-linux-gnu/asm -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/gnu -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/bits -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/sys -d /usr/include
./SSymlinker -s /usr/include/aarch64-linux-gnu/openssl -d /usr/include
./SSymlinker -s /usr/lib/aarch64-linux-gnu/crtn.o -d /usr/lib/crtn.o
./SSymlinker -s /usr/lib/aarch64-linux-gnu/crt1.o -d /usr/lib/crt1.o
./SSymlinker -s /usr/lib/aarch64-linux-gnu/crti.o -d /usr/lib/crti.o

ln -s /usr/lib/aarch64-linux-gnu/*.so /usr/lib
```


## Steps/Settings for Host Ubuntu PC
Prepare for Qt and build environment:
```
# GCC
sudo apt install build-essential
# generic font configuration library - runtime
sudo apt install libfontconfig1

# OpenGL libraries
sudo apt install mesa-common-dev
sudo apt install libglu1-mesa-dev

# XCB xinerama extension
sudo apt install libxcb-xinerama0

# OpenGL EGL support
sudo apt install -y mesa-utils libegl1-mesa libegl1-mesa-dev libgbm-dev libgbm1 \
  libgl1-mesa-dev libgl1-mesa-dri libgl1-mesa-glx libglu1-mesa libglu1-mesa-dev \
  zlib1g-dev libudev-dev libinput-dev libxcb-xinerama0-dev libxcb-xinerama0 libts-dev
```

Toolchain for cross compile, download page:<br>
https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.2.0/

Install some library for debug:
```
sudo apt -y install git bison python-is-python3 gperf
sudo apt -y install libncurses5 libpython2.7
```
Some Ubuntu need to install libpython3.8 for cross compile debugger
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install libpython3.8
```

Download Qt 5.15.17 source code from [Qt archive](https://download.qt.io/archive/qt/5.15/5.15.17/single/)
Then extract Qt source code in destination directory
```
cd ~
mkdir embedded
mkdir embedded/qt5.15.17RPiBs64EGLFS
# working directory
mkdir embedded/tools
# toolchain directory
tar xf ~/Downloads/cross-gcc-10.2.0-pi_64.tar.gz -C ~/embedded/tools/
# extract toolchange
tar xf ~/Downloads/qt-everywhere-opensource-src-5.15.17.tar.xz -C ~/embedded/qt5.15.17RPiBs64EGLFS/
# extract Qt 5 source
```
### Hack Qt source files
Create qmake for Raspberry Pi 64 bit<br>
Make qmake directory
```
cd ~/embedded/qt5.15.17RPiBs64EGLFS/
mkdir qt-everywhere-src-5.15.17/qtbase/mkspecs/devices/linux-rasp-pi4-v3d-aarch64-g++
```
Create qmake.conf file by nano
```
nano qt-everywhere-src-5.15.17/qtbase/mkspecs/devices/linux-rasp-pi4-v3d-aarch64-g++/qmake.conf
```
add following line:
```
include(../common/linux_device_pre.conf)

QMAKE_LIBS_EGL         += -lEGL
QMAKE_LIBS_OPENGL_ES2  += -lGLESv2 -lEGL

QMAKE_CFLAGS            = -march=armv8-a -mtune=cortex-a53
QMAKE_CXXFLAGS          = $$QMAKE_CFLAGS

DISTRO_OPTS            += deb-multi-arch
DISTRO_OPTS            += aarch64

EGLFS_DEVICE_INTEGRATION = eglfs_kms

include(../common/linux_arm_device_post.conf)

load(qt_config)

```
ctrl-x save and exit<br>

Make qplatformdefs.h file
```
nano qt-everywhere-src-5.15.17/qtbase/mkspecs/devices/linux-rasp-pi4-v3d-aarch64-g++/qplatformdefs.h
```
add following line:
```
#include "../../linux-g++/qplatformdefs.h"
```
ctrl-x save and exit<br>

Copy linux-arm-gnueabi-g++ to linux-arm-gnueabihf-g++
```
cp -R qt-everywhere-src-5.15.17/qtbase/mkspecs/linux-arm-gnueabi-g++ qt-everywhere-src-5.15.17/qtbase/mkspecs/linux-arm-gnueabihf-g++
sed -i -e 's/arm-linux-gnueabi-/arm-linux-gnueabihf-/g' qt-everywhere-src-5.15.17/qtbase/mkspecs/linux-arm-gnueabihf-g++/qmake.conf
```

Create sysroot directory and sync files from Raspberry Pi for cross compile
```
mkdir sysroot sysroot/usr
rsync -avz root@192.168.1.98:/lib sysroot
rsync -avz root@192.168.1.98:/usr/include sysroot/usr
rsync -avz root@192.168.1.98:/usr/lib sysroot/usr
```
Repair symbolic link
```
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot
```

Make qt5build for configuation and compile Qt
```
mkdir qt5build
cd qt5build

../qt-everywhere-src-5.15.17/configure -release -opengl es2 -no-feature-eglfs_brcm \
  -device linux-rasp-pi4-v3d-aarch64-g++ \
  -device-option CROSS_COMPILE=~/embedded/tools/cross-pi-gcc-10.2.0-64/bin/aarch64-linux-gnu- \
  -sysroot ~/embedded/qt5.15.17RPiBs64EGLFS/sysroot -opensource -confirm-license \
  -skip qtwayland -skip qtlocation -skip qtscript -skip qtwebengine -make libs \
  -prefix /usr/local/qt5 -hostprefix ~/embedded/qt5.15.17RPiBs64EGLFS/qt5 \
  -no-use-gold-linker -v

make -j16
make install
```
Sync back Qt framework to Raspberry Pi
```
cd ..
rsync -avz sysroot/usr/local/qt5 root@192.168.1.98:/usr/local
```

