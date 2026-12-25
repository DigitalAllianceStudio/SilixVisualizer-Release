<div align="center">

<img src="doc/icon.svg" width="96" alt="SilixVisualizer" />

<h1>SilixVisualizer</h1>

<p><b>通过 SWD / JTAG 非侵入式采样 MCU 全局变量，实时可视化的 Windows 桌面工具</b></p>

<p><i>High-Speed-Sampling (HSS) · Real-Time-Transfer (RTT) · 波形 / 观测列表 / 节点图 / 录制回放</i></p>

<p>
  <img alt="version" src="https://img.shields.io/badge/version-1.3.0-2ea44f?style=flat-square">
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white">
  <img alt="tier" src="https://img.shields.io/badge/license-Std%20%2F%20Pro-8B5CF6?style=flat-square">
</p>

<p>
  <a href="https://github.com/DigitalAllianceStudio/SilixVisualizer-Release/releases/latest"><img alt="GitHub Releases" src="https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-GitHub%20Releases-181717?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://gitee.com/tomystark/SilixVisualizer-Release/releases/latest"><img alt="Gitee Releases" src="https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Gitee%20Releases-C71D23?style=for-the-badge&logo=gitee&logoColor=white"></a>
</p>

<p>
  <a href="https://silixworks.com/">官网</a> ·
  <a href="https://silixworks.com/docs/">文档中心</a> ·
  <a href="#软件截图">软件截图</a> ·
  <a href="mailto:support@silixworks.com">支持邮箱</a>
</p>

</div>

