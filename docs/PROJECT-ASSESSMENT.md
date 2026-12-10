# 《我的花园世界》项目评估

评估日期为 2026-12-10（北京时间）。源码基线为 `xLangv/mygardenworld` 的 `main`，提交 `0b8c1bf488a6973a4b2fc96021377a06a4806458`，与本次查询的远端 `main` 一致。本文用 **已确认** 标记源码或执行结果支持的结论，用 **条件判断** 标记依赖外部前提的推论，用 **待验证** 标记当前缺少证据的事项。测试使用本地数据或仓库自带测试替身。

## 结论

- **已确认** Windows 是现有发布目标，路线是先静态构建 Web 控制台，再嵌入 Go 守护进程。Windows 本机运行和升级仍需验收。
- **已确认** 项目只接入 iOS 和支付宝渠道。下载或自行编译 Windows 程序不会增加抖音账号入口。
- **条件判断** 可以复用上游发布工作流模板。fork 有独立的 Actions 状态和 Release，安装与更新来源也需要明确。重新分发前应先解决上游授权和依赖审计告警。
- **条件判断** 抖音支持应以平台和游戏发行方提供的正式授权入口为立项门槛。获取小游戏平台身份、登录该游戏账号、获准调用游戏业务及自动化是三项分别需要验证的能力。

## 1. 架构与调用链路

技术栈由 Go 1.27.3、Cobra、ConnectRPC、Protobuf、WebSocket 和 modernc SQLite 组成。Web 侧用 Node.js 22、pnpm 10、Next.js 16.4、React 19、TypeScript、Tailwind CSS 4、ESLint 和 Vitest。Go 版本取自 `go.mod` 与 `AGENTS.md`，README 和 `.tool-versions` 仍写 1.27.2。 [go.mod](../go.mod) · [开发规范](../AGENTS.md) · [前端依赖](../web/package.json) · [CI](../.github/workflows/ci.yml)

| 区域 | 职责及关键入口 |
| --- | --- |
| 守护进程与 Web | `cmd/gardend` 负责 CLI、HTTP 服务、数据库、后台服务和关闭流程。Next.js 静态导出，发布时由 `internal/webui` 嵌入。 [serve.go](../cmd/gardend/serve.go) · [next.config.ts](../web/next.config.ts) · [webui.go](../internal/webui/webui.go) |
| 命令 API | `proto/mygardenworld/v1` 定义接口，`gen/` 和 `web/src/gen/` 分别承载 Go 与 TypeScript 生成代码。Connect 处理登录、账户增删、启停、策略写入、管理和通知。认证与所有权检查覆盖本地系统用户和游戏账号的映射。 [Proto](../proto/mygardenworld/v1) · [handlers.go](../internal/apiserver/handlers.go) · [services.go](../internal/apiserver/services.go) |
| 工作区读模型 | 浏览器打开 `/api/workspace`，发送带访问令牌的 Protobuf 握手。服务检查协议版本和令牌，返回账户列表、快照与增量、日志分页和扫码进度。读模型复用现有 Runner 状态，游戏会话由 Runner 持有。 [workspace-client.ts](../web/src/lib/api/workspace-client.ts) · [workspace_socket.go](../internal/apiserver/workspace_socket.go) · [workspace_read_model.go](../internal/apiserver/workspace_read_model.go) |
| 游戏接入 | `internal/babigame` 封装渠道配置、授权、启动会话、HTTPS 和游戏 WSS、心跳、RPC 封包与响应。`clientproto` 与 `clientrpc` 提供类型与调用门面。 [platform.go](../internal/babigame/platform.go) · [login.go](../internal/babigame/login.go) · [client.go](../internal/babigame/client.go) · [协议记录](../internal/babigame/doc.go) |
| 状态、计划与执行 | `state` 消费游戏命名空间碎片并提供类型化视图。规划器从状态、策略、目标和库存账本生成 `PlannedOp`。`runner` 管理账号会话、同步、实际 RPC、结果应用、事件、节流和恢复。架构测试约束依赖方向。 [state](../internal/state) · [planner.go](../internal/automation/planner.go) · [loop.go](../internal/runner/loop.go) · [架构测试](../internal/architecture) |
| 持久化与辅助服务 | `store` 管理用户、账号、会话、策略、设备身份、日志和事务。`notification` 管通知，`redeem` 管兑换、来源同步及联邦推送，`outbound` 约束公共出站请求。`updater` 获取 GitHub Release。 [store](../internal/store) · [通知](../internal/notification) · [兑换](../internal/redeem/service.go) · [出站](../internal/outbound/http.go) · [更新](../internal/updater/updater.go) |
| 开发辅助 CLI | `gardencap` 是协议观察工具，`gardencatalog` 用于生成目录及协议产物。日常运行入口是 `gardend`。 [cmd](../cmd) · [Makefile](../Makefile) |

