# 隐私与数据使用 / Privacy and Data Use

适用版本：**v3.7.0**。更新日期：**2026-10-08**。

## 中文说明

### 本地配置

模式、代理参数、规则和偏好保存在浏览器本地。当前版本已移除 Chrome Sync、Gist 等旧同步功能，没有跨设备自动同步入口。

导出配置生成本地备份，可能包含代理地址、端口和认证信息。分享前请检查内容。

### 代理连接

Proxy-Lan 不提供代理服务器，也不实现独立代理服务。它把代理配置或内部生成的分流脚本交给浏览器，由浏览器连接。

使用代理模式时，请求可能经过用户配置的服务器。运营方的数据处理方式取决于该服务，不能由本扩展保证。

扩展不通过页面内容脚本插入广告；当前 Manifest 未配置网页内容脚本。

### 规则订阅

在线规则会访问用户填写的网址，新安装默认使用 GitHub 上的 GFWList。更新会向该服务方发送正常网络请求，将下载规则用于本地分流。

用户可更换地址、关闭自动更新，或清空网址改用本地规则。

### 错误与反馈

网络监控页和每日完整日志已移除。后台保留最近一条错误，最多 4000 字符，用于排查问题。

部分结构化敏感字段会被替换，但普通文本或堆栈不保证完全脱敏。

点击“反馈问题”时，扩展会打开 GitHub，并把扩展版本、浏览器 User-Agent 和最近错误放入预填 Issue 链接。打开链接本身也会向 GitHub 发起请求。扩展不会自动提交 Issue，用户可检查和编辑后决定是否提交。

### 权限用途

| 权限 | 当前用途 |
| --- | --- |
| proxy | 设置浏览器代理和分流 |
| tabs | 获取页面地址、刷新页面、打开设置和反馈 |
| alarms | 调度规则更新 |
| storage / unlimitedStorage | 保存配置、规则和状态 |
| webRequest / webRequestAuthProvider | 处理浏览器支持的代理认证 |
| contextMenus | 扩展操作菜单 |
| 所有网站访问权限 | 配合代理请求、当前页面处理等能力 |

可以在[项目仓库](https://github.com/Yitime/Proxy-Lan)查看源码。用户配置的代理和订阅服务仍由其各自运营方处理。

## English summary

This page describes Proxy-Lan **v3.7.0**, updated on **2026-10-08**.

- Profiles, proxy settings, rules and preferences are stored locally. Legacy Chrome Sync and Gist synchronization have been removed.
- Exported backups may include proxy details and authentication data. Review a backup before sharing it.
- The extension configures browser proxy settings or a generated routing script. It does not provide a proxy server. Traffic routed through a configured proxy is subject to that service's data handling.
- Online subscriptions contact their configured source. New installations default to GFWList hosted on GitHub. Users can change the URL, disable automatic updates or use local rules.
- The network monitor and daily full logs have been removed. The background keeps the most recent error, limited to 4,000 characters. Some structured sensitive fields are masked; arbitrary text or stack traces may still contain private details.
- “Report issue” opens a prefilled GitHub Issue URL containing the extension version, browser User-Agent and latest error. Opening the URL contacts GitHub. The extension does not automatically submit the issue; users can review and edit it first.
- The current manifest has no web-page content scripts. Permissions support routing, proxy authentication, local storage, update scheduling and browser interactions described above.
