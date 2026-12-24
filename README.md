# 起量大师 · Windows x64

团队版和自主版分别检查更新。请按自己正在使用的版本下载。首次使用需要有效卡密。

| 产品 | 版本说明 | 最新下载 | 解压后运行 |
| --- | --- | --- | --- |
| 团队版 | [6.66 · 构建 5](https://github.com/HankyTeosn/qiliang-releases/releases/tag/team-b5) | [下载 ZIP](https://github.com/HankyTeosn/qiliang-releases/releases/download/team-b5/Qiliang-Team-6.66-b5-Windows-x64.zip) | `起量大师.exe` |
| 自主版（先行测试） | [2.2.10 · 构建 5](https://github.com/HankyTeosn/qiliang-releases/releases/tag/studio-b5) | [下载 ZIP](https://github.com/HankyTeosn/qiliang-releases/releases/download/studio-b5/Qiliang-Studio-2.2.10-b5-Windows-x64.zip) | `起量大师自主版.exe` |

## 安装和更新

1. 点击上表下载 ZIP，完整解压到一个新文件夹。
2. 退出旧程序，保留原有配置和业务数据。打开表中对应的程序。
3. 构建 4 起，进入工作区时若距上次检查已满 6 小时，软件会自动检查更新。运行期间每 6 小时检查一次，两个版本各自读取公开版本清单。
4. 新版本只在右下角提醒一次。点击「打开下载页」后可自行下载，软件不会自动安装。关闭提示后，仍可在「关于」中选择「检查更新」。

## 会员卡

首次在本机激活卡密时会播放套餐动画。团队版可在「关于」查看会员卡，自主版可在「设备授权」查看。原有卡密继续有效。

## 许可范围

团队版 6.66 自构建 5 起随附[商业使用许可](LICENSE-Team.txt)，仅适用于文件列明的自有部分。此前按 MIT 或其他条款取得的权利继续有效。请一并保留[历史 MIT 全文及版权声明](LICENSE-HISTORICAL.txt)和第三方许可。

团队版程序目录中的 `LICENSE` 为商业使用许可，`LICENSE-HISTORICAL.txt` 为历史 MIT 声明。Electron 与 Chromium 声明分别见 `LICENSE.electron.txt` 和 `LICENSES.chromium.html`。

自 2.2.10（构建 5）起，随附[商业使用许可](LICENSE-Qiliang.txt)的自主版按该文件列明的范围授权。许可仅适用于自主版自有部分。历史版本和第三方组件沿用各自声明与许可。

自主版程序目录中的 `LICENSE-Qiliang.txt` 为商业使用许可。Electron、Chromium 和其他组件声明分别见 `LICENSE`、`LICENSES.chromium.html` 和 `THIRD-PARTY.txt`。

## 文件校验

在 PowerShell 中用 `Get-FileHash -Algorithm SHA256 文件名` 计算校验值，与下方记录核对。

```text
12975598b724da681a056ed392cc87c50fcb821f8cf2aac8254afa915f64539d  Qiliang-Team-6.66-b5-Windows-x64.zip
ef78c64ddb7af38f26f7ed53e37daa518adaa94da2cc49bca146476f2ff9975b  Qiliang-Studio-2.2.10-b5-Windows-x64.zip
```

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

历史版本仅保留更新说明。GitHub 自动生成的 Source code 压缩包只含公开说明、许可文件和版本清单，请下载表中的 Windows 程序包。
