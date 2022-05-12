# Proj121-Page table using hash table

>  使用哈希页表实现虚拟机的stage-2页表

## 一、问题重述

RISC-V指令集以其开源运作模式，获得世界各地研究人员和开发人员的青睐。随着RISC-V社区的发展，以及开源工作的不断努力，目前RISC-V指令已经正式支持虚拟化功能，即H-extension。当前，能够运行虚拟化软件的仿真器以及操作系统都在社区可公开使用。本项目将在RISC-V仿真平台（RISC-V QEMU）上运行RISC-V虚拟机，并以此作为开发环境。

影响访存性能的因素较多，从页表的角度来看，细粒度页会增加单位内存的TLB条目数量，导致TLB换入换出开销较大。现有的RISC-V只实现了4K页粒度，对内存需求较大的应用不友好。因此，在RISC-V的仿真器和Hypervisor中实现16K粒度的页表，可以降低TLB压力，提升TLB命中率以提升访存性能。此外，除了提升页粒度，还可以通过减少寻址开销，例如使用哈希索引提升访存性能。

因此，我们最终目标为在RISC-V的仿真器和Hypervisor中实现哈希页表，提升地址翻译的效率。

## 二、设计思路

### 2.1 基本的环境搭建和熟悉

（1）安装RISC-V交叉编译工具

（2）编译带有RISC-V Hypervisor Extension Emulation的QEMU

（3）交叉编译OpenSBI Firmware

（4）交叉编译 Host/Guest Linux内核

（5）将libfdt加入CROSS_COMPILE SYSROOT 目录

（6）交叉编译KVMTOOL

（7）交叉编译Host OS带有RISC-V模块的根文件系统、KVMTOOL以及Guest OS

（8）在QEMU上运行RISC-V KVM

### 2.2 在RISC-V的stage-2中实现16K粒度的页表项格式

- 设计RISC-V stage-2的16K粒度的页表项格式

- 在RISC-V Hypervior的stage-2缺页流程中，建立以16K粒度的页表

- 在RISC-V仿真器中，在stage-2的MMU中实现16K粒度的页表寻址的仿真逻辑

### 2.3 在RISC-V的stage-2中实现哈希页表

- 设计RISC-V stage-2的哈希页表

- 在RISC-V Hypervior的stage-2缺页流程中，实现哈希页表建立过程

- 在RISC-V仿真器中，在stage-2的MMU中实现哈希页表寻址的仿真逻辑


## 三、实现描述

### 3.1 基本的环境搭建和熟悉

#### 3.1.1 交叉编译工具

**(1)获取交叉工具链的源代码**

使用如下指令获取对应仓库中工具链的源码：

```shell
git clone https://gitee.com/riscv-mcu/riscv-gnu-toolchain.git
```

这个仓库使用了子模块，而子模块会自动进行获取，因此不需要再添加`--recursive`或者`git submodule --init --recursive`

**（2）安装必需的编译构建工具**

在编译交叉工具链前，需要下载一些必要的命令

在Ubuntu系统中，可以使用如下代码：

```shell
apt-get install autoconf automake autotools-dev curl python3 libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev
```

**（3）编译与安装**

若要安装Newlib版本的交叉编译器，选择一个安装路径。例如，如果选则的路径为`opt/riscv`，则需要添加`/opt/riscv/bin`到环境路径`PATH`中。接着，进入源码文件夹运行以下指令：

```shell
./configure --prefix=/opt/riscv 
make -j64 
```

若要安装Linux版本的交叉编译器，选择一个安装路径。例如，如果选则的路径为`opt/riscv`，则需要添加`/opt/riscv/bin`到环境路径`PATH`中。接着，进入源码文件夹运行以下指令：

```shell
./configure --prefix=/opt/riscv
make linux -j64
```

编译时默认的目标架构为RV64GC(64-bit)

#### 3.1.2 基于QEMU的KVM RISCV64

**（1）安装带RISC-V Hypervisor Extension Emulation的QEMU**

首先安装一些必要的工具以及库

**ninja**

```shell
apt-get install ninja-build
```

**pkg-config**

```shell
apt-get install pkg-config
```

**glib-2.56 gthread-2.0**

```shell
apt-get install libglib2.0-dev  binutils-dev libboost-all-dev  libssl-dev libpixman-1-dev 
```

