# 起量大师 · Windows x64

团队版和自主版分别检查更新。请按自己正在使用的版本下载。首次使用需要有效卡密。

| 产品 | 版本说明 | 最新下载 | 解压后运行 |
| --- | --- | --- | --- |
| 团队版 | [6.66 · 构建 4](https://github.com/HankyTeosn/qiliang-releases/releases/tag/team-b4) | [下载 ZIP](https://github.com/HankyTeosn/qiliang-releases/releases/download/team-b4/Qiliang-Team-6.66-b4-Windows-x64.zip) | `起量大师.exe` |
| 自主版（先行测试） | [2.2.9 · 构建 4](https://github.com/HankyTeosn/qiliang-releases/releases/tag/studio-b4) | [下载 ZIP](https://github.com/HankyTeosn/qiliang-releases/releases/download/studio-b4/Qiliang-Studio-2.2.9-b4-Windows-x64.zip) | `起量大师自主版.exe` |

## 安装和更新

1. 点击上表下载 ZIP，完整解压到一个新文件夹。
2. 退出旧程序，保留原有配置和业务数据。打开表中对应的程序。
3. 构建 4 起，进入工作区时若距上次检查已满 6 小时，软件会自动检查更新。运行期间每 6 小时检查一次，两个版本各自读取公开版本清单。
4. 新版本只在右下角提醒一次。点击「打开下载页」后可自行下载，软件不会自动安装。关闭提示后，仍可在「关于」中选择「检查更新」。

## 会员卡

首次在本机激活卡密时会播放套餐动画。团队版可在「关于」查看会员卡，自主版可在「设备授权」查看。原有卡密继续有效。

## 文件校验

在 PowerShell 中用 `Get-FileHash -Algorithm SHA256 文件名` 计算校验值，与下方记录核对。

```text
2366bfad3db9f5cf67cc8d1b72204ccc5ac42f541e2e6c0c5f526bed89b84570  Qiliang-Team-6.66-b4-Windows-x64.zip
ac3451b298c3495da99bb9681f537d0094d02d46b4b2b1addc5d0c5c2bf53a52  Qiliang-Studio-2.2.9-b4-Windows-x64.zip
```

请仅操作你有权管理的账户和资产。反馈问题时请隐去卡密和个人信息。

历史版本仅保留更新说明。GitHub 自动生成的 Source code 压缩包只含公开渠道文件，请下载表中的 Windows 程序包。
