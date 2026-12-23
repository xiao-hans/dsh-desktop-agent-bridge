# 更新记录

## 0.1.6 — bundle 激活名修复

- `cordis.patch.yml` 的 `insert.name` 是 DSH 激活 host 端时要 import 的包名，必须等于已安装包名。仓库内保持内部名 `dsh-agent-collaboration`，发布到 npm 时与 `package.json` 的 `name` 一起改写为带作用域的包名。npm 上的 `0.1.4` / `0.1.5` 缺少该改写，激活时报 `ModuleNotFoundError: Cannot find package 'dsh-agent-collaboration'`。
- `npm run check:release` 新增校验：`cordis.patch.yml` 的 `name` 必须与当前 `package.json` 的 `name` 一致。
- `docs/releasing.md` 补充：改包名时需同时改写 `cordis.patch.yml` 并重新构建。

## 0.1.5 — 客户端模块登记名修复

- 浏览器端 bundle 的 `__ModuleLoader__.load` 登记名改为构建时读取 `package.json` 的 `name`（此前在 `scripts/build.mjs` 硬编码为内部包名 `dsh-agent-collaboration`）。以带作用域包名 `@xiao-hans/dsh-agent-collaboration` 安装时，DSH `client-modules` 按**已安装包名**解析客户端模块，登记名不一致会导致客户端模块不被登记：侧边栏「Agent 协作」入口消失，插件页报 `loaded without registering "@xiao-hans/dsh-agent-collaboration" via __ModuleLoader__.load`。npm 上的 `0.1.4` 存在此缺陷。
- `npm run check:release` 新增校验：`dist/client.mjs` 的登记名必须与当前 `package.json` 的 `name` 一致。发布到 npm 若改包名，须在改名后重新 `npm run build` 再发布。
- 内部运行时标识（`PACKAGE_NAME`、插件 ID、MCP 工具名）不变；仅客户端模块登记名随安装包名变化。
- 验收：Windows + DSH Desktop `0.3.0-rc.4`（桌面端 `44.11.5`），修正登记名后插件页同步错误消失、侧边栏入口恢复，`dsh_health` / `dsh_catalog` 正常。

## 0.1.4 — DSH 0.3 模型目录迁移

- 模型目录改用 `models/catalog` RPC（DSH `0.3.0-rc.4` 起由 `@deepseek-ai/dsh-api-settings-controller` 在 `models` 命名空间发布）；宿主未导出该端点时回退到旧 `session/modelCatalog`，同一构建可同时服务 0.2.x 与 0.3.x 宿主。
- 目录返回结构仍按 `groups[].models[]`、`default.provider/model` 读取，未使用新增的 `routableProviders` 与 `failures`；会话模型选择继续使用 `session/selectModel`。
- 验收：Windows + DSH Desktop `0.3.0-rc.4`（桌面端 `44.11.5`）本地目录安装，Agent 协作面板目录加载不再报 `gateway/invocation-unavailable`；旧宿主回退路径由替身宿主单测覆盖。

## 0.1.3 — DSH 0.2.2-rc.3 兼容

- 兼容 DSH `0.2.2-rc.3`（桌面端 `44.7.0`）：`engines.dsh` 从精确 `0.2.2-rc.1` 改为 `>=0.2.2-rc.1 <0.3.0-0`，覆盖 0.2.2 的 rc.1–rc.3 及后续 0.2.x 预发布版；会话模型选择继续使用公开 `session/selectModel` RPC（rc.3 参数与返回结构未变）。
- 会话模型选择从已删除的 `sessionController.agents.selectForNextRequest`/`selectionFor` 内部接口迁移到公开的 `session/selectModel` RPC，能力探测改用 `typert.local` 注册表。

- 权限模式改为按身份显式授权：客户端策略新增 `permissionModes`（默认仅 `workspace-write`）。用户可在桌面协作设置中为受信任的客户端勾选 `danger-full-access`；只有被授权的模式才允许创建或续接会话，未授权一律返回 `UNSAFE_SESSION_PERMISSIONS`，broker 层在建会话前返回 `PERMISSION_MODE_DENIED`。其余护栏（会话归属、用户接管、工作区/能力包/模型白名单、幂等冲突、父 Agent 代审批开关）不变。

- 新增供外部 Agent 使用的标准 Skill，说明 MCP 任务分派、续聊、状态判断和真人审批转交；补充 Codex、Hermes 与 Grok Bot 的获取方式。

## 0.1.1 — DSH 插件页安装

- 支持在 DSH `0.2.1-rc.2` 的「插件 → 添加插件」填写 GitHub 仓库地址或本地目录安装；仓库追踪预构建运行文件和所打包依赖的许可文本，不要求用户批准安装时构建。
- 通过 `engines.dsh` 限定已验证的宿主版本；保留内部包名 `dsh-agent-collaboration`、插件 ID 和现有 MCP 工具名。
- 中英文文档改为插件页安装为主，区分插件页更新/卸载与旧式离线维护；从手工安装迁移时先移除旧配置层，保留状态和连接凭据，防止重复加载。
- 发布检查同时检查 Git 提交的预构建产物、许可文件与源码包内容。

## 0.1.0 — 首次开源与桌面协作

- 对外使用 DSH Desktop Agent Bridge 名称，仓库名为 `dsh-desktop-agent-bridge`；保留 `dsh-agent-collaboration` 内部包名、插件 ID 和既有工具名。
- 提供中文与英文入门、架构、贡献及安全说明，清理个人部署与验收标识。
- 在现有 DSH 桌面宿主运行任务，提供按外部身份分组的协作侧栏和授权设置。
- 支持独立客户端令牌、已有资源授权、会话归属、请求去重及同项目任务排队。
- 提供任务创建、续聊、状态读取、补充消息、取消，以及用户接管、交还和停止。
- 可选在父 Agent 聊天转交原生审批与问题，按客户端默认关闭；只允许一次批准、拒绝或合法问题答案。
- 收紧未知提交的原生日志关联、停止后的项目队列释放、关闭期间的操作拒绝，以及资源撤销后的交互转交范围。
- Windows + DSH `0.2.1-rc.2` 已验证原生桌面执行、同会话两轮对话、协作 UI、用户控制、父 Agent 提问和允许/拒绝审批。父 Agent 真人聊天往返仅由 Codex 完成；Grok/Hermes 的该功能已做接口和跨身份拒绝检查，未做真人往返。其他系统和 DSH 版本未确认兼容。
