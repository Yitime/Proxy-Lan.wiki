# 安装与升级

## 下载与安装

1. 进入 [GitHub Releases](https://github.com/Yitime/Proxy-Lan/releases/latest)。
2. 下载扩展安装包，例如 **Proxy-Lan-v3.7.0.zip**，它与 GitHub 自动生成的 Source code 压缩包不同。
3. 将 ZIP 解压到一个准备长期保留的目录。
4. 在 Chrome 地址栏打开 `chrome://extensions`。
5. 开启右上角“开发者模式”。
6. 点击“加载已解压的扩展程序”，选择包含 **manifest.json** 的解压目录。
7. 在浏览器扩展菜单中固定“小蓝代理工具”，方便打开弹窗。

加载安装包不需要 Node.js，也不需要编译项目。

## 安装后的配置

打开弹窗 → “选项” → “翻墙”，填写已有代理服务器信息并点击“应用修改”。然后进入“自动”，下载规则列表，再从弹窗选择需要的模式。

详细步骤见[模式配置](Profiles)和[规则订阅](Rules)。

## 升级现有安装

1. 在“导入/导出”中导出配置备份。
2. 下载并解压新版本安装包。
3. 将新版本文件覆盖到原扩展目录。
4. 在 `chrome://extensions` 中点击本扩展的“重新加载”。
5. 重新打开设置页，检查代理参数、订阅和当前模式。

沿用原目录并重新加载，可以继续使用该安装已有的浏览器本地配置。移到另一目录并作为新扩展加载时，请使用配置备份恢复设置。

旧名称和已删除模式的处理见[迁移说明](Backup-and-Migration)。

## 校验安装包

发布页同时提供 ZIP 和 SHA256 文件。需要核对下载文件时，可在 PowerShell 中运行：

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Proxy-Lan-v3.7.0.zip'
~~~

将输出与对应版本的 **Proxy-Lan-v3.7.0.sha256** 对比。