接着就可以安装QEMU了

```shell
git clone https://gitlab.com/qemu-project/qemu.git
cd qemu
git submodule init
git submodule update --recursive
./configure --target-list="riscv64-softmmu"
make -j64
cd ..
```

**（2）交叉编译OpenSBI Firmware**

```shell
git clone https://github.com/riscv/opensbi.git
cd opensbi
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
make PLATFORM=generic -j4
cd ..
```

**（3）交叉编译Host & Guest Linux内核，生成Image**

```shell
git clone https://github.com/kvm-riscv/linux.git
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
mkdir build-riscv64
make -C linux O=`pwd`/build-riscv64 defconfig
make -C linux O=`pwd`/build-riscv64 -j64
```

以上指令将会生成：

`build-riscv64/arch/riscv/boot/Image`：我们的 Host 与 Guest 内核

`build-riscv64/arch/riscv/kvm/kvm.ko`：我们的 KVM RISC-V 模块

**（4）添加 libfdt库到CROSS_COMPILE SYSROOT目录**

在编译KVMTOOL RISC-V的过程中，我们需要用到`libfdt`库。

交叉编译工具链一般不直接提供`libfdt`库，因此，我们需要自行在DTC项目中编译得到`libfdt`库，并将其添加到CROSS_COMPILE SYSROOT目录。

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

**（5）交叉编译KVMTOOL**

```shell
git clone https://git.kernel.org/pub/scm/linux/kernel/git/will/kvmtool.git
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
cd kvmtool
make clean
make lkvm-static -j16
${CROSS_COMPILE}strip lkvm-static
cd ..
```

**（6）交叉编译带KVM RISC-V模块的Host根文件系统、KVMTOOL以及Guest Linux**

首先安装必要的工具

**wget**

```
apt-get install wget
```

**cpio**

```
apt-get install cpio
```

**busybox**

```shell
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-

git clone https://github.com/kvm-riscv/howto.git
wget https://busybox.net/downloads/busybox-1.33.1.tar.bz2
tar -C . -xvf ./busybox-1.33.1.tar.bz2
mv ./busybox-1.33.1 ./busybox-1.33.1-kvm-riscv64
```

```shell
cp -f ./howto/configs/busybox-1.33.1_defconfig busybox-1.33.1-kvm-riscv64/.config
make -C busybox-1.33.1-kvm-riscv64 oldconfig
make -C busybox-1.33.1-kvm-riscv64 install

mkdir -p busybox-1.33.1-kvm-riscv64/_install/etc/init.d
mkdir -p busybox-1.33.1-kvm-riscv64/_install/dev
mkdir -p busybox-1.33.1-kvm-riscv64/_install/proc
mkdir -p busybox-1.33.1-kvm-riscv64/_install/sys
mkdir -p busybox-1.33.1-kvm-riscv64/_install/apps
ln -sf /sbin/init busybox-1.33.1-kvm-riscv64/_install/init
cp -f ./howto/configs/busybox/fstab busybox-1.33.1-kvm-riscv64/_install/etc/fstab
cp -f ./howto/configs/busybox/rcS busybox-1.33.1-kvm-riscv64/_install/etc/init.d/rcS
cp -f ./howto/configs/busybox/motd busybox-1.33.1-kvm-riscv64/_install/etc/motd
cp -f ./kvmtool/lkvm-static busybox-1.33.1-kvm-riscv64/_install/apps
cp -f ./build-riscv64/arch/riscv/boot/Image busybox-1.33.1-kvm-riscv64/_install/apps
cp -f ./build-riscv64/arch/riscv/kvm/kvm.ko busybox-1.33.1-kvm-riscv64/_install/apps
cd busybox-1.33.1-kvm-riscv64/_install; find ./ | cpio -o -H newc > ../../rootfs_kvm_riscv64.img; cd -
```

上述指令将会生成`rootfs_kvm_riscv64.img`，我们将其作为带KVMTOOL的Host RootFS以及Guest Linux

**（7）在QEMU上运行RISC-V KVM**

在QEMU上运行带Host RootFS的Host Linux

