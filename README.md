# 声场 · SoundTool

适用于 Windows 10 / 11 x64 的直播播报台。输入文字即可用 VoxCPM 2 在电脑上生成男女声，也可以点播常用话术、随机播报和定时报时。

## [下载最新版 SoundTool.exe](https://github.com/laohuu/SoundTool-Releases/releases/latest/download/SoundTool.exe)

[查看版本说明](https://github.com/laohuu/SoundTool-Releases/releases/latest)　·　[离线语音组件](https://github.com/laohuu/SoundTool-Releases/releases/tag/runtime-2.2.0)

![声场桌面版的实时文字播报、话术库和播报设置](SoundTool.png)

## 首次使用

1. **打开程序。** 下载上面的 EXE，放到可写入的本地文件夹，双击启动。无需登录 GitHub。内置话术可立即播放。
2. **安装语音组件。** 点击「安装语音组件 → 下载并安装」。首次下载约 6.55 GiB，安装时建议预留 18 GB 空间。网络中断后可在原目录继续。安装完成后可离线使用。
3. **生成话术。** 在实时文字框中输入内容，点「播放文字」或按 Ctrl + Enter 播放一次。点「存入话术库」或「新增话术」，保存后程序会自动生成女声和男声。改写文字后会重新生成。
4. **用于直播。** 在直播软件中采集 SoundTool 应用音频或对应的桌面输出。播放本地背景音乐时，可以设置播报期间降低音量或暂停。

## 常用操作

| 操作 | 使用方法 |
| --- | --- |
| 点播 | 点击话术卡片，或按数字键 1 至 9 |
| 随机播报 | 设置最短和最长间隔，两个数相同时按固定间隔播报 |
| 定时报时 | 按秒或分钟设定间隔，播报电脑当前时间 |
| 停止 | 按 Esc 停止播报和定时计划 |
| 检查更新 | 选择「检查更新 → 在线检查」，确认后下次启动生效 |

## 安装与更新常见问题

**没有独立显卡可以使用吗？**  
可以使用 CPU。建议配备至少 16 GB 内存。加载速度与处理器、内存和硬盘有关。若显卡加载遇到问题，可在「语音诊断」中点「仅用 CPU 重试」。

**如何离线安装语音组件？**  
将[组件页](https://github.com/laohuu/SoundTool-Releases/releases/tag/runtime-2.2.0)的 `SoundTool-Voice.zip.001` 至 `.027` 全部下载到同一文件夹，在「安装语音组件」中点「选择本地分卷」，打开第一个分卷即可。无需手动合并。

**升级需要再下载模型吗？**  
普通程序更新保留现有语音组件、话术和设置。2.1 用户请退出程序，用新 EXE 替换原文件并保留旁边的 `data` 文件夹。2.2.0 起可在软件内检查更新。

**如何手动更新？**  
把最新版 [SoundTool.exe](https://github.com/laohuu/SoundTool-Releases/releases/latest/download/SoundTool.exe) 和 [updates.txt](https://github.com/laohuu/SoundTool-Releases/releases/latest/download/updates.txt) 放在同一个新文件夹，在「检查更新 → 本地更新」中选择该清单。程序会验证签名和文件内容。

**如何备份话术？**  
关闭程序后，备份 `%LOCALAPPDATA%\SoundTool\Desktop\Full`。如需反馈问题，可从「语音诊断」复制诊断信息，分享前请检查并遮盖用户名等个人信息。

语音模型来自 [VoxCPM 2](https://huggingface.co/openbmb/VoxCPM2)。相关组件许可随程序和运行文件提供。
