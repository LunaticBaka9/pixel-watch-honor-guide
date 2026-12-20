# 实验环境与初始化路线

[首页](../README.md) · [实体蓝牙桥接](bluetooth.md) · [换机机制](transfer.md)

实验中，电脑先后扮演过两种“手机”。早期用 Android Emulator 验证首次设置能否走完，最终由 Droidloom 运行旧手机上的伴侣应用。两套系统各自保留 Android 用户数据，不能把一套系统已有的配对当成另一套的起点。

## 版本对照

| 角色 | 历史环境 | 版本对结论的影响 |
| --- | --- | --- |
| 接收手机 | HONOR 90 GT，MAG-AN00，MagicOS，Android 17 / API 37 | 设置入口故障与后来的成功接管使用了不同应用组合 |
| 手表 | Google Pixel Watch 3，代号 sol，Wear OS | 未将多阶段记录归为同一个固件版本 |
| 早期官方组合 | Google Pixel Watch 5.2、国行 Wear OS 2.65.11 | 设置向导在设备发现前中断 |
| 最终接管组合 | Watch 5.2.0.1030635967 系列（PW52 v40），国行 Wear OS 2.68.201.724051215.le 系列（CN268 v29） | v40、v29 是项目修订号，同名官方版本不包含项目适配 |
| 健康应用 | Google Health 5.14.1，官方签名；PWCN Bridge v3 | v3 有激活与同步记录，v4 升级由使用者确认。后续关联页截图未标明 Bridge 版本 |
| 早期虚拟手机 | Android Emulator，Google Play 系统镜像，API 35 | 首次设置有成功记录，后续稳定性测试失败 |
| 最终旧端 | Linux / Denial，Droidloom runtime 与 image 0.1.0-67，base 0.1.0-65，GApps 4.9.20260513-65 | Android 17 / API 37，x86_64，配有 ARM64 翻译组件和项目定制的蓝牙接入层 |
| 蓝牙控制器 | Intel AX201，宿主 Linux 使用 BlueZ | 测试需要明确控制器归属，不能由宿主与 Android 同时控制 |

这些是历史条件，不能据此推定更换某一个版本就能修复故障。尤其是国行服务，v27 已能进入部分迁移步骤，直到 v29 才观察到双端完成。

## 如何建立可比较的测试环境

下列是搭建建议。普通虚拟设备能用于检查应用启动、界面和系统服务；与实体手表通信还需要额外的硬件链路。

1. 用 Android Studio 的 SDK Manager 准备 Platform-Tools、Emulator 和匹配宿主架构的 Google Play 镜像。在 Device Manager 新建手机类型的 API 35 AVD。先确认系统能冷启动、Google Play 服务可用、伴侣应用能正常进入首页或设置入口。
2. 用独立的测试环境保存基线。若需要复制 AVD，先完全关机，确保副本没有共享可写数据盘。不要把有账号和配对信息的快照放进公开仓库。
3. 多个 Android 目标同时在线时，先在本机确认目标，再逐项读取版本。下面以 Bash 为例，变量只在本地填写。

```bash
emulator -list-avds
adb devices -l
read -r -p '目标 ADB 序列号：' target
adb -s "$target" shell getprop ro.build.version.sdk
adb -s "$target" shell getprop ro.product.cpu.abilist
adb -s "$target" shell pm list features | grep -i bluetooth
adb -s "$target" shell dumpsys package com.google.android.gms | grep -m1 'versionName='
```

4. 把“系统能启动”“能发现真实外设”“能维持连接”“能完成账号设置”逐项记录。蓝牙特性声明只由系统配置给出，无法替代实际扫描。涉及实体控制器时再看[硬件接入条件](bluetooth.md)。

工具分工也影响判断。ADB 用于定位目标和采样，logcat 用于对齐事件顺序，dumpsys 用于读取采样时状态，UIAutomator 用于观察界面。一次界面采集失败，需要先找出退出的是应用、采集工具还是虚拟机。后续示例使用管道把文本交给宿主机处理，避免依赖客体内的文本工具。不要公开原始输出。

## Android Emulator 的成功与失败

早期路线用 Bumble 相关 HCI 工具把实体控制器接入模拟器。用户看到了首次设置完成并进入 Wear OS，旧配对的重连也出现了认证与加密事件。这个结果支持“虚拟手机能承担初始化”，却无法回答 Health 能否长期稳定运行。

| 观察窗口 | 发生了什么 | 如何理解 |
| --- | --- | --- |
| 首次设置 | 图形后端两次发生段错误，切换 guest 渲染后在观察窗口内可用 | 临时可用，未证明解决了所有崩溃 |
| Google Play 服务更新后 | 短期没有看到 1001，后来手动同步再次出现，列表和详情刷新不一致 | 错误暂时消失不能作为修复标准 |
| 带窗口并接入旧蓝牙桥 | 客体内 Health 和 grep 分别发生 SIGSEGV，尚未点击同步 | 本轮没有产生新的同步结果 |
| 独立冷备副本 | 无窗口、使用 guest 渲染、无实体蓝牙和手表，Health 冷启动成功，约 112 秒内客体 grep 两次崩溃 | 移除外设后采集工具仍可崩溃，不能把所有异常归给手表连接 |

最后一轮同时改变了多个条件，不能单独计算渲染模式的影响。宿主 QEMU 没有崩溃，两个客体进程也没有定位到共同的故障模块。项目暂停了这条路线，保留首次设置成功和稳定性失败两个结论。

## 工具和资料

- [Android Studio 虚拟设备管理](https://developer.android.com/studio/run/managing-avds) 与 [ADB](https://developer.android.com/tools/adb) 用于建立测试基线和选择目标。
- [Bumble](https://google.github.io/bumble/) 用于理解早期蓝牙实验中的 Host、Controller 和 HCI 传输。软件对端测试通过只能说明对应的软件链路可用。
- [Droidloom 项目手册](https://manual.denialwm.org/docs/droidloom/) 描述运行环境与可选 Google 应用组件。项目自建的实体控制器接入层另见下一篇。
