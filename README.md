# HONOR 90 GT 与 Pixel Watch 3 使用研究

**已经完成初始化的 Pixel Watch 3，可以在不重置手表的情况下转到 HONOR 90 GT 吗？** 在本项目的组合上，成功了。手表转移后能与手机双向通信，关闭再开启蓝牙也能自动重连。随后，手表完成了 Fitbit 激活，官方 Google Health 首页显示了来自手表的心率和距离。

这条路线依赖经过适配的手机端组件。早期使用官方 Pixel Watch 5.2 和国行 Wear OS 2.65.11 时，手机在设置入口就报错，尚未开始转移。**只有官方应用的用户，不能据此假定同样能完成接管。** 本仓库分享研究过程和判断方法，不提供安装包或补丁。

## 从你的情况开始

- [准备换手机，或手表还没初始化](docs/guide.md) · 先判断适用条件，再看转移前后要检查什么。
- [想了解为什么要用 Droidloom](docs/transfer.md) · 从首次设置到 Phone Switching，解释手机显示成功后仍可能无法同步的原因。
- [Health 看不到手表，或出现错误 1000](docs/fitbit.md) · 区分本地关联、Fitbit 激活、同步请求和云端结果。
- [配对卡住、重连异常或数据不更新](docs/guide.md#排查表) · 按最后一个成功的步骤定位问题。

## 验证结果

| 项目 | 本次结果 | 依据 |
| --- | --- | --- |
| 无重置转移 | HONOR 接管，Droidloom 释放旧连接，双向 Data Layer 通信成功 | 项目实机记录 |
| 自动重连 | 蓝牙关开后通过，手机和手表都重启后也能回连 | 前者有实机记录，后者由使用者确认 |
| Fitbit | 手表激活成功，部分健康数据同步到云端 | Bridge v3 实机记录，详见[分类结果](docs/fitbit.md) |
| Health 本地设备列表 | 未实现直接关联，保留官方原签应用 | 已知限制 |
| 睡眠、账号与表盘保留 | 睡眠缺少过夜测试，账号与表盘的最终目视确认记录不一致 | 暂不下结论 |

项目在 P2.36 进入维护期。最终记录的组合为 Pixel Watch 伴侣应用 PW52 v40、国行 Wear OS 服务 CN268 v29 和 PWCN Bridge v4。前两项是项目适配版本。使用者确认已升级到 v4，缺少该版单独的实测记录。以上结果未经独立复验，也未覆盖其他机型、系统升级或长期运行。

## 参考与致谢

感谢 [chenrunjiang/pixel-watch-cn](https://github.com/chenrunjiang/pixel-watch-cn) 分享国行环境下的伴侣应用、Bridge 与云同步研究。本文参考了其按问题、方案和结果组织内容的方式，设备结论仅取自本项目。感谢 Droidloom 和 Android Emulator 项目提供研究所用的 Android 环境。标准换机流程见 [Google Pixel Watch 帮助](https://support.google.com/googlepixelwatch/answer/13579590?hl=zh-Hans)。
