# 88API Canvas Codex Plugin

让 Codex 打开并操作 [88API 画布](https://img-pro.88api.ai/)。插件固定打开 88API 站点，底层通过仅监听本机的 Canvas Agent 与 Codex 通信。

## 安装

```bash
codex plugin marketplace add blackdm666/88api-canvas --ref main
codex plugin add 88api-canvas@88api-canvas
```

安装后重启 Codex 或新建任务，然后输入：

```text
帮我打开并连接到 88API 画布
```

## 更新

```bash
codex plugin marketplace upgrade 88api-canvas
codex plugin add 88api-canvas@88api-canvas
```

## 卸载

```bash
codex plugin remove 88api-canvas
codex plugin marketplace remove 88api-canvas
```

## 工作方式

- 网页入口固定为 `https://img-pro.88api.ai/`。
- 本地通信使用 `127.0.0.1:17371`，生成请求不会转发到 `canvas.best`。
- Canvas Agent 固定为 `@basketikun/canvas-agent@0.6.0`，避免上游 `latest` 变化造成协议漂移。
- `Connect token` 是本地 Agent 临时连接凭证，不是 88API Token。
- 浏览器、Codex 和 Canvas Agent 必须运行在同一台电脑。

## 目录

- `.agents/plugins/marketplace.json`：公开 marketplace 清单。
- `plugins/88api-canvas/.codex-plugin/plugin.json`：插件元数据。
- `plugins/88api-canvas/.mcp.json`：本地 Canvas Agent MCP 启动配置。
- `plugins/88api-canvas/skills/`：打开和操作画布的 Codex Skills。

## 许可

本仓库的插件配置和 Skills 使用 MIT License。Canvas Agent 由其上游 npm 包独立提供，本仓库不包含该运行时源码。
