<div align=center><img src="images/logo.png" alt="logo" width = 70% height = 70% /></div>

# Proj121-Page table using hash table

## 队伍基本信息

队名：“金角银角与钝角”来自**浙江大学**，基本情况如下：

|           | 姓名   | 单位                           | 联系方式 | 
| --------- | ------ | ------------------------------ |---------|
| 小组成员1 | 周宇鑫（本科） | 浙江大学竺可桢学院             | 3190105155@zju.edu.cn|
| 小组成员2 | 李政  （本科）   | 浙江大学竺可桢学院             |3190105300@zju.edu.cn|
| 小组成员3 | 赵晨希（本科） | 浙江大学竺可桢学院             |3190102973@zju.edu.cn|
| 指导教师  | 寿黎但（教授） | 浙江大学数据库和数据智能实验室 | |
| 赛题导师  | 高金皓         | 华为技术有限公司|gaojinhao@huawei.com|
| 赛题导师  | 万波           | 华为技术有限公司||


我们选择的赛题为：[Proj121-Page table using hash table](https://github.com/oscomp/proj121-page-table-using-hashtable)


## 一、前期调研情况

RISC-V指令集以其开源运作模式，获得世界各地研究人员和开发人员的青睐。随着RISC-V社区的发展，以及开源工作的不断努力，目前RISC-V指令已经正式支持虚拟化功能，即H-extension。当前，能够运行虚拟化软件的仿真器以及操作系统都在社区可公开使用。

通过虚拟化相关的项目，可以深入理解软件和硬件在操作系统领域的工作原理。在虚拟化领域，内存，中断，IO，调度是几大研究方向。我们聚焦在内存方向，采用哈希页表实现虚拟机的stage-2页表。

该项目通过优化stage-2页表的页粒度和页表机制来降低TLB压力，提升访存性能，间接地降低进程切换开销。

## 二、与导师的沟通情况

目前与项目导师已建立了微信群，并对于题目有了深入的探讨，从环境的配置熟悉到最终测试都进行了充足的交流。

## 三、当前开发状态

- [x] 第一题：基本的环境搭建和熟悉
- [x] 第二题：在RISC-V的stage-2中实现了16K粒度的页表项格式
- [x] 第三题：在RISC-V的stage-2中实现了哈希页表
- [x] 额外完成：对哈希页表进行紧致、聚簇等优化
- [x] 额外完成：将16KB粒度页面与哈希页表结合，进一步对性能进行优化
- [x] 额外完成：完整的综合性能测试和分析
- [x] 额外完成：项目的编译安装和运行的操作手册
 
详细开发情况见：[赛题完成情况详细说明](Schedule.md)


## 四、测评结果

* **Guest OS 测评结果**
1. 运行时间
<div align=center><img src="images/guest-1M.png" alt="logo" width = 60% height = 60% /></div>
2. 访存次数
<div align=center><img src="images/stream-16k.png" alt="logo" width = 60% height = 60% /></div>

* **Host OS 测评结果**
<div align=center><img src="images/host-1M.png" alt="logo" width = 60% height = 60% /></div>

详细测试情况见：[哈希页表实现虚拟机stage-2页表技术文档](proj121开发文档.pdf)

## 五、当前碰到的困难


* 测试手段较少,目前只在`stream`测试集上进行了性能测试。

* 实现哈希页表的二级page walk。

    由于kernel 5.17版本上内部耦合过多，我们需要实现一个Test OS，并在该Test OS上进行探索与实现。

诚邀各位老师给出指导和建议。

# 文档信息

* 技术文档：[哈希页表实现虚拟机stage-2页表技术文档](proj121开发文档.pdf)


详细测试情况请见[技术文档](proj121开发文档.pdf)。

# 后续工作
- [ ] 将16K解耦，使用户可通过Config文件设置页表粒度大小。
- [ ] 将hash解耦，可以通过Config文件设置选择页表寻址逻辑。
- [ ] 进行更多云计算场景相关的测试，对项目性能进行更为详细地测验与分析。
- [ ] 设计二维或更高为hash page walk并测试。
- [ ] 探索更大粒度分页或者非分页的方式进行优化

# 目录索引

* code：     存放了改进后的linux源码，用于测试的`test_OS`以及修改的`RISC-V`仿真器。
* images：   存放了此README文件引用的图片。
* Record：   存放了时间进度安排文件。
* reference: 存放了该项目的参考文献。
* howto:     操作手册(如何启动Host OS 与 Guest OS)
* proj121开发文档
