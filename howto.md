# 一、交叉编译工具

> 参考网站：[riscv交叉编译](https://github.com/riscv-collab/riscv-gnu-toolchain)

### Getting the sources

This repository uses submodules, but submodules will fetch automatically on demand, so `--recursive` or `git submodule update --init --recursive` is not needed.

```shell
git clone https://gitee.com/riscv-mcu/riscv-gnu-toolchain.git
```

### Prerequisites

Several standard packages are needed to build the toolchain.

On Ubuntu, executing the following command should suffice:

```shell
apt-get install autoconf automake autotools-dev curl python3 libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev
```



### Installation (Newlib)

To build the Newlib cross-compiler, pick an install path. If you choose, say, `/opt/riscv`, then add `/opt/riscv/bin` to your `PATH` now. Then, simply run the following command:

```shell
./configure --prefix=/opt/riscv 
make -j64 
```



### Installation (Linux)

To build the Linux cross-compiler, pick an install path. If you choose, say, `/opt/riscv`, then add `/opt/riscv/bin` to your `PATH` now. Then, simply run the following command:

```shell
./configure --prefix=/opt/riscv
make linux -j64
```

The build defaults to targetting RV64GC (64-bit)



# 二、KVM RISCV64 on QEMU

## 1. Build QEMU with RISC-V Hypervisor Extension Emulation

#### 若缺失依赖，安装对应依赖

```
apt-get install pkg-config,ninja-build,libglib2.0-dev  binutils-dev libboost-all-dev  libssl-dev libpixman-1-dev 
```


#### 安装Qemu

> ps:支持16K页粒度页表的qemu源码位于code/16k/qemu下，之后所有的操作建议在code/16k目录下完成

```shell
cd qemu
git submodule init
git submodule update --recursive
./configure --target-list="riscv64-softmmu"
make -j64
cd ..
```



## 2. Build OpenSBI Firmware

```shell
git clone https://github.com/riscv/opensbi.git
cd opensbi
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
make PLATFORM=generic -j64
cd ..
```

## 3. Build Common Host & Guest Linux Kernel Image

We can use same RISC-V 64bit Linux kernel as Guest and Host kernel so no need to compile them separately.

> ps:支持16K页粒度页表的linux源码位于code/16k/linux下，之后所有的操作建议在code/16k目录下完成

```shell
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
mkdir build-riscv64
make -C linux O=`pwd`/build-riscv64 defconfig
make -C linux O=`pwd`/build-riscv64 -j64
```

The above commands will create:

1. `build-riscv64/arch/riscv/boot/Image` which will be our Guest and Host kernel
2. `build-riscv64/arch/riscv/kvm/kvm.ko` which will be our KVM RISC-V module

## 4. Add libfdt library to CROSS_COMPILE SYSROOT directory

We need libfdt library in the cross-compile toolchain for compiling KVMTOOL RISC-V (described in next step). 

The libfdt library is generally not available in the cross-compile toolchain so we need to explicitly compile libfdt from DTC project and add it to CROSS_COMPILE SYSROOT directory.

```shell
git clone git://git.kernel.org/pub/scm/utils/dtc/dtc.git
cd dtc
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
export CC="${CROSS_COMPILE}gcc -mabi=lp64d -march=rv64gc"
TRIPLET=$($CC -dumpmachine)
SYSROOT=$($CC -print-sysroot)
make libfdt
make NO_PYTHON=1 NO_YAML=1 DESTDIR=$SYSROOT PREFIX=/usr LIBDIR=/usr/lib64/lp64d install-lib install-includes
cd ..
```

## 5. Build KVMTOOL

### 克隆源码
```shell
git clone https://git.kernel.org/pub/scm/linux/kernel/git/will/kvmtool.git
```
### 修改KVMTOOL使其支持16K页大小

```c
-- kvmtool/riscv/include/kvm/kvm-arch.h
#define MAX_PAGE_SIZE		SZ_16K
```

```makefile
-- kvmtool/Makefile
CC	:= $(CROSS_COMPILE)gcc  
CFLAGS	:= -Wl,-z,max-page-size=16384
```

```shell
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
cd kvmtool
make clean
make lkvm-static -j16
${CROSS_COMPILE}strip lkvm-static
cd ..
```

## 6. Build Host RootFS containing KVM RISC-V module, KVMTOOL and Guest Linux

#### busybox

* 从github仓库中获取源码
```shell
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
git clone https://github.com/kvm-riscv/howto.git
wget https://busybox.net/downloads/busybox-1.33.1.tar.bz2
tar -C . -xvf ./busybox-1.33.1.tar.bz2
mv ./busybox-1.33.1 ./busybox-1.33.1-kvm-riscv64
```

* 编译busybox
```sh
cp -f ./howto/configs/busybox-1.33.1_defconfig busybox-1.33.1-kvm-riscv64/.config
make -C busybox-1.33.1-kvm-riscv64 oldconfig
make -C busybox-1.33.1-kvm-riscv64 install -j64 CFLAGS=-Wl,-z,max-page-size=16384
mkdir -p busybox-1.33.1-kvm-riscv64/_install/etc/init.d
mkdir -p busybox-1.33.1-kvm-riscv64/_install/dev
mkdir -p busybox-1.33.1-kvm-riscv64/_install/proc
mkdir -p busybox-1.33.1-kvm-riscv64/_install/sys
mkdir -p busybox-1.33.1-kvm-riscv64/_install/apps
ln -sf /sbin/init busybox-1.33.1-kvm-riscv64/_install/init
cp -f ./howto/configs/busybox/fstab busybox-1.33.1-kvm-riscv64/_install/etc/fstab
cp -f ./howto/configs/busybox/rcS busybox-1.33.1-kvm-riscv64/_install/etc/init.d/rcS
cp -f ./howto/configs/busybox/motd busybox-1.33.1-kvm-riscv64/_install/etc/motd
```

* 为Guest OS 提供根文件系统
```sh
cd busybox-1.33.1-kvm-riscv64
cp -r _install _install_guest
mv _install _install_host
mv _install_guest _install 
cd ..
cd busybox-1.33.1-kvm-riscv64/_install; find ./ | cpio -o -H newc > ../../guest.img; cd -
```


* 为Host OS 提供根文件系统
```sh
cd busybox-1.33.1-kvm-riscv64/
mv _install _install_guest
mv _install_host _install 
cd ..
cp -f guest.img busybox-1.33.1-kvm-riscv64/_install/apps
cd busybox-1.33.1-kvm-riscv64/_install; find ./ | cpio -o -H newc > ../../rootfs_kvm_riscv64.img; cd -
cp -f ./kvmtool/lkvm-static busybox-1.33.1-kvm-riscv64/_install/apps
cp -f ./build-riscv64/arch/riscv/boot/Image busybox-1.33.1-kvm-riscv64/_install/apps
cp -f ./build-riscv64/arch/riscv/kvm/kvm.ko busybox-1.33.1-kvm-riscv64/_install/apps
cd busybox-1.33.1-kvm-riscv64/_install; find ./ | cpio -o -H newc > ../../rootfs_kvm_riscv64.img; cd -
```

The above commands will create `rootfs_kvm_riscv64.img` which will be our Host RootFS containing KVMTOOL and Guest Linux.

## 7. Run RISC-V KVM on QEMU

Run Host Linux with Host RootFS on QEMU

```shell
./qemu/build/riscv64-softmmu/qemu-system-riscv64  -M virt -m 2G -nographic -bios opensbi/build/platform/generic/firmware/fw_jump.bin -kernel ./build-riscv64/arch/riscv/boot/Image -initrd ./rootfs_kvm_riscv64.img -append "root=/dev/ram rw console=ttyS0 earlycon=sbi"
```

Insert the KVM RISC-V module

```shell
insmod apps/kvm.ko
```

Run Guest Linux using KVMTOOL after the KVM RISC-V module is inserted

```shell
insmod apps/kvm.ko
./apps/lkvm-static run -m 512 -c1 --console serial -i ./apps/guest.img  -p "console=ttyS0 earlycon=uart8250,mmio,0x3f8" -k ./apps/Image --debug
```