```shell
./qemu/build/riscv64-softmmu/qemu-system-riscv64  -M virt -m 512M -nographic -bios opensbi/build/platform/generic/firmware/fw_jump.bin -kernel ./build-riscv64/arch/riscv/boot/Image -initrd ./rootfs_kvm_riscv64.img -append "root=/dev/ram rw console=ttyS0 earlycon=sbi"
```

安装KVM RISC-V模块

```shell
insmod apps/kvm.ko
```

安装RISC-V KVM模块后，使用KVMTOOL在Host Linux中运行Guest OS

```shell
./apps/lkvm-static run -m 128 -c2 --console serial -p "console=ttyS0 earlycon=uart8250,mmio,0x3f8" -k ./apps/Image --debug
```

### 3.2 在RISC-V的stage-2中实现16K粒度的页表项格式

MODE 字段的取值如下图，为此我们尝试将 12 和 13 分别设置为 16kb 的三级页表和16kb的四级页表对应的 mmu 方式，分别命名为Sv47 和 Sv58。

```c
                                                 RV 64
                     ---------------------------------------------------------------
                    |  Value  |   Name    |              Description                |
                    |---------------------------------------------------------------|
                    |    0    | Bare      | No translation or protection            |
                    |  1 - 7  | ---       | Reserved for standard use               |
                    |    8    | Sv39(4kb) | Page-based 39 bit virtual addressing    | 
                    |    9    | Sv48(4kb) | Page-based 48 bit virtual addressing    |
                    |    10   | Sv57(4kb) | Page-based 57 bit virtual addressing    |
                    |    11   | Sv64(4kb) | Page-based 64 bit virtual addressing    |
                    |    12   | Sv47(16kb)| Page-based 47 bit virtual addressing    | 
                    |    13   | Sv58(16kb)| Page-based 58 bit virtual addressing    | 
                    | 14 - 15 | ---       | Reserved for standard use               |
                     ---------------------------------------------------------------
```

​	由于物理页设置为了 16kb，page offset 变为了 14 位，为了充分的容纳更多的表项，我们需要增加 VPN 的位数，于是重新设计页表格式，16kb 的一页可以容纳 2048 个表项，所以需要把 VPN 设置为 11 位，根据 3 级页表和 4 级页表，得到了如下页表项格式。

16K粒度页表项格式设计如下：

<div align=center><img src="https://s2.loli.net/2022/05/12/wAvUdjEgR3xmNl5.jpg" alt="sv58" width = 60% height = 60% /></div>

<div align=center><img src="https://s2.loli.net/2022/05/12/QKEYvOnq1emhJFc.jpg" alt="sv58" width = 60% height = 60% /></div>



#### two stage 页表查询过程

two-stage页表查询需要进行两次地址翻译，第一次（stage 1）是将`GVA`翻译成`GPA`;第二次（stage 2）是将`GPA`再翻译成`HPA`。

在第一次地址翻译过程中，通过`vsatp`寄存器访问得到stage1页表`pgd`的首地址，之后根据每一级的`VPN`进行索引查找，直到最后一级查出`PPN`并与`page offset`进行拼接，得到`GPA`。第二次地址翻译类似于第一次翻译，不过是通过`hgatp`寄存器访问得到stage2页表`pgd`的首地址。

<div align=center><img src="https://s2.loli.net/2022/05/13/4WuzOBxnsAvyeQq.jpg" alt="stage2-16k" width = 70% height = 70% /></div>



#### 虚拟空间布局

<div align=center><img src="https://s2.loli.net/2022/05/12/dlJfLgz94eHWqAF.png" alt="vm layout" width = 70% height = 70% /></div>

### 3.3 在RISC-V的stage-2中实现哈希页表

<div align=center><img src="https://s2.loli.net/2022/05/13/nAL5dl1f49ykDpZ.jpg" alt="pte" width = 70% height = 70% /></div>

哈希页表中存储了VPN到PPN的映射信息。具体来说，其将VPN通过哈希函数，降维映射到位数更少的页表项索引上，而页表项索引中，直接存储了该页的PPN，而非下一级页表的地址。因此，在不引发缺页异常的前提下，只需一次内存访问，便可以获得对应的PPN，而不需要像基数页表那样，逐级向下查找。与此同时，哈希页表项的`tag`位负责识别带访问的页是否与页表项中的页吻合。

