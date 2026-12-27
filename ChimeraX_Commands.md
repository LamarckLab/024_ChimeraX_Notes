<p align="left">
  <a href="./README.md">首页</a>
</p>
<p align="right">
  <a href="./docs_EN/ChimeraX_Commands_EN.md">English</a> | <strong>中文</strong>
</p>

## Lamarck &nbsp; &nbsp; &nbsp; 2025-08-26
#### 该文档用于记录 ChimeraX 命令行的常用指令
---

## 基础命令

> **01 查看 ChimeraX 的工作目录**
```bash
pwd
```

> **02 打开工作目录中的某个 pdb 文件**
```bash
open asu.pdb
```

> **03 关闭某个结构文件**
```bash
close #1     # 关闭单个文件
close all    # 关闭全部文件
```

> **04 导出选中的结构**
```bash
save lamarck.pdb selectedOnly true
```

> **05 把结构导出为 png 并设置透明背景**
```bash
save lamarck.png transparentBackground true
```

> **06 选中某条链的残基**
```bash
select #1/A:100-200        # 选中连续的残基
select #1/A:100,150,200    # 选中离散的残基
select ~sel                # 反选残基
```

> **07 按链拆分某个模型**
```bash
split #1
```

> **08 删除某个氨基酸，从而实现链的断开**
```bash
delete #1/C:72            # 删除单个残基
delete #1/C:72-78         # 删除连续残基
delete #1/C:72,75,78      # 删除离散残基
```

> **09 调整透明度**

`target` 指定透明度作用在什么上；百分比 0 = 不透明，100 = 完全看不见
```bash
transparency sel 60 target ac       # a = atom、c = cartoon，表示两种的透明度都修改
transparency solvent 80 target a    # 调整水分子的透明度
```

> **10 显示结构里的结晶水**

`solvent` 是 ChimeraX 的内置关键词，等价于 `:HOH`
```bash
show solvent atoms             # 显示全部结晶水
hide solvent atoms             # 隐藏结晶水
delete solvent                 # 直接删掉结晶水
```

> **11 选中结构里的离子**

```bash
select :CL                    # 按残基名选，只要游离的氯离子
select :ZN                    # 锌离子
select :NA,K,MG               # 一次选多种，逗号隔开
```

## 进阶命令

> **01 寻找邻近的残基**
```bash
select zone #1/C:260-268 5    # 选中距离目标片段 5 Å 以内的残基
```

> **02 把 model1 和 model2 叠在一起（看结构上的突变 / 差异，log 会自动给出 RMSD）**

`mm` 是 `matchmaker` 的简写
```bash
mm #3 to #1
```

叠合时若要手动指定链的对应关系：默认的 `pairing bb` 只会自动挑打分最高的一对链，多链复合物需要用 `pairing ss` 显式指定链对
```bash
mm #2/B,C to #1/A,B pairing ss    # #2/B 对 #1/A，#2/C 对 #1/B，两对链一起拟合
mm #2/B,C to #1/A,B pair ss bring #3    # 让 #3 跟着 #2 一起移动
```
两边链的数量必须相等，按书写顺序一一对应；叠合后整个 `#2` 模型刚体移动，指定的链只决定哪些残基参与拟合

> **03 同时打开几十个结构时，自动轮播**

`perframe` 让它自动轮播，`$1` 被 `range` 里的数字依次替换
```bash
perframe "hide models; show #$1 models" range 1,24 interval 120   # 共 24 个模型，每 120 帧换一个
perframe stop                                                     # 停止轮播
```

> **04 只看感兴趣区域的结晶水**

`:<` 按距离圈选残基，水太多时先整体隐藏再按需显示
```bash
hide solvent atoms
show (solvent & ligand :<4) atoms             # 配体 4 Å 以内的水
show (solvent & /A :<4 & /B :<4) atoms        # A/B 链界面上的桥接水
hbonds ligand restrict solvent reveal true    # 配体与水的氢键，reveal 自动显示涉及的水
```

##### [ChimeraX 官方文档](https://www.cgl.ucsf.edu/chimerax/docs/user/index.html)
