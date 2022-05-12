# Proj121-Page table using hash table

>  使用哈希页表实现虚拟机的stage-2页表

## 一、问题重述

RISC-V指令集以其开源运作模式，获得世界各地研究人员和开发人员的青睐。随着RISC-V社区的发展，以及开源工作的不断努力，目前RISC-V指令已经正式支持虚拟化功能，即H-extension。当前，能够运行虚拟化软件的仿真器以及操作系统都在社区可公开使用。本项目将在RISC-V仿真平台（RISC-V QEMU）上运行RISC-V虚拟机，并以此作为开发环境。

影响访存性能的因素较多，从页表的角度来看，细粒度页会增加单位内存的TLB条目数量，导致TLB换入换出开销较大。现有的RISC-V只实现了4K页粒度，对内存需求较大的应用不友好。因此，在RISC-V的仿真器和Hypervisor中实现16K粒度的页表，可以降低TLB压力，提升TLB命中率以提升访存性能。此外，除了提升页粒度，还可以通过减少寻址开销，例如使用哈希索引提升访存性能。

因此，我们最终目标为在RISC-V的仿真器和Hypervisor中实现哈希页表，提升地址翻译的效率。

## 二、设计思路

### 2.1 基本的环境搭建和熟悉

- 用RISC-V仿真平台（`QEMU`）运行带有RISC-V Hypervisor的Host OS

- 用`KVMTOOLS`运行在RISC-V Hypervisor之上的Guest OS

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

通过查阅官网文档与`stackoverflow`等平台

### 3.2 在RISC-V的stage-2中实现16K粒度的页表项格式

16K粒度页表项格式设计如下：

<img src="https://s2.loli.net/2022/05/12/wAvUdjEgR3xmNl5.jpg" alt="sv47" style="zoom: 33%;" />



![sv58](https://s2.loli.net/2022/05/12/QKEYvOnq1emhJFc.jpg)



#### 页表查询

<img src="https://s2.loli.net/2022/05/12/HMToxXBwUDKaA3t.jpg" alt="stage2-16k" style="zoom: 25%;" />



### 3.3 在RISC-V的stage-2中实现哈希页表

<img src="https://s2.loli.net/2022/05/12/W4H2zqvMoZsOPkL.jpg" alt="stage2-hash" style="zoom:25%;" />



## 四、关键代码及注释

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



## 五、遇到的问题及解决方案

### 5.1 基本的环境搭建和熟悉



### 5.2 在RISC-V的stage-2中实现16K粒度的页表项格式



### 5.3 在RISC-V的stage-2中实现哈希页表



## 六、测试与对比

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

<img src="https://s2.loli.net/2022/05/12/bdh9Ikptz1i86gu.png" alt="Guest" style="zoom:40%;" />

<img src="https://s2.loli.net/2022/05/12/MYghpAPsboaS1ew.png" alt="Host" style="zoom:40%;" />
