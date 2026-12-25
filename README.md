# 起量大师 · Windows x64

团队版和自主版分别检查更新。请按自己正在使用的版本下载。首次使用需要有效卡密。

| 产品 | 版本说明 | 最新下载 | 解压后运行 |
| --- | --- | --- | --- |
| 团队版 | [6.66 · 构建 6](https://github.com/HankyTeosn/qiliang-releases/releases/tag/team-b6) | [下载 ZIP](https://github.com/HankyTeosn/qiliang-releases/releases/download/team-b6/Qiliang-Team-6.66-b6-Windows-x64.zip) | `起量大师.exe` |
| 自主版（先行测试） | [2.2.11 · 构建 6](https://github.com/HankyTeosn/qiliang-releases/releases/tag/studio-b6) | [下载 ZIP](https://github.com/HankyTeosn/qiliang-releases/releases/download/studio-b6/Qiliang-Studio-2.2.11-b6-Windows-x64.zip) | `起量大师自主版.exe` |

## 安装和更新

构建 5 及更早版本需要先手动升级一次。请先保存工作，等任务和上传结束后关闭旧版和分身，再将 ZIP 完整解压到新文件夹。请保留原配置和业务数据。

1. 在上表下载正在使用的版本，解压后运行对应程序。
2. 构建 6 起，进入工作区后每 6 小时检查一次更新。发现新版本时显示本次更新简述。也可在「关于」中手动检查。
3. 升到后续版本时，点击「一键更新并重启」即可下载、校验并安装。请先保存工作并关闭分身。更新保留本机资料和登录状态。
4. 产品公告可以关闭，已读内容不再重复提醒。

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
bd2ef45c44747612329eeb0856de8869e8fc381c1c13b5114258182ebeca8093  Qiliang-Team-6.66-b6-Windows-x64.zip
f107085b4da6743bd9f3bb62ffd1fe268caec4180d6e906e81a2d26e4a650a40  Qiliang-Studio-2.2.11-b6-Windows-x64.zip
```

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

历史版本仅保留更新说明。GitHub 自动生成的 Source code 压缩包只含公开说明、许可文件和版本清单，请下载表中的 Windows 程序包。