> [!NOTE]
> 当前版本 **v1.3.0**。下载请前往 [GitHub Releases](https://github.com/DigitalAllianceStudio/SilixVisualizer-Release/releases/latest) 或 [Gitee Releases](https://gitee.com/tomystark/SilixVisualizer-Release/releases/latest)，两个镜像内容一致。

---

## 📖 简介

<div align="center">

![软件截图](doc/overview-light-zh.png)

<b>变量采样、示波、节点图、实时录制演示</b>

</div>

SilixVisualizer 面向嵌入式固件开发：调试器连接目标 MCU 后，工具在**不打断程序运行**的前提下持续读取 RAM 中的全局变量，把数值变化实时画成波形、列表与仪表盘。适合观察控制环输出、传感器序列、状态机进度、通信负载这类「跑起来才看得见」的量。

- **两条调试链路**：SEGGER J-Link / J-Trace 走原生接口，或通过 probe-rs 接入 ST-Link、DAPLink 等常见探针。
- **两种采样模式**：HSS 高速采样与 RTT 实时传输，同一套观测列表、波形与节点图。
- **离线可复现**：录制数据落盘保存，随时载入回放；也支持把波形导出为 CSV 交给 Python / Excel 分析。
- **AI 助手与外部 Agent**：内置 AI 助手可在应用内对话操作工程，也可通过附带的 `silix-agent.exe` 以 MCP / CLI 接入外部 Agent。
- **单一安装包**：免费 `Std` 与付费 `Pro` 在同一程序中，通过离线激活切换。

## 🔀 三条数据链路

| 模式 | 数据来源 | 适用场景 |
| --- | --- | --- |
| **HSS 采样** | 调试器按固定周期读取目标内存（J-Link 硬件采样，或 probe-rs 由电脑侧节拍读取） | 观察普通全局变量，采样率可从数十 Hz 到数千 Hz |
| **RTT 采样** | 目标端 `SEGGER_RTT` 上行通道里由固件写出的 J-Scope 数据帧 | 固件主动推送、需要高帧率或自定义数据类型时 |
| **节点图模式** | 只连接目标、不启动采样会话，按设定的刷新率读取变量 | 把调试目标当「控制面板」，只关心仪表、数值与开关量 |

> HSS 只支持不超过 4 字节的标量；带 Cache 的 MCU 需要把被监视变量放在非缓存段。RTT 通道名以 `JScope_` 开头（连字符写法 `J-Scope_` 不是 SEGGER 官方约定，自 1.1.0 起不再接受），帧格式由固件中的 `FORMAT` 声明。

## 🧭 核心视图

| 波形视图 | 观测列表 | 节点图 |
| :---: | :---: | :---: |
| 支持共享 Y 轴与 Y 轴归一化（每通道独立缩放 / 偏移，可选自动归一化），时间轴缩放、波形全览拖拽、X / Y 游标测量与自适应量程；数据量大时自动降采样，缩放依旧流畅。 | 分组管理变量，支持别名、公式、采样 / 示波开关、最小值 / 最大值 / 滑动平均统计，以及连接目标后的在线改值。 | 用有向无环图把「数据来源 → 处理 → 显示」连起来：通道源、数学、表达式、FIR / IIR 滤波、FFT / IFFT 频谱，仪表、LED、数值、进度条、计量条、姿态、位格输出等显示节点，以及开关 / 按钮 / 滑块（含卷尺样式）/ 旋钮 / 位格输入等输入节点；支持运行态输入读回与画布分区 Chip 导航。 |

**录制与回放**：按 `F9` 开启实时录制后，采样数据持续写入独立会话文件，可随时导出为 CSV；回放模式载入历史 CSV，支持播放 / 暂停 / 停止、倍速与拖动定位，列表支持拖动框选与边缘自动滚动。波形导出的 CSV 与录制导出一致，首列为 `time_us`，可直接用于回放。

**姿态节点**：节点图的「姿态」显示节点用 `x / y / z` 三路位置驱动三维姿态模型与位置轨迹。姿态输入支持欧拉角（`roll / pitch / yaw`，可选度或弧度）或四元数（`q0..q3`，`q0` 为实部）；显示模式可选只看姿态、只看轨迹或两者叠加，轨迹按设定长度滚动保留最近的位置点。

<div align="center">

![姿态节点](doc/attitude-light.png)

<b>姿态节点：三维姿态模型与位置轨迹</b>

</div>

## 🔌 调试后端与探针

| 后端 | 接入方式 | 支持探针 |
| --- | :---: | --- |
| **J-Link 后端** | 调用本机 SEGGER J-Link 软件提供的驱动库 | J-Link / J-Trace（USB 或 TCP/IP） |
| **probe-rs 后端** | 直连调试探针 | ST-Link、DAPLink、J-Link、Black Magic、FTDI、WCH-Link、CH347usbjtag、Glasgow Interface Explorer 等 |

## 🎚️ Std 与 Pro

应用内提供只读的**档位对比**面板（Ribbon「许可 → 档位对比」），下面的额度也以面板为准。变量上限还会被探针自身的 capability 进一步约束，实际取两者较小值。

<details>
<summary><b>变量额度</b></summary>

| 采样模式 | Std（免费） | Pro（付费） | 时间戳与名额 |
| --- | :---: | :---: | --- |
| J-Link HSS | 10 | 100 | 不占用：时间戳由 J-Link 提供 |
| J-Link RTT | 12 | 12 | 占用：通道名含 `t4` 时只剩 11 个数据变量名额 |
| probe-rs HSS | 10 | 50 | 不占用：时间戳由电脑侧生成 |
| probe-rs RTT | 12 | 50 | 不占用：即使帧内含 `t4` 也不减名额 |
| CSV 回放 | 不限 | 不限 | 不经过调试后端，不受额度约束 |

</details>

<details>
<summary><b>功能特性</b></summary>

| 能力 | Std（免费） | Pro（付费） |
| --- | :---: | :---: |
| 实时录制、CSV 回放、波形视图、观测列表、符号解析 | ✅ | ✅ |
| 波形工具栏「导出 CSV」 | ✅ | ✅ |
| 观测分组管理 | — | ✅ |
| 节点图模式下的连接目标 | — | ✅ |
| 录制会话管理中的「导出 CSV」 | — | ✅ |
| 节点图输入类型节点 | — | ✅ |
| 节点图页数（HSS / RTT / 节点图 / 回放各自） | 1 页 | 不限 |
| 单页节点数 | 10 个 | 不限 |
| 节点图撤销 / 重做、复制 / 粘贴 | ✅ | ✅ |
| 性能监视器与诊断包导出 | ✅ | ✅ |
| 波形 / 节点图刷新率设置 | ✅ | ✅ |
| 在线改值的滑块、位栅格与连续写入 | — | ✅ |
| AI 助手（应用内对话、思考模式、快捷指令、导出对话） | — | ✅ |
| 外部 Agent 接口（MCP / CLI，74 个工具） | — | ✅ |

</details>

未激活时应用运行在免费档位；离线激活码与机器码绑定，激活后标题栏徽标从 `Std` 切换为 `Pro`，购买与兑换入口见[官网](https://silixworks.com/buy/)。

## 💾 系统要求与安装

- **系统**：Windows 10 / 11 x64（不支持 Windows 7 及更早版本）
- **运行库**：Microsoft Edge WebView2 Runtime（Windows 10 / 11 通常已自带）
- **J-Link 后端**：需安装 [SEGGER J-Link 软件](https://www.segger.com/downloads/jlink/)（提供驱动库）
- **probe-rs 后端**：探针需使用 WinUSB 驱动；若系统未识别探针，可用 [Zadig](https://zadig.akeo.ie/) 为其安装 WinUSB
- **安装**：下载 `SilixVisualizer_x.y.z_x64-setup.exe` 后按向导安装，安装范围为当前用户，无需管理员权限
- **自定义芯片**：probe-rs 后端可将芯片厂商的 `.pack` 目录批量转换为可识别的芯片描述，程序随安装包提供转换工具

> 手头暂时没有调试器？在「调试器设置」中把后端切换为 **Fake 虚拟后端**，即可先熟悉界面、节点图与录制流程。

<div align="center">

![调试器设置](doc/debugger-settings-light-zh.png)

<b>调试器设置：后端切换、探针与目标芯片</b>

</div>

## 🖼️ 软件截图

<div align="center">

<table>
<tr>
<td width="50%" align="center">

![HSS 采样与波形](doc/overview-hss-light.png)

<b>HSS 采样：三相变量与游标测量</b>

</td>
<td width="50%" align="center">

![RTT 采样](doc/rtt-light.png)

<b>RTT 采样：固件推送的 J-Scope 数据帧</b>

</td>
</tr>
<tr>
<td width="50%" align="center">

![节点图](doc/graph-light.png)

<b>节点图模式：仪表、进度条与数值</b>

</td>
<td width="50%" align="center">

![CSV 回放](doc/replay-light.png)

<b>CSV 回放：历史数据与回放列表</b>

</td>
</tr>
<tr>
<td width="50%" align="center">

![在线改值](doc/write-value-light.png)

<b>在线改值：滑块、位栅格与连续写入</b>

</td>
<td width="50%" align="center">

![深色主题](doc/overview-dark-zh.png)

<b>深色主题</b>

</td>
</tr>
<tr>
<td width="50%" align="center">

![AI 助手](doc/overview-light-zh-2.png)

<b>AI 助手：应用内对话分析与操作工程</b>

</td>
<td width="50%" align="center">

![AI 助手（深色）](doc/overview-dark-zh-2.png)

<b>AI 助手（深色）</b>

</td>
</tr>
<tr>
<td width="50%" align="center">

![性能监视器](doc/performance-monitor-light-zh.png)

<b>性能监视器：采集状态、应用进程与采样 IPC 管道</b>

</td>
<td width="50%" align="center">

![性能监视器（深色）](doc/performance-monitor-dark-zh.png)

<b>性能监视器（深色）</b>

</td>
</tr>
<tr>
<td width="50%" align="center">

![关于对话框](doc/about-light-zh.png)

<b>关于对话框</b>

</td>
<td width="50%" align="center">

![关于对话框（深色）](doc/about-dark-zh.png)

<b>关于对话框（深色）</b>

</td>
</tr>
</table>

</div>

## 🔗 链接与反馈

| 入口 | 地址 |
| --- | --- |
| 官网 | <https://silixworks.com/> |
| 文档中心 | <https://silixworks.com/docs/> |
| 购买 Pro | <https://silixworks.com/buy/> |
| 兑换离线激活码 | <https://silixworks.com/activate/> |
| 问题反馈 | [GitHub Issues](https://github.com/DigitalAllianceStudio/SilixVisualizer-Release/issues) 或 <support@silixworks.com> |

提交问题时，请附上运行日志（标题栏「日志菜单」可查看）与调试器型号、芯片型号，便于快速定位。

---

<div align="center">

Copyright © 2026 **SilixWorks**. All rights reserved.

</div>
