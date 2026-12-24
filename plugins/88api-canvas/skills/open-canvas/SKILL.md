---
name: open-canvas
description: 打开 88API 在线或本地画布，并自动连接本地 Canvas Agent。用户要求打开、启动、进入或使用 88API 画布时使用。
---

# Open 88API Canvas

默认打开在线版。只有用户明确要求使用本地项目时，才启动本地前端。

## 在线版

1. 先访问 `http://127.0.0.1:17371/health`。返回 `{"ok":true,...}` 说明本地 Canvas Agent 已在运行，跳到第 3 步，不要重复启动。

2. 没有在运行时，启动它并一直保持运行（用后台或长时间运行的终端，打开画布后也不要结束这个进程）：

```bash
npx -y @basketikun/canvas-agent@0.6.0
```

   - 这条命令要在沙箱外运行，需要时先向用户申请权限：它要联网下载 npm 包、写入用户目录下的 `.infinite-canvas`，在默认沙箱里会报 `ENOTCACHED` 或 `EPERM` 后退出。
   - 第一次运行要下载约 200 MB，网络慢时要几分钟。先告诉用户正在下载，不要当成卡死而中断。
   - 看到 `Local URL` 不代表启动成功（端口被占用时也会打印），以第 1 步的 `/health` 返回 `"ok":true` 为准。

3. 取得 `Local URL` 和 `Connect token`：启动输出里有；Agent 本来就在运行时，读用户目录下 `.infinite-canvas/canvas-agent.json` 的 `url` 和 `token`。

4. 在 Codex 右侧浏览器打开：

```text
https://img-pro.88api.net/canvas?mode=new#agentUrl=<URL-encoded Local URL>&agentToken=<URL-encoded Connect token>
```

5. 打开后立刻提醒用户：浏览器会询问是否允许 `img-pro.88api.net`「访问此设备上的其他应用和服务」（英文界面是 `Access other apps and services on this device`），要点**允许**。没点或点了不允许，画布就连不上本机 Agent。

6. 调用 `canvas_get_state` 确认已经连上，页面顶部同时显示「Codex 已连接」。没连上按下面排查，不要只报告“连接失败”。

### 连接失败时

先看 `/health`，再对照现象处理：

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 画布工具返回 `fetch failed` | 本地 Canvas Agent 没有运行，或已经退出 | 按第 2 步在沙箱外重新启动，`/health` 正常后再试 |
| 画布工具返回 `当前没有已连接画布` | Agent 正常，网页没有连上 | 看页面 Agent 面板写的原因，按下面三行处理；页面没打开就重新打开第 4 步的链接 |
| 页面显示「Codex 待浏览器授权」，或面板写「浏览器拒绝了本页访问你电脑上的 Agent」「浏览器还没有允许本页访问你电脑上的 Agent」 | 浏览器没有允许网页访问本机 | 让用户点浏览器提示里的「允许」；没有提示就在地址栏左侧的网站设置里，把「访问此设备上的其他应用和服务」改成允许，再点「连接」。以前允许过 `img-pro.88api.ai` 的，换成 `img-pro.88api.net` 后要重新允许一次 |
| 面板写「本地 Agent 没有在运行」 | Agent 没有运行，或页面里的地址和 `Local URL` 不一致 | `/health` 不正常就按第 2 步重新启动；正常就按第 3 步取得地址，重新打开第 4 步的链接 |
| 面板写「连接 Token 没填或不对」 | 页面里的 token 不是当前 Agent 的 | 按第 3 步重新取得，再打开第 4 步的链接，不要让用户手动填写 |
| 没有 `canvas_*` 工具，或启动时报 `Could not read package.json`、`Cannot find module` | 第一次下载没完成就被中断，npx 留下了残缺的安装，有时不会自己修复 | 只删除 npm 缓存目录（`npm config get cache`）下的 `_npx/9a1dd9a4da0bffe2`（`@basketikun/canvas-agent@0.6.0` 的安装目录），`_npx` 里的其他目录是别的工具在用，不要动；然后重新执行第 2 步，成功后重启 Codex 或新建任务 |

不要改用 `img-pro.88api.ai`：这个域名在中国大陆打不开。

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

连接参数必须放在 URL 的 `#` 片段中，并分别进行 URL 编码。片段只交给浏览器中的画布读取，不会作为 HTTP 请求参数发送到站点，因此不会因本地 `127.0.0.1` 地址触发站点 WAF。

## MCP 与连接地址

插件在新的 Codex 任务中加载时会自动启动固定版本的 `npx -y @basketikun/canvas-agent@0.6.0 mcp`。这个 MCP 进程负责提供画布工具，不提供网页连接服务；上面启动的普通 Canvas Agent 负责提供 `Local URL` 和 `Connect token`。两个进程读取同一份本地配置，因此不需要用户手动填写地址或 token。

## 打开模式

用户没有明确指定打开方式时，始终使用 `mode=new` 新建画布。只有用户明确要求时才替换为：

- 最近画布：`mode=recent`
- 自己选择：`mode=choose`
