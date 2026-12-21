# Pixel Watch 3 在 HONOR 90 GT 上的适配研究：无重置换机与 Fitbit 同步

> **已经在用的 Pixel Watch 3，能不重置就换到 HONOR 90 GT 上吗？** 在本项目的适配环境中可以。换机后，手机和手表能双向通信，蓝牙断开后能自动重连。手表完成 Fitbit 激活后，官方 Google Health 首页也显示了手表记录的心率、距离及过夜睡眠记录。
>
> 这套方案依赖经过适配的手机端组件。仓库只分享研究记录和使用参考，不提供安装包。

## 1. 背景

最初的目标是让 HONOR 90 GT 接管一块已经完成初始化的 Pixel Watch 3，保留手表上的数据，继续使用 Fitbit。实际遇到的第一个问题出现在手机上。使用官方 Pixel Watch 5.2 和国行 Wear OS 2.65.11 时，设置向导报出 `Unsupported step aawv`，还没走到真正的换机步骤。

后续研究涉及几个名字相近、用途不同的组件。

| 名称 | 在本项目中的作用 |
| --- | --- |
| Droidloom | 运行 Android 的环境，接入实体蓝牙控制器后，在换机时充当旧手机 |
| Watch | HONOR 上的 Google Pixel Watch 伴侣应用，负责设置和管理手表。项目适配版为 PW52 v40 |
| 国行 Wear OS | 负责手机与手表之间的通信。项目适配版为 CN268 v29 |
| PWCN Bridge | HONOR 上的桥接应用，参与手表端 Fitbit 激活并触发同步 |
| Health | 手机上的官方 Google Health 应用，保留原始签名，用于查看云端健康数据 |

研究过程中，三个看似相似的“连不上”发生在不同位置。

1. **设置入口中断。** 官方应用组合在进入转移流程前就报错，单凭这个现象无法判断蓝牙硬件是否兼容。
2. **手机显示完成，手表仍未同步。** 中间版本曾出现手机单方面结束换机、双向数据通道尚未启用的情况。
3. **早期 Health 设备页仅显示手机。** 当时还出现过错误 1000，但首页已有手表数据。最新实机截图中，手表已在「关联」页单独列出。

## 2. 方案

先让手表在旧环境中完成设置，再通过 Phone Switching（转移手表）交给 HONOR。连接稳定后，分别处理 Fitbit 激活和健康数据同步。

1. **初始化与旧端连接。** 早期使用 Android Emulator 时，使用者确认手表完成首次设置并进入 Wear OS。后续在 Droidloom 中接入实体蓝牙控制器，建立了可用于换机的旧端连接。这是两个阶段的记录，默认安装的 Droidloom 并不具备本项目的蓝牙环境。
2. **无重置换机。** 从旧端正式发起转移。HONOR 上的 Watch 按修正后的顺序进入换机流程，手机与手表完成账号匹配的双向确认。新端启用 Wear OS 数据层（Data Layer）后，Droidloom 释放旧连接。
3. **Fitbit 激活。** PWCN Bridge 通过国行 Wear OS 服务与手表交互。激活成功后，表端 Fitbit 从等待手机操作的提示进入「今日」页面。
4. **云端同步。** Bridge 发起同步请求，手表向 Fitbit 云端上传数据，官方 Health 再从云端读取。实测时手表关闭了 Wi-Fi，通过蓝牙借用手机网络访问云端。

下图展示换机完成后的日常连接。Droidloom 已退出，手机既能为手表提供网络，也能通过 Health 查看云端结果。

```mermaid
flowchart LR
    subgraph phone["HONOR 90 GT"]
        Watch["Watch · 适配版"]
        Wear["国行 Wear OS · 适配版"]
        Bridge["PWCN Bridge"]
        Health["官方 Health"]
        Watch <-->|手表管理| Wear
        Bridge -->|激活与同步请求| Wear
    end
    Wear <-->|蓝牙双向通信| PW["Pixel Watch 3"]
    PW -->|上传健康数据| Cloud["Fitbit 云端"]
    Cloud -->|读取结果| Health
```

## 3. 结果

| 功能 | 状态 | 实际观察 |
| --- | --- | --- |
| 无重置换机 | ✅ 实机通过 | HONOR 接管，旧端释放连接，未恢复出厂设置 |
| 双向通信 | ✅ 实机通过 | 手机与手表的 Data Layer 双向通信成功 |
| 蓝牙重连 | ✅ 实机通过 | 关闭再开启蓝牙后自动回连 |
| 手机与手表均重启后回连 | 使用者确认 | 未单独复测 |
| Fitbit 激活 | ✅ 实机通过 | Bridge v3 配合手表完成激活 |
| 健康数据同步 | 部分验证 | Health 首页显示心率和距离，步数、卡路里、楼层和距离的同步时间有更新 |
| Health 关联展示 | ✅ 实机截图确认 | 手表和手机独立列出，手表显示电量和最近同步时间 |
| Health 与手表的本地通信 | 机制未确认 | 无法从界面判断签名检查结果或 Binder 调用路径 |
| 睡眠同步 | 实测通过（单次过夜） | 2026-12-21 官方 Health 睡眠详情显示时长、睡眠阶段、评分及睡眠心率 |
| 账号与表盘完整保留 | 待确认 | 历史记录对最终目视检查的描述不一致 |

### Google Health「关联」页实机截图

