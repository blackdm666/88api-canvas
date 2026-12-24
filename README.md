# 88API-Canvas Codex Plugin

让 Codex 打开并操作 [88API 画布](https://img-pro.88api.net/)。插件固定打开 88API 站点，底层通过仅监听本机的 Canvas Agent 与 Codex 通信。

## 安装

```bash
codex plugin marketplace add blackdm666/88api-canvas --ref main
codex plugin add 88api-canvas@88api-canvas
```

安装后重启 Codex 或新建任务，然后输入：

```text
帮我打开并连接到 88API 画布
```

- 需要先安装 Node.js 18 或更高版本，`node -v` 和 `npx -v` 都能正常输出。
- 第一次启动本地 Canvas Agent 要下载约 200 MB，网络慢时要几分钟。
- 浏览器询问是否允许 `img-pro.88api.net`「访问此设备上的其他应用和服务」时，请点**允许**，否则画布连不上本机的 Codex。

画布顶部显示「Codex 已连接」就可以使用了。

## 更新

```bash
codex plugin marketplace upgrade 88api-canvas
codex plugin add 88api-canvas@88api-canvas
```

更新后重启 Codex 或新建任务。

**`v0.1.5` 及更早版本请更新**：旧版打开的是 `img-pro.88api.ai`，这个域名在中国大陆已无法访问，`v0.1.6` 起改为 `img-pro.88api.net`。更新后第一次打开，浏览器会对新域名重新询问一次本机访问权限，请点允许。画布数据按域名分开保存在浏览器里，旧域名里的画布需要自己导出再导入。

`v0.1.4` 起，插件内 MCP Server 名称统一为 `88api-canvas`。如果你曾经手动添加旧名称，并且 `codex mcp list` 中仍能看到 `infinite-canvas`，升级后执行一次：

```bash
codex mcp remove infinite-canvas
```

## 手动添加 MCP

不安装插件、只需要让 Codex 直接调用画布工具时，使用统一后的 MCP 名称：

```bash
codex mcp add 88api-canvas -- npx -y @basketikun/canvas-agent@0.6.0 mcp
```

## 卸载

```bash
codex plugin remove 88api-canvas
codex plugin marketplace remove 88api-canvas
```

如果安装方式是上面的手动 MCP，则运行：

```bash
codex mcp remove 88api-canvas
```

## 工作方式

- 网页入口固定为 `https://img-pro.88api.net/`。
- 本地通信使用 `127.0.0.1:17371`，生成请求不会转发到 `canvas.best`。
- Canvas Agent 固定为 `@basketikun/canvas-agent@0.6.0`，避免上游 `latest` 变化造成协议漂移。
- 插件和手动配置使用同一个 MCP Server 名称 `88api-canvas`，避免与上游 Infinite Canvas 插件冲突。
- `Connect token` 是本地 Agent 临时连接凭证，不是 88API Token。
- `v0.1.5` 起，本地 Agent 地址和连接凭证通过 URL `#` 片段交给画布，避免含 `127.0.0.1` 的查询参数触发站点 WAF；片段不会发送到站点服务器。
- 浏览器、Codex 和 Canvas Agent 必须运行在同一台电脑。

## 连不上时

画布右侧的 Agent 面板会写明没连上的原因。也可以在浏览器打开 `http://127.0.0.1:17371/health`，看本地 Canvas Agent 是否在运行。

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `/health` 打不开、Codex 报 `fetch failed`，或画布提示「本地 Agent 没有在运行」 | 本地 Canvas Agent 没有运行 | 在终端运行 `npx -y @basketikun/canvas-agent@0.6.0` 并保持窗口开着，再让 Codex 重新打开画布 |
| 画布显示「Codex 待浏览器授权」，或提示浏览器拒绝了、还没有允许访问你电脑上的 Agent | 浏览器没有允许网页访问本机 | 点浏览器提示里的「允许」；没有提示就点地址栏左侧的网站设置，把「访问此设备上的其他应用和服务」改成允许，再点「连接」 |
| 画布提示「连接 Token 没填或不对」 | 页面里的 token 不是当前 Agent 的 | 让 Codex 重新打开画布；手动连接的，填终端里显示的 `Connect token` |
| Codex 里没有画布工具，或启动时报 `Could not read package.json`、`Cannot find module` | 第一次下载没完成就被中断，npx 留下了残缺的安装（`v0.1.5` 及更早版本只等 20 秒，容易出现） | 更新插件，运行下面的命令清理后，重启 Codex 或新建任务 |

清理残缺的安装（先退出 Codex；只删除 `@basketikun/canvas-agent@0.6.0` 这一份，不影响其他用 npx 运行的工具）：

```powershell
# Windows PowerShell
Remove-Item -Recurse -Force "$(npm config get cache)\_npx\9a1dd9a4da0bffe2"
```

```bash
# macOS / Linux
rm -rf "$(npm config get cache)/_npx/9a1dd9a4da0bffe2"
```

需要手动填写时，画布右侧 Agent 面板里的 `Local URL` 和 `Connect token` 来自本地 Canvas Agent 的启动输出，不是画布页面生成的，也不是 88API Token。

## 目录

- `.agents/plugins/marketplace.json`：公开 marketplace 清单。
- `plugins/88api-canvas/.codex-plugin/plugin.json`：插件元数据。
- `plugins/88api-canvas/.mcp.json`：本地 Canvas Agent MCP 启动配置。
- `plugins/88api-canvas/skills/`：打开和操作画布的 Codex Skills。

## 许可

本仓库的插件配置和 Skills 使用 MIT License。Canvas Agent 由其上游 npm 包独立提供，本仓库不包含该运行时源码。
