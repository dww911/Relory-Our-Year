# 星遇 · 双人年鉴 | Relory · Our Year in Chats

连接微信，选一位联系人和一个年份，生成一本属于你们的聊天年鉴。你可以回看这一年聊了多少、哪些日子最活跃、常说哪些话，并将图文年鉴下载留存。

Connect WeChat through WeFlow, pick one contact and one year, and turn your conversations into a visual yearbook. See how much you chatted, when you talked the most, and which phrases kept coming up. Save the yearbook as an HTML file you can open offline.

## 下载与安装

**[下载 Windows x64 组合包](https://github.com/dww911/Relory-Our-Year/releases/latest/download/Relory-Our-Year-Windows-x64.zip)** · **[查看零基础使用教程](GUIDE.md)**

组合包适用于 Windows 10/11 x64，内含 WeFlow 5.1.0 安装程序、星遇和可离线打开的中文教程。需要在 Windows 微信 4.x 登录本人账号。已有 WeFlow 的用户可以用现有的本机 API 服务连接。

1. 下载 ZIP，在「下载」文件夹右键选「全部解压缩」。
2. 打开解压文件夹里的「先看这里-微信连接教程.html」，照着安装或打开 WeFlow，确认其中能看到自己的单聊消息。
3. 在 WeFlow 的「设置 → API 服务」开启本机接口。双击「双击启动星遇.cmd」，填入 WeFlow 的 API 地址和 Access Token，连接后选择联系人。星遇默认显示最新有记录年份的一份年鉴，可在页面上切换年份。

星遇在本机生成报告。联系人姓名、共同表达和聊天原文默认隐藏。具体能回看哪些年份，取决于 WeFlow 能在这台电脑上读取到的聊天记录。

## Quick start in English

1. Download the Windows x64 ZIP above and use **Extract All**. Open the `WeFlow` folder and run `WeFlow-5.1.0-x64-Setup.exe`.
2. Sign in to Windows WeChat on your computer. Set up WeFlow for your account and confirm that you can open a one-on-one conversation there. In WeFlow, go to **Settings → API Service**, keep the bind address as `127.0.0.1`, generate an access token, and start the HTTP API service.
3. Double-click `双击启动星遇.cmd`. In Relory, enter WeFlow’s local API address and access token, then select a contact. Pick a year and click **下载 20XX 年年鉴** to download that year's HTML yearbook.

The current interface and detailed walkthrough are in Chinese. [Open the step-by-step guide](GUIDE.md)

## 致谢与第三方许可 | WeFlow Credits and License

感谢 **WeFlow 原作者 cc（hicccc77）及项目贡献者**。星遇通过 WeFlow 提供的本机 HTTP API 读取用户选中的微信单聊，使用这些记录生成年度图表和年鉴。 [WeFlow 原项目](https://github.com/hicccc77/WeFlow)

Windows 组合包附带 `mjkyleo/weflow` 发布的 **WeFlow 5.1.0 x64 安装程序**，安装程序原样收录。WeFlow 部分适用 **CC BY-NC-SA 4.0**，完整许可和版本来源见包内 `WeFlow/LICENSE.txt` 与 `WeFlow/版本与许可.txt`。 [安装程序发布页](https://github.com/mjkyleo/weflow/releases/tag/v5.1.0) · [许可全文](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Thanks to **cc (hicccc77) and the WeFlow contributors**. Relory uses WeFlow’s local HTTP API to read a selected one-on-one WeChat conversation and turn it into a yearbook. The Windows bundle includes the unmodified WeFlow 5.1.0 x64 installer from `mjkyleo/weflow`, with attribution and the CC BY-NC-SA 4.0 license in the `WeFlow` folder. [Original project](https://github.com/hicccc77/WeFlow) · [Installer release](https://github.com/mjkyleo/weflow/releases/tag/v5.1.0)