《Hash, Don’t Cache (the Page Table)》一文中提出了三种哈希页表的优化方法，使得哈希页表在性能上超过带TLB的多级页表成为了可能。（1）采用开放寻址（open addressing）的哈希冲突解决策略。文中认为，链地址法解决哈希冲突，增加了哈希表的空间开销。因此，采用开放寻址。（2）采用页表项簇（PTE clustering）。将四个虚拟地址相邻的页表入口信息（PTE）存入一个哈希页表项，增加单个哈希表项的地址空间表达能力。（3）采用页表项紧致（PTE compaction）通过舍去PTE的高位保留位，减小PTE的大小，使得一个哈希页表项能存放更多的PTE，在哈希表项大小不变的情况下进一步增强哈希表的地址信息装载密度。

本项目需要设计实现stage-2哈希页表，即GPA->HPA的过程。因此，基于上文中的理论，我们设计了存储GPA->HPA映射信息的哈希页表。

<div align=center><img src="https://s2.loli.net/2022/05/12/W4H2zqvMoZsOPkL.jpg" alt="stage2-16k" width = 70% height = 70% /></div>

哈希表项结构方面，哈希表项大小为64bytes。构成如下：Valid(1byte)+保留位(1Byte)+Tag(6Bytes)+8PTE(8*7=56bytes)。Valid字节用于检测当前表项是否有效。tag位由block_number构成，用于检查是否为同一个页。8个PTE只占56bytes是因为我们对PTE进行了紧致。在我们设计的分页方案中，PTE的51-0位是有效位，63-52位是保留位。因此，我们舍去63-56位，将原本8bytes的PTE紧致成7bytes；8个紧致后的PTE存放在表项的55-0位，共计56bytes。

查询过程方面，对于一个GPA，首先进行stage-1的页索引流程，以VPN作为表项索引，从vsatp存储的根页表开始，逐级查找PTE，直至获得GPA的PPN部分，配合offset获得完整的GPA地址。接着根据GPA进行stage-2的页索引流程，以GPA的PPN作为表项索引，先从hgsatp找到对应的表项，接着，检查Valid位并比对block_num与tag位，检查是否为同一个页。若不是，则引发缺页失效。最后，根据block_offset在8个PTE中找到对应的PTE，并通过PTE查出HPA的PPN部分，结合page_offset生成最终的HPA。

在效率方面，《Hash, Don’t Cache (the Page Table)》一文指出，经过优化的哈希页表相比于带有PWC的x86-64基数页表，减少了测试集1%-27%的运行时间。

## 四、测试与对比

我们在`stream`测试集上进行了测试，对比了在Host上的使用16kb页表大小与使用原有4kb页表大小的性能，以及在启用`kvm`使能后，在Guest上的使用hash页表与使用原有三级页表映射的性能。

### host-16k-hash

```bash
/apps # ./stream_c.exe
-------------------------------------------------------------
STREAM version $Revision: 5.10 $
-------------------------------------------------------------
This system uses 8 bytes per array element.
-------------------------------------------------------------
Array size = 10000000 (elements), Offset = 0 (elements)
Memory per array = 76.3 MiB (= 0.1 GiB).
Total memory required = 228.9 MiB (= 0.2 GiB).
Each kernel will be executed 10 times.
 The *best* time for each kernel (excluding the first iteration)
 will be used to compute the reported bandwidth.
-------------------------------------------------------------
Number of Threads requested = 1
Number of Threads counted = 1
-------------------------------------------------------------
Your clock granularity/precision appears to be 2 microseconds.
Each test below will take on the order of 187141 microseconds.
   (= 93570 clock ticks)
Increase the size of the arrays if this shows that
you are not getting at least 20 clock ticks per test.
-------------------------------------------------------------
WARNING -- The above is only a rough guideline.
For best results, please be sure you know the
precision of your system timer.
-------------------------------------------------------------
Function    Best Rate MB/s  Avg time     Min time     Max time
Copy:            1833.0     0.087840     0.087290     0.088834
Scale:            860.3     0.192468     0.185988     0.226276
Add:             1107.3     0.217874     0.216739     0.225400
Triad:            939.3     0.258147     0.255508     0.275860
-------------------------------------------------------------[   22.601770] random: fast init done

Solution Validates: avg error less than 1.000000e-13 on all three arrays
-------------------------------------------------------------
```

