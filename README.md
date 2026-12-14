# 声场 · SoundTool

适用于 Windows 10 / 11 x64 的直播播报台。输入文字即可用 VoxCPM 2 在电脑上生成男女声，也可以点播常用话术、随机播报和定时报时。

## [下载 Windows 安装包（MSI，约 5.3 MiB）](https://github.com/laohuu/SoundTool-Releases/releases/latest/download/SoundTool-Setup.msi)

[查看版本说明](https://github.com/laohuu/SoundTool-Releases/releases/latest)　·　[离线语音组件](https://github.com/laohuu/SoundTool-Releases/releases/tag/runtime-2.2.0)

![声场桌面版的实时文字播报、话术库和播报设置](SoundTool.png)

## 首次使用

1. **选择程序安装位置**　双击 `SoundTool-Setup.msi`，点「下一步」。在「目标文件夹」页面点「更改」选择位置，例如 `D:\SoundTool`。安装完成后从桌面或开始菜单打开，内置话术可直接播放。
2. **选择语音组件位置**　点击「安装语音组件」，默认保存在程序所在目录下。想装到其他盘时，可点「更改目录」或直接输入路径。点「程序目录」恢复默认值。确认存放路径后点「下载并安装」。首次下载约 6.55 GiB，所选磁盘建议预留 18 GB 空间。安装完成后可离线使用。
3. **生成话术**　 在实时文字框中输入内容，点「播放文字」或按 Ctrl + Enter 播放一次。点「存入话术库」或「新增话术」，保存后程序会自动生成女声和男声。改写文字后会重新生成。
4. **用于直播**　 在直播软件中采集 SoundTool 应用音频或对应的桌面输出。播放本地背景音乐时，可以设置播报期间降低音量或暂停。

## 常用操作

| 操作 | 使用方法 |
| --- | --- |
| 点播 | 点击话术卡片，或按数字键 1 至 9 |
| 随机播报 | 设置最短和最长间隔，两个数相同时按固定间隔播报 |
| 定时报时 | 按秒或分钟设定间隔，播报电脑当前时间 |
| 停止 | 按 Esc 停止播报和定时计划 |
| 检查更新 | 选择「检查更新 → 在线检查」，在直播结束后确认打开安装向导 |

## 安装与更新常见问题

**没有独立显卡可以使用吗？**

可以使用 CPU。建议配备至少 16 GB 内存。加载速度与处理器、内存和硬盘有关。若显卡加载遇到问题，可在「语音诊断」中点「仅用 CPU 重试」。

**如何离线安装语音组件？**

将[组件页](https://github.com/laohuu/SoundTool-Releases/releases/tag/runtime-2.2.0)的 `SoundTool-Voice.zip.001` 至 `.027` 全部下载到同一文件夹，在「安装语音组件」中点「选择本地分卷」，打开第一个分卷即可。无需手动合并。

**旧版用户如何切换到安装版？**

先关闭免安装版，再运行一次 [MSI 安装包](https://github.com/laohuu/SoundTool-Releases/releases/latest/download/SoundTool-Setup.msi)。个人话术和设置会保留。程序会自动查找之前安装的语音组件。若未找到，点「安装语音组件 → 使用已有组件」，选择原来的 `data` 或 `SoundTool-runtime-2.2.0` 文件夹即可复用。

**如何更新或卸载？**

安装版支持「检查更新 → 在线检查」，后续升级会记住原安装目录。也可以直接运行新版 MSI。随安装包提供的文本清单供程序检查更新，首次安装只需要 MSI。卸载可在 Windows「设置 → 应用」中完成，个人话术和语音组件会保留。

**如何备份话术？**

关闭程序后，备份 `%LOCALAPPDATA%\SoundTool\Desktop\Full`。如需反馈问题，可从「语音诊断」复制诊断信息，分享前请检查并遮盖用户名等个人信息。

语音模型来自 [VoxCPM 2](https://huggingface.co/openbmb/VoxCPM2)。相关组件许可随程序和运行文件提供。