HONOR 90 GT 上的 Google Health 已识别并展示 Google Pixel Watch 3。截图中手表电量为 **97%**，上次同步为 **27 分钟前**。手机另列，显示「刚刚」。两项时间分别属于各自的设备。

![Google Health 关联页，Pixel Watch 3 电量 97%，27 分钟前同步，手机刚刚同步](assets/health-association.png)

首次出现手表的时间未知。[Bridge v4 变更记录与证据边界](docs/fitbit.md#关联展示与-bridge-v4)说明了为什么不能把变化归因于升级。

项目在 P2.36 进入维护期。使用者确认已升级至 Bridge v4，但没有该版本单独的实测记录。表中 Fitbit 激活与健康数据分类结果沿用 v3 的记录，关联展示及 2026-12-21 过夜睡眠结果来自后续用户截图。睡眠已完成单次端到端展示验证，不代表长期稳定性或本地 Wear API 已验证。以上结果未经独立复验。

## 4. 文档

| 专题 | 内容 |
| --- | --- |
| [01 · 初始化与无重置换机](docs/transfer.md) | 官方设置为何中断、Droidloom 如何连接真实手表、如何判断换机完成 |
| [02 · Fitbit 激活与云端同步](docs/fitbit.md) | Bridge 的职责、各类健康数据的验证结果、错误 1000 与 1001 的区别 |
| [03 · 使用引导与故障排查](docs/guide.md) | 新表与旧表如何选择起点、换机前后检查、按症状排查 |
| [04 · 实验环境与初始化路线](docs/environment.md) | 版本矩阵、AVD 基线、模拟器崩溃与对照实验 |
| [05 · Droidloom 实体蓝牙接入](docs/bluetooth.md) | HAL、H4、宿主控制器、配对失败与账号传输 |
| [06 · 蓝牙伴侣代理与联网检查](docs/network.md) | Wi-Fi 与蓝牙实验、默认网络判断、ADB 只读诊断 |

**建议阅读顺序**　复盘实验可从 [环境](docs/environment.md) 和 [蓝牙接入](docs/bluetooth.md) 开始，接着看 [Phone Switching 状态机](docs/transfer.md#phone-switching-状态机)，最后对照 [Bridge 的请求与回调](docs/fitbit.md#从消息发送到可观察的请求) 和 [联网检查](docs/network.md)。已有设备遇到问题可直接查看[排查表](docs/guide.md#排查表)。

## 5. FAQ

**只有官方应用，能直接照着做吗？**

本项目没有在纯官方组合上完成同样的接管。已有可用旧手机的用户，可以先对照 [Google 官方换机说明](https://support.google.com/googlepixelwatch/answer/13579590?hl=zh-Hans) 确认转移条件。新端接管前，建议保留旧端数据。

**换机后还要一直开着 Droidloom 吗？**

本次接管后，旧端已经释放连接。日常由 HONOR 与手表通信。Droidloom 的实体蓝牙桥接和手机上的 PWCN Bridge 分别负责不同任务。

**早期 Health 报错 1000，若再次遇到需要重新配对吗？**

先查看首页是否出现本次佩戴产生的新数据。设备列表缺少手表或出现 1000，都不足以判定云端同步失败。若只能看到旧数据，可按[排查表](docs/guide.md#排查表)检查激活状态、账号和手表联网情况。

**手表关闭 Wi-Fi 后也能同步，是否意味着可以离线上传？**

仍然需要互联网。实测中，蓝牙连接负责把手表接入手机提供的网络，手表通过这条路径访问 Fitbit 云端。

**其他国行手机、其他代 Pixel Watch 或升级后的应用也适用吗？**

尚未验证。可以参考本文分步检查设置、迁移和同步的方法，具体兼容性取决于设备与软件组合。

## 6. 声明

- 本仓库仅记录 HONOR 90 GT 与 Pixel Watch 3 的互操作性研究，未验证其他设备组合或长期稳定性。
- 仓库不分发修改后的 APK、反编译源码、补丁、认证绕过实现或签名材料，也不公开个人健康数据、私有日志和备份。
- 本项目与 Google、Fitbit、HONOR 无官方隶属关系。相关商标和软件权利归各自权利人所有。

**参考与致谢**　感谢 [chenrunjiang/pixel-watch-cn](https://github.com/chenrunjiang/pixel-watch-cn) 分享国行穿戴设备适配与 Fitbit 同步研究，本文也参考了该仓库的章节安排。感谢 Droidloom 和 Android Emulator 项目提供研究所用的 Android 环境，以及 Google 提供的 [Pixel Watch 换机指南](https://support.google.com/googlepixelwatch/answer/13579590?hl=zh-Hans)。

### 项目与技术资料

- [Android Emulator 与 AVD](https://developer.android.com/studio/run/managing-avds)、[Bumble](https://google.github.io/bumble/) 和 [Droidloom](https://manual.denialwm.org/docs/droidloom/) 分别对应模拟器、早期蓝牙实验和后期旧端环境。
- [Android Debug Bridge](https://developer.android.com/tools/adb) 用于多设备选择、系统状态采样和故障定位。
- [Wear OS Data Layer](https://developer.android.com/training/wearables/data/overview) 与 [Wear OS 网络通信](https://developer.android.com/training/wearables/data/network-communication) 分别解释设备间通信与应用联网。阅读时注意区分这两条路径。