### guest-16k-hash

```bash
-------------------------------------------------------------
STREAM version $Revision: 5.10 $
-------------------------------------------------------------
This system uses 8 bytes per array element.
-------------------------------------------------------------
Array size = 10000000 (elements), Offset = 0 (elements)
Memory per array = 76.3 MiB (= 0.1 GiB).
Total memory required = 228.9 MiB (= 0.2 GiB).
Each kernel will be executed 10 times.
 The *best* time for each kernel (excluding the first iteration)
 will be used to compute the reported bandwidth.
-------------------------------------------------------------
Number of Threads requested = 1
Number of Threads counted = 1
-------------------------------------------------------------
Your clock granularity/precision appears to be 2 microseconds.
Each test below will take on the order of 262511 microseconds.
   (= 131255 clock ticks)
Increase the size of the arrays if this shows that
you are not getting at least 20 clock ticks per test.
-------------------------------------------------------------
WARNING -- The above is only a rough guideline.
For best results, please be sure you know the
precision of your system timer.
-------------------------------------------------------------
Function    Best Rate MB/s  Avg time     Min time     Max time
Copy:            1364.9     0.121861     0.117227     0.146466
Scale:            645.2     0.250996     0.247974     0.261212
Add:              828.8     0.294635     0.289580     0.311800
Triad:            699.8     0.359421     0.342947     0.478321
-------------------------------------------------------------
Solution Validates: avg error less than 1.000000e-13 on all three arrays
-------------------------------------------------------------
```

### host-4k

```bash
-------------------------------------------------------------
STREAM version $Revision: 5.10 $
-------------------------------------------------------------
This system uses 8 bytes per array element.
-------------------------------------------------------------
Array size = 10000000 (elements), Offset = 0 (elements)
Memory per array = 76.3 MiB (= 0.1 GiB).
Total memory required = 228.9 MiB (= 0.2 GiB).
Each kernel will be executed 10 times.
 The *best* time for each kernel (excluding the first iteration)
 will be used to compute the reported bandwidth.
-------------------------------------------------------------
Number of Threads requested = 1
Number of Threads counted = 1
-------------------------------------------------------------
Your clock granularity/precision appears to be 2 microseconds.
Each test below will take on the order of 210880 microseconds.
   (= 105440 clock ticks)
Increase the size of the arrays if this shows that
you are not getting at least 20 clock ticks per test.
-------------------------------------------------------------
WARNING -- The above is only a rough guideline.
For best results, please be sure you know the
precision of your system timer.
-------------------------------------------------------------
Function    Best Rate MB/s  Avg time     Min time     Max time
Copy:            1326.4     0.121248     0.120624     0.122517
Scale:            703.3     0.231843     0.227493     0.246709
Add:              854.4     0.287438     0.280907     0.333396
Triad:            770.8     0.313557     0.311359     0.324700
-------------------------------------------------------------
Solution Validates: avg error less than 1.000000e-13 on all three arrays
-------------------------------------------------------------
```

### guest-4k

```bash
-------------------------------------------------------------
STREAM version $Revision: 5.10 $
-------------------------------------------------------------
This system uses 8 bytes per array element.
-------------------------------------------------------------
Array size = 10000000 (elements), Offset = 0 (elements)
Memory per array = 76.3 MiB (= 0.1 GiB).
Total memory required = 228.9 MiB (= 0.2 GiB).
Each kernel will be executed 10 times.
 The *best* time for each kernel (excluding the first iteration)
 will be used to compute the reported bandwidth.
-------------------------------------------------------------
Number of Threads requested = 1
Number of Threads counted = 1
-------------------------------------------------------------
Your clock granularity/precision appears to be 2 microseconds.
Each test below will take on the order of 313721 microseconds.
   (= 156860 clock ticks)
Increase the size of the arrays if this shows that
you are not getting at least 20 clock ticks per test.
-------------------------------------------------------------
WARNING -- The above is only a rough guideline.
For best results, please be sure you know the
precision of your system timer.
-------------------------------------------------------------
Function    Best Rate MB/s  Avg time     Min time     Max time
Copy:             640.3     0.251023     0.249885     0.253838
Scale:            419.9     0.383085     0.381044     0.388234
Add:              476.1     0.509056     0.504084     0.538106
Triad:            440.2     0.550963     0.545153     0.586988
-------------------------------------------------------------
Solution Validates: avg error less than 1.000000e-13 on all three arrays
-------------------------------------------------------------
```

