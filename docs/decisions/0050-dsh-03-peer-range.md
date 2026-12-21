# 0050 — 放宽 DSH peer 依赖范围以支持 0.3.0-rc.2

日期: 2026-12-21
状态: 已接受

## 背景

`@deepseek-ai/dsh-host-webserver` 与 `@deepseek-ai/dsh-settings` 的 peerDependencies 沿用决策 0005 的范围 `>=0.1.7-rc.1 <0.3.0-0 || >=0.2.0-0 <0.3.0-0`，上限排除了所有 `0.3.x`。DSH 0.3.0-rc.2 加载 profile bundle 时按这些范围做兼容性检查，直接报 `incompatible-version` 并跳过本插件（issue #8）。

## 决策

在两个 peerDependencies 末尾追加 `|| >=0.3.0-0 <0.4.0-0`，保留原有的 `0.1.7-rc.1`–`0.2.x` 分支。

理由：

- semver 规定预发布版本只与同元组的比较器匹配；`<0.4.0-0` 这一上限可以覆盖 `0.3.0-rc.x` 与 `0.3.0` 正式版，同时排除 `0.4.0` 及之后的版本。
- 新增 `engines.dsh` 也会让 DSH 忽略 peer 范围，等于把既有的兼容性声明迁到另一套字段；本仓库决策 0005 已确立以 peer 范围表达支持版本，沿用同一机制改动最小。
- 也不依赖版本豁免：版本豁免只作用于单台机器的 profile，不是仓库层面的修复。

另外核对了 DSH 0.3.0-rc.2 的升级项中与本插件相关的部分：`webServer.register`、`settings.configure`、`tools.register`、`configForms` 以及 `conversation.input.left`、`plugins.bundle.config` 槽位均仍在；`webServer` 路由默认改为要求认证，但插件的浏览器端是同源 `fetch`，会携带已登录会话的 Cookie，页面内请求不受影响。本次不需要改运行时代码。

## 验证

semver 7.8.5 实测新范围：`0.1.7-rc.1`、`0.2.0-rc.2`、`0.3.0-rc.2`、`0.3.0` 均满足；`0.4.0-rc.1`、`0.4.0` 不满足。

## 影响

- DSH 0.3.0-rc.2 与后续 0.3.x（不含 0.4.0 及预发布）可以加载本插件；0.1.7-rc.1 起的 0.1.x、0.2.x 支持保持不变。
- 下一个主版本 0.4.0 发布前仍需评估其变更并再次扩大或调整范围。
- peer 范围字符串变长，但 `package.json` 是唯一声明处，无需同步其他文件。
