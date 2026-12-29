# 变更记录

本项目从 0.10.0 起补记变更；此前版本可按 git 历史回溯。

## 0.12.0 — DSH 0.4.0-rc.1 适配

- `package.json`：新增 `engines.dsh: ">=0.4.0-rc.1 <0.5.0-0"`。
- `client.js`：Cordis 关联服务键迁移 `remote.workspaceFiles` → `remote:workspaceFiles`（官方 v0.4.0-alpha.1 `cordis-associate-colon`；属性访问 `ctx.remote.workspaceFiles` 不变）。
- `client.js`：Workspace Files 的 7 处历史/搜索/附件读取迁到 DSH 0.4 签名 `(sessionId, { path: 绝对路径 }, options)`（官方 v0.4.0-alpha.2 `explicit-hostid-workspace-files`，`readBytes` 同样显式 location）。历史索引、历史正文、附件图片、全文搜索、B0 诊断全部改走 `historyFileLocation()`/`chatWorkspaceLocation()` 生成会话闲聊目录下的绝对路径。
- `index.js`：`readRegisteredSessions()` 兼容 workspace 存储域 v2（`workspace.path`）与 v3（`defaultEnvironmentId` → `environments[id].resources[0].path`），修复 0.4 下归档时登记会话过滤失效。
- `mobile.js`：新增并导出 `resolveWorkspaceId()`，优先 `workspaceRegistry.resolveByPath(dir)`，其次 `environments.mainDirectory(defaultEnvironmentId)`，不再依赖已移除的 `Workspace.path`；移动端新建会话绑定到正确工作区。
- `test/host.test.mjs`：新增 v2/v3 `readRegisteredSessions` 与 `resolveWorkspaceId` 离线测试（共 20 项）。
- 已在隔离沙盒 0.4.0-rc.1 探针以合成历史/工作区/附件/搜索数据动态验证（真实 UI 读取、附件 1×1 PNG、全文搜索、归档 `archived:1`、移动端新建会话绑定）；未发真实消息/未调用真实模型/未读取真实历史。

## 0.11.0 — 移动端可用版

### 新增：独立移动页面（`/chat-lite/m/`）

- 固定端口监听（`mobilePort`，默认 8787），不受 DSH 每次重启换端口影响
- 设备认证：令牌文件 + 设备 Cookie（一年），支持撤销全部设备并换发令牌
- App 内配对界面（无地址栏也能连接）；桌面设置页可复制配对链接
- PWA：`manifest` + Service Worker + 图标，可装成独立窗口、无地址栏
- 离线：应用壳 + 最近 3 天的接口响应与图片缓存
- 备用挂载点 `/chat-lite/app/`（脱离旧 Service Worker 作用域用）

### 新增：会话与消息

- 列表合并自管历史库（默认最近 3 个月，游标分页加载更多）
- 行内菜单：重命名 / 置顶 / 删除（归档），置顶以服务端为准
- 消息流：流式输出、思考折叠、token 用量、工具调用可展开（参数 + 结果 + 错误标红）
- 六个消息操作：复制、修改（分叉重发）、朗读（灰置）、重新生成、分支、删除该段
- 历史只读视图 + 「继续对话」基于历史新建会话
- 搜索：标题 / 全文双 tab，全文从新到旧扫分块、命中够数即停

### 新增：附件与文档

- 图片：前端压缩（长边 1600、JPEG 0.85）+ 本地副本回显，模型可直接看图
- 文本类文件：内容内联进消息
- PDF：宿主 zlib 解压 FlateDecode 流 + 按定位操作符重建行（文字版可靠）
- docx / pptx / xlsx：宿主解析 zip + XML 抽取正文（零依赖）
- 扫描版 PDF：抽取过少时判定为扫描件，提示用户发截图

### 新增：设置与体验