<div align=center><img src="https://s2.loli.net/2022/05/12/bdh9Ikptz1i86gu.png" alt="Guest" width = 50% height = 50% /></div>

<div align=center><img src="https://s2.loli.net/2022/05/12/MYghpAPsboaS1ew.png" alt="Host" width = 50% height = 50% /></div>

## 五、关键代码及注释

### 4.1 在RISC-V的stage-2中实现16K粒度的页表项格式

#### 4.1.1 修改宏定义

按照我们的`Sv58`页表格式，我们首先需要修改`PAGE_SHIFT`, `PGDIR_SHIFT_L4`, `PGDIR_SHIFT_L3`, `PUD_SHIFT`, `PMD_SHIFT`宏的定义。

```c
-- linux/arch/riscv/include/asm/page.h

# define PAGE_SHIFT	(14)
```

```c
-- linux/arch/riscv/include/asm/pgtable-64.h

#define PGDIR_SHIFT_L3  36
#define PGDIR_SHIFT_L4  47
#define PUD_SHIFT       36
#define PMD_SHIFT       25
```

#### 4.1.2 relocate

当我们修改页面大小为16KB时，原有的一个`PMD`映射：虚拟地址`0xffffffff80000000`映射到`0x80200000`不再成立。

所以我们修改以下内容，使得`relocate`依然能够正常运行。

```c
-- linux/arch/riscv/include/asm/pgtable.h

#define KERNEL_LINK_ADDR	(ADDRESS_SPACE_END - SZ_2G + 1 + 0x200000)
```



```asm
linux/arch/riscv/kernel/head.S

relocate:
	/* Relocate return address */
	la a1, kernel_map
	XIP_FIXUP_OFFSET a1
	REG_L a1, KERNEL_MAP_VIRT_ADDR(a1)	# a1为虚拟地址,需要映射到80200000
	li t1,0x200000
	add a1,a1,t1
	la a2, _start
	sub a1, a1, a2
	add ra, ra, a1
```



```c
-- linux/arch/riscv/mm/init.c

kernel_map.virt_addr = KERNEL_LINK_ADDR - 0x200000;
kernel_map.phys_addr = (uintptr_t)(&_start) - 0x200000;
kernel_map.va_pa_offset = PAGE_OFFSET - (kernel_map.phys_addr + 0x200000);
```



#### 4.1.3 fixmap

在进行`fixmap`映射时，注意到程序要求`fixmap`的起始地址能整除`PMD_SIZE`，为了满足这一要求，我们需要重新设计虚拟内核空间布局。因此，这里我们通过修改`PAGE_OFFSET`的值来调整虚拟内核空间布局。



### 4.2 在RISC-V的stage-2中实现哈希页表

#### 哈希页表的建立

> 在RISC-V Hypervisor的stage-2缺页流程中，实现哈希页表建立过程。

##### 建立页表的预置要求

修改两个工具函数：

* `my_set_pte`修改自`stage2_set_pte`，目的是为了将value值填入`pte`表项中。

```c
void my_set_pte(pte_t * ptep, unsigned long value){
    //将ptep的前7个bytes置为value的值
    unsigned char* charValue = (unsigned char*)&value;
    unsigned char* charPte = (unsigned char*)ptep;
    int i=0;
    for(i=0;i<7;i++){
        charPte[i] = charValue[i];
    }
}
```

* `my_pte_val`修改自`pte_val`，目的是为了获取`pte`表项的值。

```c
unsigned long my_pte_val(pte_t pte){
    //取出pte前7个bytes的值
    unsigned long  tmp = 0;
    unsigned char* charPte = (unsigned char*)&pte;
    unsigned char* charValue = (unsigned char*)&tmp;
    int i=0;
    for(i=0;i<7;i++){
        charValue[i] = charPte[i];
    }
    return tmp;
}
```

##### 实现缺页填表操作

实现缺页填写页表操作：实现`hash`函数对于`addr`的映射以及开放寻址。

