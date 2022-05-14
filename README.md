<div align=center><img src="images/logo.png" alt="logo" width = 70% height = 70% /></div>

# 队伍基本信息

我们队“金角银角与钝角”来自**浙江大学**，基本情况如下：

|           | 姓名   | 单位                           | 联系方式 | 
| --------- | ------ | ------------------------------ |---------|
| 小组成员1 | 周宇鑫 | 浙江大学竺可桢学院             | 3190105155@zju.edu.cn|
| 小组成员2 | 李政   | 浙江大学竺可桢学院             |3190105300@zju.edu.cn|
| 小组成员3 | 赵晨希 | 浙江大学竺可桢学院             |3190102973@zju.edu.cn|
| 指导老师  | 寿黎但 | 浙江大学数据库和数据智能实验室 | |

我们选择的赛题为：**Proj121-Page table using hash table**

# 文档信息

* 初赛说明文档：[哈希页表实现虚拟机stage-2页表说明文档](哈希页表实现虚拟机stage-2页表说明文档.pdf)
* 阶段性技术报告: [proj121-阶段性技术报告](Record/阶段性技术报告.md)

# 赛题完成情况

我们目前完成的内容如下：

- [x] 第一题：基本的环境搭建和熟悉
- [x] 第二题：在RISC-V的stage-2中实现16K粒度的页表项格式
- [x] 第三题：在RISC-V的stage-2中实现哈希页表

详细情况见：[赛题完成情况详细说明](Record/Schedule.md)

在完成所有的实验要求的基础上，我们和赛题导师进行了沟通，将16K和哈希两种技术结合，性能测试结果如下：

<div align=center><img src="https://s2.loli.net/2022/05/12/bdh9Ikptz1i86gu.png" alt="Guest" width = 50% height = 50% /></div>

<div align=center><img src="https://s2.loli.net/2022/05/12/MYghpAPsboaS1ew.png" alt="Host" width = 50% height = 50% /></div>

# 后续工作

- [ ] 将16K解耦，使用户可通过Config文件设置页表粒度大小。
- [ ] 将hash解耦，可以通过Config文件设置选择页表寻址逻辑。
- [ ] 寻找更多测试集，为赛题成果进行更多测试。
- [ ] 在`TestOS`上尝试进行二级hash page walk并测试。

# 目录索引

* code：存放了改进后的linux源码，用于测试的`test_OS`以及修改的`RISC-V`仿真器。
* images：存放了此README文件引用的图片。
* Record：存放了时间进度安排文件以及**阶段性技术报告**。
* reference: 存放了该项目的参考文献。
* 哈希页表实现虚拟机stage-2页表说明文档
