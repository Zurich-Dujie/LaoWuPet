# Clack Clack

**当前版本 0.2.44**（第三方修改版）

Windows 10 / 11 x64 桌宠，基于 [Chingyim 的 Clack Clack](https://github.com/Chingyim/Clack-Clack) 0.2.44 修改，由 Zurich 独立维护。这里发布第三方修改版，原项目与修改版分别更新。

## 下载与反馈

| 入口 | 网址 | 操作 |
|---|---|---|
| 版本下载 | github.com/Zurich-Dujie/Clack-Clack-Zurich/releases | [打开](https://github.com/Zurich-Dujie/Clack-Clack-Zurich/releases) |
| 问题反馈 | github.com/Zurich-Dujie/Clack-Clack-Zurich/issues/new | [打开](https://github.com/Zurich-Dujie/Clack-Clack-Zurich/issues/new) |

## 安装

在 [版本列表](https://github.com/Zurich-Dujie/Clack-Clack-Zurich/releases) 查看已公开的版本。若列表为空，说明还没有公开发布的安装包。

1. 在对应版本的 Assets 中下载 **Clack-Clack-Windows-x64.zip** 和 **SHA256SUMS.txt**。
2. 在下载目录打开 PowerShell，运行 `Get-FileHash .\Clack-Clack-Windows-x64.zip`，核对 SHA-256。
3. 退出正在运行的桌宠，将压缩包完整解压到独立文件夹。保留同目录的 WebView2Loader.dll，运行 clack-clack.exe。程序未做商业代码签名，依赖 Microsoft Edge WebView2 运行时。

## 更新与反馈

设置中的「关于 → 检查更新」会查询本仓库的最新公开版本。发现新版后，请手动下载并解压。修改版的赞赏页收款人为 Zurich，赞赏自愿，不影响功能。

可通过 [Issues](https://github.com/Zurich-Dujie/Clack-Clack-Zurich/issues) 反馈问题，请附上 Windows 版本、软件版本及复现步骤，避免上传隐私信息。