```c 
static int stage2_set_pte(struct kvm *kvm, u32 level,
                          struct kvm_mmu_memory_cache *pcache, gpa_t addr,
                          const pte_t *new_pte)
{
    //获取PGD的起始地址
    unsigned char *tmpPgd = (unsigned char *)(kvm->arch.pgd);
    //获取哈希的idx和组号
    unsigned long blockNum = (unsigned long)addr >> 17;
    unsigned long hashIdx = blockNum & 0xfff; //取后12位作为idx
    unsigned long blockOff = (unsigned long)addr << 47 >> 61;
    //获取该行的tag，需要进行比对是否一致
    unsigned char *curLine = tmpPgd + (hashIdx * 64);

    //前8位(再去掉最开始两个)为tag位
    unsigned long tag, valid;
    unsigned long i = 0, j = 0;

    //startTable
    unsigned char *startTable;
    //PTE开始的地方
    unsigned char *startPTE = (unsigned char *)&(new_pte->pte);
    while (1) {
        tag = *((unsigned long *)curLine);
        startTable = curLine + blockOff * 7 + 8;
        valid = tag >> 56;
        if (valid) {
            if ((tag & 0x0000ffffffffffff) == blockNum) {
                //write PTE
                my_set_pte((pte_t *)startTable,startPTE);
                break;
            } else {
                //跳到下一行
                curLine += 64;
            }
        } else {
            //write PTE
            my_set_pte((pte_t *)startTable,startPTE);
            //write TAG
            *((unsigned long *)curLine) =
                0x0100000000000000 | blockNum;
            break;
        }
    }
    return 0;
}
```

##### 实现建表相关函数

* `stage2_op_pte`是负责初始化页表项的函数，需要将其修改为支持哈希页表版本。

```c
static void stage2_op_pte(struct kvm *kvm, gpa_t addr, pte_t *ptep,
                          u32 ptep_level, enum stage2_op op)
{
    int i, ret;
    pte_t *next_ptep;
    u32 next_ptep_level;
    unsigned long next_page_size, page_size;

    page_size = PAGE_SIZE;

    BUG_ON(addr & (page_size - 1));

    //判断这个pte为0
    if (!my_pte_val(*ptep))
        return;

    if (op == STAGE2_OP_CLEAR)
        my_set_pte(ptep, 0);//定义函数:
    else if (op == STAGE2_OP_WP)
        my_set_pte(ptep, my_pte_val(*ptep) & ~_PAGE_WRITE);
}
```



* `stage2_get_leaf_entry`是根据获取`addr`对应页表项的函数，在多级页表中该函数会迭代查找，直到找到叶节点（存储最终的物理地址）。

```c
static bool stage2_get_leaf_entry(struct kvm *kvm, gpa_t addr, pte_t **ptepp,
                                  u32 *ptep_level)
{
    //addr ---hash---> 找到对应的位置
    //获取PGD的起始地址
    unsigned char *tmpPgd = (unsigned char *)(kvm->arch.pgd);
    //获取哈希的idx和组号
    unsigned long blockNum = (unsigned long)addr >> 17;
    unsigned long hashIdx = blockNum & 0xff; //取后8位作为idx
    unsigned long blockOff = (unsigned long)addr << 47 >> 61;
    //获取该行的tag，需要进行比对是否一致
    unsigned char *curLine = tmpPgd + (hashIdx * 64);

    //前8位(再去掉最开始两个)为tag位
    unsigned long tag, valid;
    unsigned long i = 0, j = 0;

    //startTable
    unsigned char *startTable;

    while (1) {
        tag = *((unsigned long *)curLine);
        startTable = curLine + blockOff * 7 + 8;
        valid = tag >> 56;
        if (valid) {
            if ((tag & 0x0000ffffffffffff) == blockNum) {
                //找到正确的位置
                *ptep_level = 1;
                *ptepp = (pte_t *)startTable;
                break;
            } else {
                //跳到下一行
                curLine += 64;
            }
        } else {
            return false;
        }
    }
    return true;
}
```

#### 哈希页表的查询



## 六、遇到的问题及解决方案

### 5.1 基本的环境搭建和熟悉



### 5.2 在RISC-V的stage-2中实现16K粒度的页表项格式



### 5.3 在RISC-V的stage-2中实现哈希页表



