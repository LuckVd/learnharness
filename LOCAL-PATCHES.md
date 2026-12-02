# 本地补丁（未上游化，git pull / 重置后必须重打！）

基础版本：v0.7.0（浅克隆）。上游若已修，以官方实现为准，删掉本地补丁。

## 1. `electron/chatgpt.cjs` — models() 发现走 codex 后端

- 目录请求加 `?client_version=1.0.0`（后端按客户端版本门槛返回列表，缺参返回空）。
- 发现 URL 从 `RESOURCE(=api.openai.com/v1)/models` 改为
  `https://chatgpt.com/backend-api/codex/models`，并带
  `chatgpt-account-id: <accountId>` 头（credential() 返回值自带 accountId）。
- 原因：ChatGPT 订阅令牌没有 api.openai.com 的 org API scopes（api.responses.write 等），
  官方路径下目录永远为空 / 调用 403；codex 后端用同一令牌 + account 头即可。

## 2. `src/agent/chatgpt-stream.ts` — 流式调用改走 codex 后端

- transport 的 `baseUrl` 从 `https://api.openai.com/v1` 改为
  `https://chatgpt.com/backend-api/codex`，headers 加
  `chatgpt-account-id: credentials.accountId` 与 `originator: codex_cli_rs`。
- 原因同上；已验证 developer 角色、namespace 工具、流式输出在 codex 后端全部可用。

## 重建

`npm run build` 后必须重做 standalone 三件拷贝（public、.next/static、scripts/plugin-loader.cjs），
再 `systemctl restart learnharness`。electron/chatgpt.cjs 是构建期打进 chunk 的，改完必须重建。

## 3. UI 本地化与布局（2026-12-01 晚）

- `src/core/argument-heal.ts`：新增模型转义清洁器（`sanitizeModelText`）——清理模型（实例：zai-coding-cn/glm-5.3-flash）
  工具参数里偶发的字面 `\r` 填充与数学段内 `\\theta` 过度转义（`\right`/`\rho` 等合法
  命令不受影响）；经 healEncodedArguments 同时作用于边界校验与显示解析两侧。
- 问题卡宽度：`components/chat.tsx` DOCK 与 `components/question-layout.ts`
  questionCardGeometry 的容器宽度 46rem → 56rem（中文题目/选项换行过多），测试锚值
  已同步（question-layout-dock / session-width-settings）。