- App 内设置面板：此设备、已配对设备数、访问地址、字号、重新配对、清缓存、版本
- 字号 90%–130% 五档，记住选择（只缩放字号，不改固定布局）
- 显式刷新（抽屉 ⟳ + 消息区下拉）
- 错误提示改为底部可关闭的小条；启动时自检缺失元素

### 修复（均为实际踩到的坑）

- `page` / `inspect` / `prompt` / `list` 缺少 `AbortSignal` 导致接口 400
- 分页负载过大（8 条消息 684KB → 8KB），只保留文本/思考与工具名
- DSH 注入的 `runtime-context` / `time-context` 被当成用户发言（前端与归档双处过滤）
- Service Worker 缓冲 SSE 导致打开会话卡死；壳缓存改为网络优先
- PWA 内 `window.prompt` / `confirm` 被静默拦截，重命名与删除无反应 → 改页面内弹窗
- `el` 元素表缺项、状态字段（`expandedTools`）、函数块被覆盖导致的白屏
- 发送函数里 `outgoing` 在定义前使用（TDZ）导致全部发送失败
- 文件上传：`admitEncodedFile` 需规范化 base64；prompt 需 `fileUploads` 收据而非持久引用
- 反代请求被误判为本机 → 带 `X-Forwarded-For` 一律按外部处理

### 工程

- `npm run check` 增加 UI 冒烟（最小 DOM 桩执行 `ui/app.js`），能抓到白屏类问题
- 测试从 13 项增至 18 项（新增 PDF 提取、docx/xlsx 提取）
- 新增端到端脚本 `tools/e2e-pdf.mjs`、`tools/e2e-docx.mjs`
- 文档读取实测记录：PPT/PDF 课件三句话概括、docx 逐字复述均通过

### 已知限制

- 扫描版 PDF 无 OCR（本机无 poppler / LibreOffice 二进制）
- 闲聊会话仍带宿主全局工具，沙箱拒绝执行；已用 persona 禁止为读附件调用工具
- 官方侧栏仍列出全部会话，隔离只作用于本插件

## 0.11.1 — 使用细节修正

- **思考强度不再污染全局默认**：`sessionController.selectModel` 会顺带 `saveSelection` 全局默认（并写入 `cordis.patch.yml`），现改为「记录原值 → 等内部保存落地 → 恢复并校验」；新会话/分叉按手机端档位单独应用
- 还原被污染的工作区默认档位（`agent-default-model.reasoningEffort: high`）
- 正文左右留白 14px → 24px（对齐官方排版）
- 移除消息区下拉刷新（保留抽屉 ⟳），并加入**手势误触防护**：滑动/滚动结束后 300ms 内的按钮点击被忽略
- 设置页：访问地址默认折叠、新增「清理其它设备」（保留当前设备）

## 0.11.2 — 流式性能

排查「聊久之后输出变慢、最后整段蹦出来」：服务端流式本身正常（TTFB 8ms，368 个增量帧 4 秒内陆续到达），
瓶颈在客户端：

- **每帧整表重绘**：每个 `assistant-stream` 增量都调用 `renderMessages()` 重建全部消息并重跑 markdown。
  4 轮对话约 2,900 次、15 轮约 11,000 次重绘 → 手机上就是卡住后一次性出现。
- **follow 快照未瘦身**：230KB（page 接口是 8KB），断线重连会再来一次。

改法：

- 宿主：follow 快照复用 `slimRecords`
- 前端：流式内容走独立「活动气泡」，只改文本节点，60ms 节流；生成结束才整体渲染一次
- 前端：SSE 健康时轮询降为 4 秒兜底并提前退出，不再每 1.5 秒整页拉取 + 重绘

## 0.11.3 — 键盘不再发送

- 输入框 `enterkeyhint` 由 `send` 改为 `enter`：手机键盘显示「回车」而非「发送」
- 移除 Enter 直接发送的逻辑，普通回车改为换行（`Ctrl/Cmd + Enter` 仍可发送，桌面端用）
- 发送只走界面上的蓝色箭头按钮
