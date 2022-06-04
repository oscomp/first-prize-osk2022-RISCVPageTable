# Progress of the record

### 1st Week(2022-3 -15 ~ 2022-3-21)

>本周进度：
>
>1. [和导师确认选题](https://github.com/oscomp/proj121-page-table-using-hashtable)
>2. 联系赛题的出题老师
>3. 比赛报名
>4. 搜集和阅读相关资料

### 2nd Week(2022-3-22 ~ 2022-3-28)

>本周进度：(完成题目1)
>
>1. 安装交叉编译工具
>2. 安装 QEMU 
>3. 下载 kernel 5.17源代码
>4. 在 QEMU 上成功运行带有RISC-V Hypervisor 的 Host OS
>5. 设计完成一个简易的基于 RISC-V 架构的 Test OS
>6. 在 QEMU 拉起运行在RISC-V Hypervisor 之上的 Test OS
>7. 在 QEMU 拉起运行在RISC-V Hypervisor 之上的 kernel 5.17 版本的 Guest OS

### 3rd Week(2022-3-29 ~ 2022-4-05)

> 本周进度
>
> 1. 设计 16K 粒度的页表表项格式
> 2. 学习 QEMU 源码，了解其页表寻址的仿真逻辑
> 3. 尝试基于 Sv39 的模式实现 16K 粒度的 Sv47，设计 MMU 
> 4. 修改之前设计的 Test OS 为 16K 粒度
> 5. 设计并实现 QEMU 的 16K 粒度的页表寻址的仿真逻辑
> 6. 利用 Test OS 进行验证

### 4th Week(2022-4-06 ~ 2022-4-12)

> 本周进度
>
> 1. 学习 kernel 5.17 版本的源码的启动逻辑
> 2. 尝试基于 Sv48 的模式实现 16K 粒度的 Sv58 的 MMU，无果
> 3. 修改之前设计的 Test OS 为 Sv58 模式，并验证成功
> 4. 继续学习阅读 QEMU 和 kernel 5.17 的源码

### 5th Week(2022-4-13 ~ 2022-4-19)

> 本周进度
>
> 1. 设计 16K 粒度的 OS 的虚拟空间布局
> 2. 修改对齐方式，并对每段空间的权限作确认和调整
> 3. 在 QEMU 上成功运行带有RISC-V Hypervisor 的 16K 粒度的 Host OS
> 4. 学习 two stage 地址翻译的原理和相关过程
> 5. 阅读学习 KVM 和 KVM-tools 的源码

### 6th Week(2022-4-10 ~ 2022-4-26)

>本周进度（完成第二题）
>
>1. 根据 5.17 版本 Kernel 的 KVM 模块 实现 16K 粒度的带有RISC-V Hypervisor Host OS
>2. 修改 KVM-tools的代码，使其可以适应 16K 粒度的 Guest OS 和 Host OS
>3. 成功在 QEMU 拉起运行在RISC-V Hypervisor 之上的 kernel 5.17 版本的 16K粒度的 Guest OS
>4. 阅读 Hash页表的相关论文

### 7th Week（2022-4-27 ~ 2022-5-3）

> 本周进度（初步完成第三题）
>
> 1. 设计 Hash 页表格式
> 2. 在 RISC-V Hypervior 的 stage-2 缺页流程中，实现哈希页表建立过程
> 3. 在 QEMU，在 stage-2 的 MMU中实现哈希页表寻址的仿真逻辑
> 4. 在RISC-V Hypervisor 和 RISC-V 仿真器中采用哈希页表作为 stage-2 页表，支持 RISC-V Guest OS 启动
> 5. 和导师商议将 16K 和 Hash 结合
> 6. 设计 16K 的 HASH 页表格式
> 7. 16K粒度下，实现RISC-V Hypervisor 和 RISC-V 仿真器中采用哈希页表作为 stage-2 页表，支持 RISC-V Guest OS 启动

### 8th Week(2022-5-3 ~ 2022-5-9)

>本周进度 （完成第三题）
>
>1. 使用 close addressing 进行 Hash
>2. 使用 open addressing 进行 Hash
>3. 在 hash 页表中加入了 cluster 技术
>4. 在 hash 页表中加入了 compact 技术
>5. 对以上方法进行测试和对比组合得出当前效果最好的哈希页表设计

### 9th Week(2022-5-10 ~ 2022-5-15)

>本周进度
>
>1. 整理之前的记录和代码
>2. 撰写开发文档初稿，将相关资料从github迁移到gitlab上
>3. 准备中期验收

### 10th Week(2022-5-16 ~ 2022-5-22)

>本周进度
>
>1. 整理已有的成果
>2. 撰写开发文档初稿
>3. 在STREAM、MBW等benchmark下运行系统，并进行测试
>4. 分析数据结果并总结

### 11th Week(2022-5-23 ~ 2022-5-29)

>本周进度
>
>1. 修改开发文档初稿
>2. 在更多测试集上进行测试
>3. 针对异常测试结果，调整4KB-hash的索引策略
>4. 增加访存次数的统计作为实验结果

### 12th Week(2022-5-29 ~ 2022-6-4)

>本周进度
>
>1. 在导师指导下修改文档，完成终稿
>2. 整理现有的数据和代码
>3. 将相关资料从github迁移到gitlab上
>4. 为项目撰写配置安装文档