**添加账号到执行任务。** Web 发出 Connect 命令。以 iOS 的 `CreateAccount` 为例，服务先验证用户、渠道、配额及游戏身份，再保存账号、初始策略与会话，随后尝试启动自动化。支付宝账户由单独的扫码协调器完成授权和绑定。账号添加可能触发连接及后续执行，验收环境应使用现有测试替身。 [services.go](../internal/apiserver/services.go) · [alipay_login.go](../internal/apiserver/alipay_login.go) · [manager.go](../internal/runner/manager.go)

**调度与恢复。** 每账号 Runner 运行串行决策循环，常规间隔约 4 秒，部分事件会唤醒循环。规划器按状态、资源与策略筛选候选操作，执行层在发送前再检查维护状态、账号保护和请求节流。竞赛依赖当期花盟成员证据，消耗型操作受资源门槛约束，批次可在安全结果边界重新规划。游戏响应经 RPC 适配写回内存状态并生成结构化事件。断连优先恢复现有会话，重试受退避和账号风险状态限制。会话失效后按渠道处理重新授权，维护模式等待连接和在途操作收敛。账号删除先持久化意图，再由后台清理。 [loop.go](../internal/runner/loop.go) · [operation_executor.go](../internal/runner/operation_executor.go) · [request_pacing.go](../internal/runner/request_pacing.go) · [reconnect.go](../internal/runner/reconnect.go) · [maintenance.go](../internal/runner/maintenance.go) · [account_deletion.go](../internal/runner/account_deletion.go)

**功能和配置。** 控制台有基础、花园、订单、花盟、活动、仓库、统计、日志八个工作区。现有计划覆盖种植、收获、浇水、订单、任务奖励、花盟和竞赛等，活动范围含花笺集芳和莳花纪闻。另有兑换码、个人通知和本地用户管理。默认策略受游戏状态和进度约束，能在 UI 保存设置不代表能执行。全局运行选项由 CLI flags 和少数环境变量提供，账号策略作为严格的 Protobuf JSON 保存在数据库中，导入、导出和复制以整份当前版本策略为单位。SQLite 使用 WAL、单写连接、只读连接池和事务式 `PRAGMA user_version` 迁移，当前 schema v20。 [开发规范](../AGENTS.md) · [automation](../internal/automation) · [policy_service.go](../internal/apiserver/policy_service.go) · [db.go](../internal/store/db.go) · [migrations.go](../internal/store/migrations.go)

## 2. 抖音小游戏渠道

| 渠道 | 已确认的授权与会话 |
| --- | --- |
| iOS | 用户提交游戏用户名、密码。适配层执行渠道专用登录和游戏会话初始化，账号凭据可供后续授权恢复。 [login.go](../internal/babigame/login.go) · [services.go](../internal/apiserver/services.go) |
| 支付宝 | 用户扫码，协调器短期保存进度并轮询授权，后端经支付宝与游戏相关服务建立游戏会话。账号创建 API 明确要求走 `StartAlipayLogin`，UI 无手工游戏用户名步骤。 [alipay.go](../internal/babigame/alipay.go) · [alipay_login.go](../internal/apiserver/alipay_login.go) · [添加账号 UI](../web/src/features/account-workspace/add-account-dialog.tsx) |
| 抖音 | 当前不可用。渠道白名单、配置分派、Protobuf enum 和添加账号 UI 均只接入前两种渠道。源码检索亦未发现抖音接入实现。 [platform.go](../internal/babigame/platform.go) · [channel.proto](../proto/mygardenworld/v1/channel.proto) · [添加账号 UI](../web/src/features/account-workspace/add-account-dialog.tsx) |

**公共边界。** 两条现有路径都汇合到游戏 `Session`、Runner 和状态/规划层，渠道之间的包版本、服务器入口、区服、设备身份、授权状态及恢复能力各自独立。只有在发行方确认会话与业务协议契约一致，再通过授权测试或离线契约验证后，才能判定抖音是否可复用相同的状态解析、目录和 RPC。复用 UI、策略、调度框架的可能性高于直接复用游戏业务协议。 [platform.go](../internal/babigame/platform.go) · [session.go](../internal/babigame/session.go) · [login.go](../internal/babigame/login.go) · [session_recovery.go](../internal/runner/session_recovery.go)

