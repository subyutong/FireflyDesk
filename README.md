# 流萤桌宠 · FireflyDesk

一只跟着鼠标走的 Windows 桌宠。快速左右晃动鼠标，她会转圈。让鼠标休息十秒，她也会打个盹。

![流萤跟随鼠标、挥手和跳跃的动作预览](./流萤桌宠-动作预览.gif)

## v4.0 · 今日 Token 与历史用量

[下载用量版 EXE](https://github.com/subyutong/FireflyDesk/raw/refs/heads/main/%E6%B5%81%E8%90%A4%E6%A1%8C%E5%AE%A0-%E7%94%A8%E9%87%8F%E7%89%88.exe) · [下载用量版源码](https://github.com/subyutong/FireflyDesk/raw/refs/heads/main/%E6%B5%81%E8%90%A4%E6%A1%8C%E5%AE%A0-%E7%94%A8%E9%87%8F%E7%89%88%E6%BA%90%E7%A0%81.zip)

Windows 10 / 11。先退出旧版桌宠，把 EXE 放进可写文件夹再运行。此版本独立于下方的原版安装包，未附加外置语音及 Live 资源。

- 右键托盘头像打开「今日 Token」或「历史用量」。A+ 和 A− 调节大小，× 隐藏面板，隐藏后仍会统计。
- 「趋势」展示最近 14 天、8 周或 12 个月的用量。点折线查对应时段，无记录按 0 绘图。「日历」可逐月查看每天的明细。
- 「费用」参考 [OpenAI API 标准价](https://developers.openai.com/api/docs/pricing/)，仅估算日志中可识别的 GPT-6.3 Astra，按短、长上下文分别计算美元参考值。费率为每百万普通输入 8/16、缓存输入 0.4/0.8、输出 40/60，未包含额外费用和折扣。其他模型及 ChatGPT 估算量归入未计价。
- 「成就」累计达到一亿、十亿 Token 时各庆祝一次。「设置」可切换薄荷绿、萨姆机甲、星海深蓝。每日提醒默认 5000 万，输入 0 关闭。
- 「设置」可手动检查更新，或开启启动时检查并下载。更新来自本仓库 main 分支，按 `token-version.txt` 中的 SHA-256 校验后保存到 `updates`，请先退出旧版再手动替换程序。请保留设置文件 `token-settings.ini` 和每日记录。校验值与程序来自同一仓库，不能代替数字签名。
- 历史页显示累计、近 7 天和本月用量。点日期或总量排序，滚轮翻页。
- Codex 按本机日志记录的增量统计，含缓存输入。ChatGPT 桌面端和前台网页版通过 Windows 辅助功能读取可识别的聊天界面，按新增文字估算，可能漏计或重复。合计仅供参考，不能用于核算账单或会员额度。
- 默认启用对话估算，可点「暂停估算」。统计模块在本机处理，程序目录下的 `meter-YYYYMMDD.txt` 仅保存桌面端和网页端每日估算数字。分享程序时请勿附带个人记录或设置文件。
- 源码解压后在 Windows PowerShell 运行 `.\pet.ps1` 构建，输出 `FireflyToken.exe`。

## 原版下载

适用于 Windows 10 / 11。安装版和便携版任选其一。

| 文件 | 用途 |
| --- | --- |
| [便携版](https://github.com/subyutong/FireflyDesk/raw/refs/heads/main/%E6%B5%81%E8%90%A4%E6%A1%8C%E5%AE%A0.exe) | 下载后双击运行，适合先试用 |
| [一键安装版](https://github.com/subyutong/FireflyDesk/raw/refs/heads/main/%E6%B5%81%E8%90%A4%E6%A1%8C%E5%AE%A0-%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85.exe) | 安装并创建快捷方式 |
| [源码与素材](https://github.com/subyutong/FireflyDesk/raw/refs/heads/main/%E6%B5%81%E8%90%A4%E6%A1%8C%E5%AE%A0-%E6%BA%90%E7%A0%81%E4%B8%8E%E7%B4%A0%E6%9D%90.zip) | 包含桌宠的 C# 源码、角色图集、构建脚本和说明 |
| [动作预览](./流萤桌宠-动作预览.gif) | 查看 GIF，无需安装 |

## 互动

- **左键和右键**分别向左、向右挥手。按下中键跳跃，滚动滚轮翻滚。
- **按住左键拖动**时，流萤会抱住星星。角色不会挡住鼠标对其他窗口的点击。
- **单击托盘头像**隐藏或显示角色。右键打开菜单，可以暂停跟随、调整大小和速度、预览动作或退出。

## 退出与卸载

先右键单击任务栏托盘里的流萤头像，选择「退出」。便携版可直接移除程序文件。安装版请重新打开安装程序，选择「卸载」。

## 文件校验

<details>
<summary>展开查看 SHA-256</summary>

```text
185128EFC28CF370072CC8F75988E8A7D650C7145B578AA7840D380246E8D51D  流萤桌宠-用量版.exe
6ED97CB42345BBEA544177491183B8FBA0B70CBDD22AAD5BFAA90B4FAEA8E5AE  流萤桌宠-用量版源码.zip
68B64F87678D71EDC23DB0B235D95FC6C110D59B65A7D168448E0FFDC6ED4850  流萤桌宠-一键安装.exe
A1723AECFDE53C699097F1B78EB20CA3AB79E8F850F978B3CC7FD132B844A409  流萤桌宠.exe
3579A7F2CB1438858932FFE841DF9FA64BD7C9D2783C8A3A155B133175198A96  流萤桌宠-源码与素材.zip
6357EFAEC68CBD1A7697035DCD19EC86610D21F2E2B1D73993DA38C55907794A  流萤桌宠-动作预览.gif
```

</details>

本项目为个人同人作品，与《崩坏：星穹铁道》官方无隶属关系。角色及相关素材的权利归各自权利人所有。
