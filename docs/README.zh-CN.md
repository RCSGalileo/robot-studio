# Robot Studio · 跨平台机器人仿真与工位验证

[English](../README.md) · [技术架构](architecture.md) · [验证数据](validation.md) · [开发历程与计划](roadmap.md)

![M0.9 · MuJoCo 4.0.1 · C++17 · Qt 6](../assets/badges/stack.svg)
![桌面平台 · Linux · Windows · macOS](../assets/badges/targets.svg)

双臂机器人从 A 工位取板，能否在狭窄通道内转身，再到 B 工位放下？应用工程师可以在 Robot Studio 中搭建现场、拖动双臂、编排底盘路径，逐步检查哪里会发生干涉。整个过程可离线完成。

[![机器人持板转向，界面展示两座工位、行驶路径和动作时间轴](../assets/screenshots/transfer.png)](../assets/screenshots/transfer.png)

*画面停在第 5 步转向动作。当前仿真时间 7.50 秒，全流程共 10 步，编排时长 17.80 秒。*

## 一份工程，三个桌面平台

三个平台共享 C++ 工作台、Qt 界面与 `.rproj` 工程格式。工程可包含已解析的网格、工位布局、示教点、底盘路点和时间轴。日常编辑与回放无需云端服务或真机控制器。

| 目标平台 | M0.9 进展 | 验证范围 |
| --- | --- | --- |
| **Linux** · x86-64 | 原生运行 | Ubuntu 下 22 项测试全部通过，另测了两倍缩放 |
| **Windows** · 10/11 x64 | 免安装包 | 在 Wine 下完成解压与自检，待 Windows 真机验收 |
| **macOS** · Apple Silicon | 源码移植与本机构建工具 | 已检查 arm64 依赖，待 Mac 原生编译、签名与桌面验收 |

这里公开展示项目进展、技术说明和 Linux 中文界面实拍。仓库不提供应用源码、机器人模型、工程文件或安装包。

## 从导入机器人到验证搬运方案

### 1 · 摆放机器人和工装

导入 URDF 后可检查关节树，逐个试动关节。场景支持参数化工作台、料架和板材，也可以导入 STL 或 OBJ 工装。板材与支撑面建立关联后会随工作台移动。

| [机器人导入与关节试动](../assets/screenshots/joints.png) | [工位布局与板材尺寸](../assets/screenshots/layout.png) |
| --- | --- |
| ![关节树与滑块](../assets/screenshots/joints.png) | ![板材、工作台和料架](../assets/screenshots/layout.png) |

### 2 · 判断双手能否到达

拖动左右腕部目标，查看逆运动学求解误差和最近间隙。蓝紫色点云分别表示两臂的采样范围。共用网格可帮助选择候选位置，双臂能否同时到达仍需联合求解和碰撞复核。

| [双臂末端示教](../assets/screenshots/targets.png) | [工作空间与最小间隙](../assets/screenshots/workspace.png) |
| --- | --- |
| ![拖动末端目标查看关节值](../assets/screenshots/targets.png) | ![左右臂点云与最近距离](../assets/screenshots/workspace.png) |

### 3 · 编排动作与节拍

在同一条时间轴上组合双臂示教点、虚拟抓放、底盘直行和转向。可以直接指定时长，也可以按各轴速度和加速度上限自动计时。多个动作引用同一示教点时，默认仅修改当前动作，也可选择同步更新。

[![双臂轨迹、底盘路径和动作时间轴](../assets/screenshots/sequence.png)](../assets/screenshots/sequence.png)

### 4 · 定位通道干涉

在通道增加障碍物后，播放到第 6 步的 **10.281 秒**时自动暂停。打开[干涉记录](../assets/screenshots/events.png)，选择第一对物体，可跳到 **11.021 秒**的穿透峰值。橙色采样点标出重叠区域。调整工位后可以回到同一时刻复查。

[![机器人基座与障碍台发生干涉，显示最大穿透与估算体积](../assets/screenshots/peak.png)](../assets/screenshots/peak.png)

## 独立的夹持动力学试验

工作台按运动学规则演示板材跟随。若要观察夹持力与滑落的关系，可打开独立的双夹爪试验台。四个指垫夹住一块 2.592 kg 的铝板，界面实时显示抬升高度、相对滑移和竖直支撑力。该模块保留 M0.2 版本标记。

[![每指 20 N 时铝板悬空保持](../assets/screenshots/grip.png)](../assets/screenshots/grip.png)

## 技术架构与后续方向

![三平台共用工作台，运动学在桌面进程中计算，夹持动力学由独立进程运行](../assets/architecture/workbench.svg)

M0.1 至 M0.3 完成物理试验、桌面交互和模型导入。M0.4 至 M0.6 加入场景编辑、工位验证和双臂逆运动学。M0.7 至 M0.9 打通底盘、双臂与全流程干涉复查。

下一步优先在 Windows 和 M 系列 Mac 上交叉打开同一份工程。Python SDK、ONNX 运控接入及视觉语言动作模型（VLA）推理与回放列入后续计划。

**使用边界**　干涉检测采用离散采样和近似几何，可能漏掉短时接触，也可能高估凹槽附近的重叠。仿真节拍与重叠体积仅供方案评估，真机部署需要单独验证。