**官方能力及门槛。** 待核查抖音开放平台小游戏登录文档中的 `tt.login`、服务端登录凭证校验、应用主体和权限要求。即便平台提供面向小游戏开发者的登录能力，仍需发行方确认该能力可授权给这个第三方 Windows 客户端，并提供目标游戏的账号映射、授权范围、会话生命周期、允许的业务 API 和测试环境。当前未取得游戏应用主体授权、官方游戏 API 说明或跨渠道账号互通依据。访问开放平台文档时云端代理返回 HTTP 403，具体接口限制、有效期及该游戏的实际接入方式待核实。没有依据承诺扫码、跨渠道登录或无人值守续期。 [抖音开放平台开发文档入口](https://developer.open-douyin.com/)

**条件判断。** 如果平台和发行方明确允许，应先形成书面接口矩阵并做离线授权原型。适配面包括渠道枚举与 Go/TS 生成代码、渠道配置与版本管理、显式授权与撤销流程、凭据类型与存量库迁移、会话过期与重新授权、账户 UI 和错误提示、兑换码渠道映射、业务契约和回归测试。如果只获得身份授权，功能范围停在获准的登录或只读能力。允许自动化和状态变更需要单独取得依据。若没有面向第三方的正式通道，暂停该渠道开发；自行运行 Windows 工具不改变平台授权要求。 [channel.proto](../proto/mygardenworld/v1/channel.proto) · [account.proto](../proto/mygardenworld/v1/account.proto) · [device_identity.go](../internal/store/device_identity.go) · [兑换渠道映射](../internal/redeem/service.go)

## 3. Windows 本地运行及发布

- **构建。** 发布脚本先运行冻结锁文件安装及 `NEXT_PUBLIC_API_URL= pnpm --dir web build`，再把 `web/out` 放入 `internal/webui/static`，最后以 `CGO_ENABLED=0 GOOS=windows GOARCH=amd64|arm64` 编译。只运行 `go build` 的干净检出能得到后端程序，完整控制台依赖前置嵌入步骤。发布成品运行时需要浏览器，无需附装 Node、Go 或独立 SQLite 服务。 [release.yml](../.github/workflows/release.yml) · [webui.go](../internal/webui/webui.go) · [go.mod](../go.mod)
- **安装与启动。** ZIP 可解包后直接运行，包内 PowerShell 安装器优先使用同目录二进制，缺失时从上游下载并校验 SHA-256。默认安装到 `%LOCALAPPDATA%\Programs\mygardenworld`，更新用户 PATH。运行 `gardend.exe serve --listen 127.0.0.1:50051 --data-dir <用户私有目录>`，首次需要通过环境提供满足密码策略的 `ADMIN_PASSWORD`。`JWT_SECRET` 未设置时每次启动随机生成，需保持会话时使用安全保存的固定值。数据库默认路径由 `os.UserConfigDir()` 决定，Go 在 Windows 上返回 `%APPDATA%`，因此默认数据位于 `%APPDATA%\mygardenworld\data`。源码注释写的是 `LOCALAPPDATA`，验收建议用显式目录。 [install.ps1](../scripts/install.ps1) · [serve.go](../cmd/gardend/serve.go) · [reset_data.go](../cmd/gardend/reset_data.go) · [Go UserConfigDir](https://pkg.go.dev/os#UserConfigDir)
- **停止、备份与恢复。** 当前启动形态是前台进程，源码捕获中断并执行关闭流程。Windows 实机验证 Ctrl+C、文件关闭及端口释放后再备份整个数据目录，至少保留 `garden.db` 与 `garden.db.key`。如目录仍有 SQLite 附属文件，也保留在同一份停机快照中。恢复时先用独立数据目录演练。升级回滚需考虑单向迁移，旧二进制可能拒绝新 schema。 [serve.go](../cmd/gardend/serve.go) · [README](../README.md) · [migrations.go](../internal/store/migrations.go)
- **更新与卸载。** 已有 `gardend update --repo xLangv/mygardenworld --dry-run` 入口。默认仓库仍为上游，fork 有成品后应使用显式仓库或自有发行配置。更新器校验资产散列并准备旧二进制备份，Windows 有延迟替换路径，需实机验证。移除程序文件及安装器添加的用户 PATH 项可卸载程序，数据目录可独立保留。`reset-data` 会删指定数据目录，只在确认位置并备份后使用。 [update CLI](../internal/updatecmd/command.go) · [更新器](../internal/updater/updater.go) · [install.ps1](../scripts/install.ps1) · [reset_data.go](../cmd/gardend/reset_data.go)
- **GitHub Actions。** CI 配置在对 `main` 的 push/PR 上测试。Release 使用 `v*` 标签触发，要求 `vMAJOR.MINOR.PATCH` 且提交在 `main` 历史上。工作流构建六种平台资产，Windows 为 ZIP，生成校验文件，再在当前仓库发布。源码可复用，fork 的 GitHub API 本次返回工作流、运行和 Release 数均为 0，权限设置 API 返回 403，实际启用状态待管理员确认。发布前还应核对上游安装/更新地址、允许的 Actions 及上游授权。未检出项目级 LICENSE，GitHub 上游和 fork 的 license 字段均为空；第三方声明仅覆盖其中的组件，公开分发 fork 二进制前应取得明确许可，并保留适用声明。 [CI](../.github/workflows/ci.yml) · [Release 工作流](../.github/workflows/release.yml) · [第三方声明](../THIRD_PARTY_NOTICES.md) · [fork Releases](https://github.com/xLangv/mygardenworld/releases)

## 4. 安全与运营风险

| 领域 | 已确认的控制及剩余风险 |
| --- | --- |
| 管理员和本地会话 | 本地用户密码用 bcrypt，refresh token 只存哈希并支持轮换。Web access token 在内存，refresh cookie 为 HttpOnly 和 SameSite Strict，Secure 依赖 HTTPS 代理头。默认回环明文 HTTP，开放到局域网会扩大暴露面。保持本地绑定和默认 Origin 限制，不开启宽松 CORS 或远程调试。若以后部署代理，应验证 HTTPS、转发头信任和访问控制。 [auth_service.go](../internal/apiserver/auth_service.go) · [tokens.go](../internal/store/tokens.go) · [security.go](../cmd/gardend/security.go) · [Web 客户端](../web/src/lib/api/client.ts) |
| 游戏凭据和数据库 | 游戏账户凭据及可恢复会话使用 AES-GCM，密钥在同目录 `garden.db.key`。会话密文附带账户绑定数据。持有库和密钥的进程可以解密，数据库其他字段也可能含有个人信息。Windows 上应检查数据目录和备份 ACL，不能依赖 Unix mode 位保护。禁止把库、密钥、令牌或备份上传到仓库、云日志或发布资产。 [credentials.go](../internal/store/credentials.go) · [SQLite 打开流程](../internal/store/db.go) |
| 所有权与调试 | API 和工作区校验用户身份与账号归属，管理员的用户管理权限与游戏账号归属分开。调试写入器会保存可截断的原始 HTTP 路径、包体和 RPC 数据，截断本身不能提供脱敏保证。回环运行仍需避免使用真实账号生成调试数据，诊断只分享脱敏摘要。 [services.go](../internal/apiserver/services.go) · [workspace_socket.go](../internal/apiserver/workspace_socket.go) · [debug.go](../internal/babigame/debug.go) |
| 出站与第三方 | 游戏客户端使用 HTTPS/WSS，支付宝授权涉及支付宝及游戏相关服务，更新器访问 GitHub。可选通知和公开兑换源限制协议、目标地址及重定向，原生兑换联邦有显式受信任私网例外。消息内容、Webhook 密钥、兑换服务认证及私网出口应逐项核对。Release 的 SHA-256 依赖同一发布源，发布账户权限和工作流供应链仍需保护。 [HTTP 客户端](../internal/babigame/http.go) · [WSS](../internal/babigame/session.go) · [outbound](../internal/outbound/http.go) · [通知](../internal/notification/providers.go) · [兑换](../internal/redeem/service.go) · [更新](../internal/updater/updater.go) |
| 平台与账户 | README 将项目标记为非官方实验性原型，警告自动化可能造成限制、停号或游戏进度及资源损失。节流、资源门槛和恢复保护属于程序内部约束，平台对自动化的许可、风控判定和封禁窗口均待发行方确认。持续维护还要考虑客户端版本变更导致授权、协议及目录失效。 [README](../README.md) · [请求节流](../internal/runner/request_pacing.go) · [账号限制](../internal/runner/account_restriction.go) |

## 5. 工程验证

**环境。** 云工具显示实例正在运行，来源为当前已发布配置版本，出站允许 `storage.googleapis.com`，仅配置 SSH 入站。实际使用 Go 1.27.3、Node.js 22.24.0、pnpm 10.34.9。日常开发可用 `make dev` 启动后端与 Next.js；构建前端成品时使用同源静态导出。CI 在此基础上还包含竞态测试、Go 依赖检查、Buf 生成一致性、安全扫描和安装脚本解析。 [Makefile](../Makefile) · [CI](../.github/workflows/ci.yml)

| 检查 | 本次结果 |
| --- | --- |
| `NEXT_TELEMETRY_DISABLED=1 API_URL= make check` | 首次 Go test、vet、lint 均过，前端依赖步骤因 pnpm 默认 store 位于不可写的用户目录而中止。设置 `npm_config_store_dir=/workspace/.mygardenworld-tools/pnpm-store` 后完整通过。Go lint 为 0 issues，Vitest 21 个文件、139 项通过，ESLint、TypeScript 与 Next 静态构建通过 |
| `make test-race` | 通过，覆盖 Runner、存储、API 等现有本地竞态测试 |
| Go 模块和 Protobuf | `go mod tidy -diff` 无差异，`go mod verify` 通过。Buf 1.72.0 按官方资产散列校验后运行 lint，通过。用 CI 同版本生成器在临时源码副本生成 Go/TS，结果与仓库逐目录一致 |
| Linux 本地冒烟 | `make build` 成功。临时 SQLite 目录下内嵌登录页、JS 资源及本地管理员 Connect 登录均通过。发送 SIGTERM 后进程退出、端口释放，数据库与密钥存在 |
| Windows 交叉编译 | 使用本次前端静态导出的干净源码副本，以 `CGO_ENABLED=0` 交叉编译 amd64、arm64，文件识别为对应架构的 PE32+。无 Windows 执行环境，启动、ACL、备份恢复及安装更新流程待实机验收 |
| 安装脚本 | `sh -n scripts/install.sh` 通过。用官方散列校验后的 PowerShell 7.7.1 在 Linux 执行 CI 同款 Parser，`install.ps1` 语法通过。安装器实际执行需 Windows |
| Web 依赖审计 | `pnpm --dir web audit --audit-level high` 失败，报告 12 项（1 严重、2 高危、9 中危）。严重和高危均来自 `eslint > cross-spawn`，涉及 Windows 命令或参数注入。生产依赖范围 `--prod --audit-level high` 通过该阈值，仍有 7 项中危。此结果说明构建/开发依赖必须处置，未证明成品运行路径可触发该问题 |
| Go 漏洞扫描 | `govulncheck@v1.7.0` 已启动，访问 `vuln.go.dev/index/modules.json.gz` 被代理拒绝，扫描未完成 |
| 真实游戏与发布流水线 | `internal/babigame` 的 5 项真实游戏 E2E 因无凭据跳过。未制造发布标签或运行 Release，fork 的 Actions 与 Windows 执行留待验收 |

Web 审计对应的上游公告。 [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) · [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) · [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f)

## 6. 分阶段路线

| 阶段 | 目标 | 前置条件 | 验收标准 |
| --- | --- | --- | --- |
| 1. 工程基线 | 云端重复构建和安全检查 | 确认 fork Actions 设置，解决 pnpm store 可写路径，恢复 Go 漏洞数据库访问，确认上游再分发许可 | 新云任务完成安装及 `make check`。CI 跑完 race、Buf 和审计，修复或明确处置高危以上告警 |
| 2. Windows 本地成品 | 在独立目录运行带控制台的 Windows 包 | 可用的 x64/ARM64 实机或受信任 Windows runner，许可范围明确，测试只用本地数据 | 核对散列，验证登录、Ctrl+C、端口释放、备份恢复和卸载，记录实际数据路径与 ACL |
| 3. fork 自动发布 | 在 `xLangv/mygardenworld` 独立发布和升级 | 阶段 1–2 通过，启用 Actions，确认安装和更新只使用预期发布源 | 受控标签产生双 Windows ZIP 与 SHA-256，验证指定仓库的更新预检、升级及数据库备份回滚 |
| 4. 抖音授权评审 | 决定官方接入范围 | 平台和发行方确认第三方使用权、测试环境、授权方式与允许的 API | 留存官方依据、许可边界、测试契约及继续或停止的决策 |
| 5. 抖音最小集成 | 在批准范围内实现授权和只读验证 | 阶段 4 同意，明确会话生命周期、账号归属和协议差异 | 离线契约与授权测试环境验证登录、过期、撤销和渠道隔离。只有另获业务自动化批准后，才评审受门槛保护的写操作 |

Windows 本地成品与抖音授权核验可以并行。优先完成使用本地测试数据的 Windows 验收，再决定是否对 fork 发布，或投入该渠道的实现工作。
