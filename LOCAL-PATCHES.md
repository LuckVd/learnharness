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
- 2026-12-02 扩展：同一填充还会以**真实 CR 控制字符**（U+000D，JSON `\r` 转义解码而来）
  出现，且 `sanitizeModelStrings` 原先不递归普通对象——选项 label（`options[{label,value}]`）
  从未进过清洁器，CR 渲染成换行把标点顶到行首。现补对象递归；两类 CR 的清理边界
  （12-02 晚再收紧为命令表判定）：`\r`/裸 CR 后面的字母后缀须能拼成**已知 TeX 命令**
  （knownTexCommand，与展示层 restoreMathEscapes 同一张命令表）才保留——`\right`/`\rho`
  存活；`\rh=σ` 的填充剥除、留下变量 `h`；`\\`+`r`（LaTeX 行断）与 CRLF 照旧保留。
  **同时移除 12-01 补丁里的数学段反过度转义（span 减半）**：它与展示层
  `healOverescapedCommands`（math-delims）打架——四倍转义被减成三个反斜杠后展示层
  无法识别，真实消息渲染出 `\\\mathbb` 乱码；过度转义恢复全权归展示层，读缝保留原文。
  测试锚：tests/tool-heal.test.ts「the CR padding shapes」。上游无此清洁器，
  两种 CR 变体在上游都会漏到渲染（换行/裸 LaTeX）。
- 2026-12-02 晚补全（展示镜像扫描）：heal 键循环统一走 sanitizeModelStrings
  （原先裸对象成员直接 continue——probe_done 的 assessment 整个漏掉）；展示读镜像补齐
  `parseProbeDoneInput`（tool-parts）与练习题 walker `practiceProblemForCall`
  （native-messages）+ `parseProblemInput`/ProblemCard（practice-cards，视图裸 input 路径）。
  reasoning.tsx（思考流渲染）观察项：尚无 thinking 字段填充实例，暂不动（流式 remend 交互风险）。
- `src/core/math-delims.ts`：展示层新增过度转义美元定界符恢复（`healOverescapedDollarDelimiters`）——
  配对 `\$…\$` 且中间含已知 TeX 命令才还原为 `$…$`（字面美元价格无命令证据保持原样；
  仅行内，代码段由共享 reader 隔离）。接线进 repairMathForDisplay
  （recoverDocumentLayout 之后、restoreMathEscapes 之前）。测试锚：tests/content-recovery.test.ts。
  上游同样没有此恢复，属可另行上游化的第二候选（勿混入 #1062 的 CR PR）。
- 问题卡宽度：`components/chat.tsx` DOCK 与 `components/question-layout.ts`
  questionCardGeometry 的容器宽度 46rem → 56rem（中文题目/选项换行过多），测试锚值
  已同步（question-layout-dock / session-width-settings）。
