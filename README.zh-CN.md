https://github.com/user-attachments/assets/80b062d1-df3a-475c-8b35-4b22b99f5ec0

<p align="center">
  <a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/tag/mic3-v0.2.1"><img src="docs/images/hero.png" width="100%" alt="Vibe Mic 3，用 DJI Mic 3 发射器在 Mac 上按 Fn、回车和 ⌘Z"></a>
</p>

<p align="center"><strong><a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/download/mic3-v0.2.1/Vibe-Mic-3-0.2.1-macOS-arm64-notarized.zip">下载 Mac 版</a></strong> <sub> Apple 芯片，macOS 26 及以上 | 已通过 Apple 公证</sub></p>

<h3 align="center">复制下面这句话，发给你的编程助手</h3>

```text
请从 https://github.com/JosssphZhou/dji-vibe-mic 给我的 Mac 安装 Vibe Mic 3。先保持暂停监听，保留当前麦克风设置。
```

<p align="center"><sub>用 USB 数据线连接 DJI Mic 3 接收器。没有设备也能离线预览和试改快捷键。</sub></p>

<!-- badges:start -->
<p align="center">
  <a href="https://github.com/JosssphZhou/dji-vibe-mic/stargazers"><img src="https://img.shields.io/github/stars/JosssphZhou/dji-vibe-mic" alt="GitHub 星标"></a>
  <a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/tag/mic3-v0.2.1"><img src="https://img.shields.io/badge/Vibe_Mic_3-0.2.1-ef8118" alt="Vibe Mic 3 0.2.1"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B-26282b" alt="macOS 26 及以上">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26282b" alt="MIT 许可"></a>
</p>
<!-- badges:end -->

<p align="center">
  <a href="README.md">English</a> | 简体中文 | <a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/tag/mic3-v0.2.1">版本说明</a> | <a href="TESTING.md">测试方法</a>
</p>

<p align="center">
  <strong>本项目 fork 自 <a href="https://github.com/Misakago/dji-vibe-mic">Misakago/dji-vibe-mic</a>。</strong> 这个分支专为通过 USB 连接 Mac 的 DJI Mic 3 开发。
</p>

## Vibe Mic 3 是什么

Vibe Mic 3 是一个 macOS 菜单栏应用，让你用发射器上的两个按钮操作三个快捷键。如果你的听写工具支持单按 Fn，就能点一下配对键开始说话，再点一下停止，等文字出现后按电源键发送。

<p align="center">
  <img src="docs/images/settings-zh.png" width="752" alt="Vibe Mic 3 中文离线预览，左侧是可旋转的发射器，右侧可切换语言和自定义快捷键">
</p>

右上角可随时切换「中文」和「English」，菜单栏同步更新。拖动发射器查看侧面和背夹，点模型上的按键或右侧动作名称可预览对应手势。预览动作只会点亮模型和快捷键。

## 为什么用 Vibe Mic 3

| 发射器操作 | 默认快捷键 | 麦克风行为 |
| --- | --- | --- |
| 配对键单击 | Fn | 松开即触发，不等待第二次点击 |
| 电源键单击 | 回车 | 开始内录，应用尝试停录，确认后发送快捷键 |
| 电源键双击 | ⌘Z | 切换降噪，应用尝试恢复原状态，确认后发送快捷键 |

- **每个动作都能改。** 点按快捷键，按下新的组合，按 Esc 取消。右侧开关可逐项停用。设置保存在本机，所有应用共用。
- **自动识别接收器。** 连接一台受支持的接收器和一个发射器即可。发射器可位于四个槽位中的任意一个。无需填写序列号、安装音频驱动或注册账号。
- **配对键只响应单击。** 不用等待连击判断。快速双击配对键可能改变发射器的无线模式。

> [!IMPORTANT]
> 需要正常内录时，请先暂停监听。应用根据内录和降噪的状态变化推断电源键操作，在接收器屏幕上改动这些设置也可能触发快捷键。单击可能留下短录音，应用不会删除录音。断连或恢复失败时，请检查发射器红灯和降噪状态。

## 如何使用

### 在 Mac 上安装

[下载 Vibe Mic 3 v0.2.1](https://github.com/JosssphZhou/dji-vibe-mic/releases/download/mic3-v0.2.1/Vibe-Mic-3-0.2.1-macOS-arm64-notarized.zip)，解压后将应用拖入「应用程序」。这个预发布版适用于 Apple 芯片和 macOS 26 及以上版本，已使用 Developer ID 签名并通过 Apple 公证。

1. 用 USB 数据线连接一台 DJI Mic 3 接收器（`2ca3:4015`），配对一个发射器。应用每次打开都保持暂停。若旧版 dji-vibe-mic 或 Mic3 Power 仍在运行，新版会等待你自行退出旧版。
2. 只使用 Fn 时，关闭两个电源键映射即可。要用电源键，请在接收器的发射器设置里开启「按键内录生效」和「按键降噪生效」，关闭循环内录、开机自动内录和低电量自动内录，确认剩余空间充足。应用保留这些选项和振动设置。
3. 点击「允许访问」。辅助功能用于核对焦点并发送快捷键，输入监控用于读取配对键。按系统提示确认，点左侧状态可查看权限或重新检查。
4. 点击「开始监听」，等设备显示已连接后先在空白文稿里测试。回车可能直接发送聊天消息。需要内录时，从菜单栏选择「暂停监听」。

点击「快捷键」旁的复位箭头可还原三个动作并全部开启。字母和数字需要搭配修饰键。三行不能重复，即使其中一行暂时停用。停用某个电源键映射后，对应的硬件操作会保留。

### 本地编译和离线预览

需要支持 Swift 6.2 和 C++17 的 Xcode 命令行工具。脚本会验证并离线编译随附的 libusb 源码。本地构建使用临时签名。

```sh
git clone https://github.com/JosssphZhou/dji-vibe-mic.git
cd dji-vibe-mic
./test.sh
./build.sh
".build/Vibe Mic 3.app/Contents/MacOS/VibeMic3" --self-test
open ".build/Vibe Mic 3.app" --args --preview
```

在离线预览中，点击「按键演示」可依次查看已启用的动作。预览不会访问设备、发送按键或保存更改。正常启动会记住手动选择的语言和快捷键。界面已在 Mac 上验证，合并版的 [Mic 3 实机验收](TESTING.md)仍待完成。

## 反馈与致谢

欢迎在 [Issues](https://github.com/JosssphZhou/dji-vibe-mic/issues) 反馈问题。请说明 macOS 版本、固件版本和按键操作，隐去设备序列号、录音和私人消息。

本项目从 [dji-vibe-mic v0.3.3](https://github.com/Misakago/dji-vibe-mic/tree/6e6e709974ea10b351b5349d309ed8d8cd697956) fork，沿用了 USB 输入、焦点保护和快捷键录制逻辑，借助 [SanMurakami/mic3-bridge](https://github.com/SanMurakami/mic3-bridge) 的状态解析实现 Mic 3 电源键映射。这个分支不安装上游的虚拟麦克风。感谢两个项目的作者与贡献者。

<p align="center"><sub>本项目与 DJI 无隶属关系。<a href="LICENSE">MIT 许可</a> | <a href="NOTICE.md">上游来源与第三方许可</a></sub></p>
