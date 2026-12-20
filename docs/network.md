# 蓝牙伴侣代理与联网检查

[首页](../README.md) · [Fitbit 数据分类](fitbit.md) · [故障排查](guide.md#排查表)

手机能上网、手表能上网、Fitbit 已上传数据是三个不同的问题。要判断某次同步用了哪条网络路径，先在手表上找当时的默认网络，再核对这一次请求的结果。

## 容易混淆的三种代理

| 名称 | 所在位置 | 对本实验的意义 |
| --- | --- | --- |
| Wear 伴侣网络代理（COMPANION_PROXY） | 手表与配对手机之间 | 手表可经蓝牙使用手机提供的网络。它与传递 Wear 消息的 Data Layer 分工不同 |
| 全局 HTTP 代理 | 手表系统配置 | 早期热点实验曾设置。存在配置不代表每个应用都通过它发请求 |
| 手机 VPN | 手机网络出口 | 后期实验中手机使用 Clash VPN。没有做开关对照，无法认定某个客户端是必要条件 |

还要区分 [Droidloom 的 HCI 桥](bluetooth.md)。它解决的是旧端如何使用实体无线控制器，换机后已经退出。手机上的 PWCN Bridge 则负责触发操作，不充当互联网出口。

## 两轮实验分别说明什么

**第一轮，手表直连 Wi-Fi。** 手机提供热点，手表以 Wi-Fi 为默认网络，Wear 伴侣代理断开。两次采样都能看到 INTERNET 和 VALIDATED，系统 HTTP 与 HTTPS 探测后来都返回 204。Fitbit 有活动网络请求和双向流量，同时存在计费网络及后台限制。这证明当时系统具备联网条件。由于缺少对应的服务端完成证据，无法据此声称 Fitbit 同步成功，也不能把探测恢复归因于某次代理设置变化。

**第二轮，手表通过蓝牙联网。** 完成接管和 Fitbit 激活后，手表关闭 Wi-Fi，临时全局 HTTP 代理已清除，观察到 COMPANION_PROXY 网络。Bridge v3 触发同步后，多个类别的同步时间更新，官方 Health 首页出现手表的心率和距离。此轮把网络状态、请求响应和业务结果联系到了一起。

两轮的设备状态、软件和激活条件都不同，不能拿它们比较 Wi-Fi 与蓝牙的同步性能。也不能只凭关闭 Wi-Fi 就判定使用了蓝牙，具备蜂窝网络的手表还需要排除其他默认网络。

## 用 ADB 做只读检查

以下为诊断示例，需已授权的手表 ADB 连接和 Bash。命令在电脑端过滤输出，不会切换网络。**如果 ADB 本身依赖手表 Wi-Fi，关闭 Wi-Fi 会切断观察通道。** 此时可以在手表界面观察同步前后的变化，但恢复 Wi-Fi 后抓到的默认网络不能证明更早时刻的路径。

```bash
adb devices -l
read -r -p '手表 ADB 序列号：' watch
adb -s "$watch" shell getprop ro.build.version.sdk
adb -s "$watch" shell dumpsys connectivity |
  grep -Ei 'active default network|default network:|COMPANION_PROXY|Transports:|VALIDATED' |
  head -n 30
adb -s "$watch" shell settings get global wifi_on
adb -s "$watch" shell settings get global http_proxy |
  awk '{print ($0 == "null" || $0 == "" || $0 == ":0") ? "未见显式地址" : "请在本机核对配置"}'
```

1. **先找默认网络编号。** 在同一次 connectivity 输出中定位该编号对应的网络块，核对传输方式、代理名称和能力。过滤结果混有其他网络或应用请求时，应在本机查看完整上下文。不能把一行里的 Wi-Fi 与另一行的 VALIDATED 拼在一起。
2. **再看可达性。** INTERNET 表示网络声明可访问互联网，VALIDATED 表示系统探测已通过。两者都不能证明目标账号或服务可用。Wi-Fi 设置值只反映开关，HTTP 代理设置也只是一项配置。字段缺失或权限被拒时，结论记为未知。
3. **最后对齐业务结果。** 先记录表端是否已经有新数据、Health 对应类别是否仍是旧状态。发起一次正常同步，分别记录请求反馈、类别更新时间和页面变化。若页面已有相同数值，不能据此推断刚才这次请求成功。
4. **保留必要的反例。** 若操作前后默认网络发生切换，就把路径记为不确定。若只有请求成功而没有新数据，先排除手表尚无新增样本、账号不同及后台网络限制，再回到激活与同步流程。

系统诊断可能包含地址、网络名称和设备标识。对外分享时只写网络类型、能力标志、相对先后和类别是否更新。

参考 [Wear OS 网络通信](https://developer.android.com/training/wearables/data/network-communication) 和 [Android NetworkCapabilities](https://developer.android.com/reference/android/net/NetworkCapabilities)。文档解释系统行为，具体连接结果以上述实验观察为限。
