---
name: open-canvas
description: 打开 88API 在线或本地画布，并自动连接本地 Canvas Agent。用户要求打开、启动、进入或使用 88API 画布时使用。
---

# Open 88API Canvas

默认打开在线版。只有用户明确要求使用本地项目时，才启动本地前端。

## 在线版

1. 启动本地 Canvas Agent 并保持运行：

```bash
npx -y @basketikun/canvas-agent@0.6.0
```

2. 从启动输出取得 `Local URL` 和 `Connect token`。

3. 在 Codex 右侧浏览器打开：

```text
https://img-pro.88api.ai/canvas?mode=new#agentUrl=<URL-encoded Local URL>&agentToken=<URL-encoded Connect token>
```

## 本地版

1. 在 Infinite Canvas 项目中启动前端，并使用 Vite 输出的 `Local` 地址：

```bash
cd web
bun install
bun run dev
```

2. 启动本地 Canvas Agent：

```bash
npx -y @basketikun/canvas-agent@0.6.0
```

3. 从启动输出取得 `Local URL` 和 `Connect token`，在 Codex 右侧浏览器打开：

```text
<Vite Local 地址>/canvas?mode=new#agentUrl=<URL-encoded Local URL>&agentToken=<URL-encoded Connect token>
```

连接参数必须放在 URL 的 `#` 片段中，并分别进行 URL 编码。片段只交给浏览器中的画布读取，不会作为 HTTP 请求参数发送到站点，因此不会因本地 `127.0.0.1` 地址触发站点 WAF。画布读取连接信息后会立即从地址栏清除这些参数。

## MCP 与连接地址

插件在新的 Codex 任务中加载时会自动启动固定版本的 `npx -y @basketikun/canvas-agent@0.6.0 mcp`。这个 MCP 进程负责提供画布工具，不提供网页连接服务；上面启动的普通 Canvas Agent 负责提供 `Local URL` 和 `Connect token`。两个进程读取同一份本地配置，因此不需要用户手动填写地址或 token。

## 打开模式

用户没有明确指定打开方式时，始终使用 `mode=new` 新建画布。只有用户明确要求时才替换为：

- 最近画布：`mode=recent`
- 自己选择：`mode=choose`
