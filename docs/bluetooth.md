# Droidloom 如何接入实体蓝牙控制器

[首页](../README.md) · [实验环境](environment.md) · [接管与换机](transfer.md)

Droidloom 让 Android 用户空间共享 Linux 宿主内核。启动 Android 应用后，窗口可以正常显示，蓝牙设置页也可能存在，但 Android 蓝牙栈还需要能够收发控制器数据的硬件抽象层（HAL）。本项目早期环境没有发现可用的实体 HCI HAL 注册，实际出现过蓝牙关闭、蓝牙进程崩溃的现象。

## 两种虚拟手机的区别

```mermaid
flowchart TB
    subgraph avd["早期 Android Emulator"]
        A["Play AVD"] <--> B["模拟器数据包接口与 Bumble HCI 桥"]
    end
    subgraph cell["后期 Droidloom"]
        C["Watch 与 Android 蓝牙框架"] <--> D["Android 蓝牙栈"]
        D <--> E["项目 AIDL Bluetooth HAL"]
        E <-->|H4 字节流| F["挂入 Android 的 Unix socket"]
    end
    F <--> G["Linux 宿主 HCI 桥进程"]
    G <-->|独占时使用| H["Intel AX201"]
    B <-->|另一轮实验| H
    H <-->|无线链路| W["Pixel Watch 3"]
```

图中的两条分支在不同实验中使用。HCI 是蓝牙主机栈与控制器之间的接口。H4 为字节流中的每个包标记类型，让接收端区分命令、事件和数据。这里的 Unix socket 只承载本地传输，真正发射无线信号的是 AX201。

## 从运行环境到可用链路

1. **建立 Android 基线。** 参照 [Droidloom 手册](https://manual.denialwm.org/docs/droidloom/) 在受支持的 Linux 环境配置运行时、系统镜像和所需的 Google 应用组件。先检查 Android 和应用能否正常运行，单独记录版本。历史环境还使用了派生的 vendor 镜像，默认镜像无法直接复现本案例。
2. **明确谁管理控制器。** 先检查硬件、无线开关及宿主蓝牙服务。项目使用 Linux HCI 用户通道独占控制器，期间宿主 BlueZ 不能继续使用它。若键鼠依赖这块控制器，应先准备独立输入设备和恢复方案。
3. **准备传输端点。** 宿主桥负责控制器侧收发，Droidloom 的 supervisor 将 Unix socket 暴露给 Android。实测曾先启动 Android，HAL 因找不到端点连续崩溃六次。先使桥进入监听状态，再启动依赖它的 Android 环境，才具备连接条件。
4. **检查 Android 侧。** 项目用 AIDL HAL 把蓝牙栈接到 H4 传输端点。服务声明、进程启动和端点连接是三项独立检查。应用能打开蓝牙设置页只覆盖最上面一层。
5. **退出时反向释放。** 结束 Android 侧使用，确认桥释放控制器，再恢复宿主蓝牙服务和原有无线开关状态。换机时还要保留旧端可用性，直到新端接管完成。

以下命令只读。在 Linux 宿主执行，最后一行需要先按[环境篇](environment.md)选择 Android 目标。

```bash
lsusb | grep -Ei 'bluetooth|intel'
rfkill list bluetooth
systemctl is-active bluetooth.service
droidloomctl status
adb -s "$target" shell dumpsys bluetooth_manager | grep -Ei 'enabled:|state:|crash' | head
```

USB 枚举只能确认宿主看到了设备。BlueZ 处于 inactive 也可能是实验中有意让出控制器，需要结合当前阶段判断。不同 Android 构建的输出字段有差异，过滤结果为空时应先在本机核对字段和权限。

## 一次失败的配对为什么有多项“成功”

Droidloom 首轮真实配对中，Android 的伴侣设备管理器（CDM）发现了手表，蓝牙也建立了持久配对关系（Bond）和加密链路。随后出现了 25 次底层连接与断开。手机保存的配置指向迁移会话，手表却按普通连接发起握手。两端对同一条链路的用途判断不同。

| 观察位置 | 能回答的问题 | 仍然不能保证 |
| --- | --- | --- |
| BLE 扫描 | 控制器能否收到附近广播 | 已建立可信关系 |
| Bond 与链路加密 | 蓝牙层是否完成配对、能否建立加密链路 | Wear 服务已经接受会话 |
| CDM 关联 | 系统是否记录应用与设备的关联 | 关联指向当前有效的 Wear 节点 |
| Wear 握手 | 双方是否认可本次连接方式 | 账号传输和初始化已经结束 |
| 设置完成回执与表盘 | 首次设置是否走完 | 换机、Fitbit 同步或长期重连都正常 |

当时在蓝牙设置中取消保存后，Bond 和活动 CDM 关联消失，旧迁移配置仍然存在。这个观察说明三者生命周期不同，也解释了为什么简单重复配对未必有用。这里记录历史现象，不建议手工删除数据库或清除正在使用的配对。

## 成功轮如何判断初始化完成

手表回到正常配对页后，官方伴侣应用的连接步骤识别并替换了旧迁移配置，建立普通连接。期间曾短暂出现 `WATCH_NOT_SUPPORTED`，随后仍进入 Google 账号步骤。只有对齐同一轮的后续事件，才能判断这个状态是否终止了流程。

成功轮依次观察到账号传输完成、关键设置阶段收到确认、设置成功退出、伴侣主页已连接，最后由使用者确认正常表盘。这一轮完成了开箱设置（OOBE）。后来 HONOR 接管时是否完整保留所有表盘和账号，是另一个验收问题。
