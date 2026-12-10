# 抖音小游戏渠道接入专项可行性研究

调研日期为 2026-12-10（北京时间）。以 fork 的 `main` 提交 `db961354255d3d63da7438d140620ab98bbec4d6` 为文档基线，当前检出与该提交文件树一致。业务源码与上游 `main` 的 `0b8c1bf488a6973a4b2fc96021377a06a4806458` 一致。本次仅核查源码、公开证据和本地测试。 [整体评估](PROJECT-ASSESSMENT.md) · [开发规范](../AGENTS.md) · [上游源码基线](https://github.com/SilkageNet/mygardenworld/tree/0b8c1bf488a6973a4b2fc96021377a06a4806458)

## 决策摘要

| 问题 | 当前结论 |
| --- | --- |
| 现有项目能直接登录抖音账号吗？ | **不能。** 渠道表、UI、API、Runner 和数据库只接受现有两条渠道。上游维护者公开报告过协议验证，该验证没有作为受支持功能发布。 [platform.go](../internal/babigame/platform.go) · [channel.proto](../proto/mygardenworld/v1/channel.proto) · [上游 #112 结论](https://github.com/SilkageNet/mygardenworld/issues/112#issuecomment-5675666028) |
| 能通过官方互通复用 iOS 或支付宝渠道吗？ | **尚无发行方证据。** 需确认抖音原角色是否能在现有项目实际使用的 iOS 账号密码入口或支付宝扫码入口登录，并保持同一角色、区服及所需资产。同手机号、同显示名或新建同名角色不足以证明互通。 [iOS／支付宝的入口约束](../internal/apiserver/services.go) · [支付宝账户绑定](../internal/apiserver/alipay_login.go) |
| 能为普通玩家做第三方 Windows 授权吗？ | **目前不具备立项条件。** 有协议可复用的线索，仍缺少针对本游戏、允许第三方客户端使用的首次授权、撤销和失效后重授权路径，以及业务接口使用范围。未查到像现有支付宝流程那样已经验证的独立授权入口。 [上游 #112 结论](https://github.com/SilkageNet/mygardenworld/issues/112#issuecomment-5675666028) |
| 现在投入什么？ | 先由玩家向游戏官方客服确认原角色互通或迁移条件。若无可复用入口，由发行方或其授权合作方确认开放接口及测试资格。满足门槛后，由 fork 维护者实现最小只读集成，再单独评审自动化。 |

## 1. 证据与检索范围

- **源码。** 已读项目评估及规范，并沿 Web 账户入口、Connect、渠道配置、游戏会话、持久化、Runner 和状态/计划模块核对渠道边界。SQLite 中 `accounts`、`login_device_identities` 以及兑换码相关表存在渠道约束。只修改 Web 渠道选择或替换配置无法通过这些边界。 [添加账号 UI](../web/src/features/account-workspace/add-account-dialog.tsx) · [账户 API](../internal/apiserver/services.go) · [Runner](../internal/runner/lifecycle.go) · [数据库迁移](../internal/store/migrations.go)
- **上游记录。** GitHub API 分页读取 59 条 Issue、119 条 PR 的标题和正文、105 条 Release 记录（`v0.0.1` 至最新 `v1.1.12`），并核对相关记录和 #112 的全部 5 条评论。关键词包括抖音、Douyin、Toutiao、字节跳动、互通、绑定、迁移和跨渠道。仓库元数据为 `has_discussions=false`，GraphQL 公共 Discussions 计数为 0。未在版本记录和当前源码中发现抖音功能发布或经发行方确认的互通方案。检索只覆盖当时可访问的公开记录。 [Issues](https://github.com/SilkageNet/mygardenworld/issues) · [Pull Requests](https://github.com/SilkageNet/mygardenworld/pulls) · [Releases](https://github.com/SilkageNet/mygardenworld/releases)
- **上游 #112。** 维护者在 2026-09-15 公告称，客户端授权后验证了游戏登录、网关、WebSocket、恢复游戏会话及利用当时仍有效的渠道授权重新登录并读取状态。维护者未验证独立扫码或长期续期，Issue 以 `not_planned` 关闭。#114 的账户生命周期 PR 也明确未实现抖音渠道。后续 #172 的支付宝版本与恢复更新说明了现有渠道自身的维护工作。上述结果是维护者公开自述，本次未复现。 [#112 结论](https://github.com/SilkageNet/mygardenworld/issues/112#issuecomment-5675666028) · [PR #114](https://github.com/SilkageNet/mygardenworld/pull/114) · [PR #172](https://github.com/SilkageNet/mygardenworld/pull/172)
- **官方资料可达性。** 两个指定页面及 `tt.login` 页面通过当前云端访问均在代理 CONNECT 阶段返回 403。另尝试抖音开放平台其他入口、游戏服务域名官网候选、商店入口及通用网页检索，均被代理阻断。GitHub 的游戏名加互通、绑定、迁移检索未提供可归属发行方的说明。GitHub 上字节跳动公开 Go SDK 的 README 可读取，确认它是 OpenAPI SDK，未提供本游戏账号授权、互通或第三方游戏 API 的证据。平台文档和发行方公告覆盖仍有限。 [小游戏登录凭证校验](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/server/log-in/code-2-session/) · [全平台运营 SDK](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/operation1/agreement-and-norms/full-platform-operation-sdk/platform-operation-sdk) · [小游戏 tt.login](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/api/open-capacity/login/tt-login) · [字节跳动 OpenAPI Go SDK](https://github.com/bytedance/douyin-openapi-sdk-go)

## 2. 官方授权与互通需要分别核验

下表按用途解释三类能力。因官方页面此次不可达，具体参数、适用主体、标识范围、有效期、权限审批和可用平台均留待官方原文或客服答复确认。

| 能力 | 可以用来回答的问题 | 对本游戏仍需确认 |
| --- | --- | --- |
| 小游戏容器登录及服务端凭证校验 | 应用内登录与该应用服务端如何确认玩家身份。待核查官方 `tt.login` 和 `code2session` 契约 | 发起方是否必须处于该小游戏容器，校验服务由哪个应用主体控制，凭证的应用范围、权限、有效期、重用与撤销规则。即使能够确认平台身份，仍需要发行方把它映射为游戏角色并授权交给外部客户端 |
| 抖音开放平台对第三方应用的授权 | 第三方应用能否按已审批的范围取得抖音用户授权 | 是否允许这种 Windows 应用接入，以及授权范围是否明确覆盖此款游戏的身份映射与游戏会话。通用用户授权、开放平台 SDK 或其他应用取得的用户标识均不足以证明可以登入已有游戏角色 |
| 全平台运营 SDK 或发行方账号系统 | 开发者能否在其应用体系内建立跨端账号关系 | 文档对小游戏和原生 APP 的适用条件、应用归属及部署要求，此游戏是否已启用，现有抖音角色是否纳入，是否允许绑定/解绑、双端登录或迁移至 iOS/支付宝，以及付费、资产与进度的保留范围 |

**角色权限。** 普通玩家可以在发行方提供的入口完成自己的登录、同意或取消授权，并通过官方客服查询账号互通。应用开发者权限绑定平台审核的应用及其权限范围。本游戏的会话签发、角色映射和游戏接口权限由游戏方掌握。个人开发者给自己的应用开通通用抖音登录，仍需平台和发行方确认能否接入目标游戏。正式 Windows 路径需要发行方公开提供或书面授权客户端使用，并明确用户授权、接口范围、会话失效和撤销规则。开发者侧凭据应由授权主体服务端管理。 [小游戏服务端登录文档入口](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/server/log-in/code-2-session/) · [开放平台 SDK](https://github.com/bytedance/douyin-openapi-sdk-go)

**互通验收。** 客服说明应明确原渠道和目标渠道、存量角色条件、目标区服、绑定后原入口是否保留、进度/资产/付费记录是否完整、是否一次性迁移以及能否撤销。若官方确认可以登录两端，先在官方客户端核对同一角色与区服，可用玩家本地对照完成，无需把角色标识发给本项目。若目标入口只有当前项目未实现的登录方式，即使官方账号能互通，项目仍需相应授权适配。账号跨端登录与授权自动化是独立条件。 [现有入口](../web/src/features/account-workspace/add-account-dialog.tsx) · [项目风险说明](../README.md)

## 3. 现有渠道的授权和会话边界

| 层 | iOS | 支付宝 |
| --- | --- | --- |
| 首次授权 | `CreateAccount` 调用身份探测，`PerformLoginWithPassword` 把渠道登录结果转成游戏登录，再进入公共会话初始化 | `StartAlipayLogin` 启动按系统用户隔离的短时扫码流程。进度从工作区 WS 返回，`LoginWithWebGrant` 完成渠道授权到游戏登录的转换，再进入公共会话初始化 |
| 身份与保存 | 系统用户、渠道、游戏账号标识用于定位本地绑定和设备身份。游戏密码加密保存，重授权仅面向对应 iOS 账号 | 授权返回的用户标识用于关联本地账号，保存加密的支付宝渠道授权。重新扫码必须匹配原账号，重授权保持该账号的启用或暂停意图 |
| 重连与新认证 | `connectStoredOrFresh` 尝试用缓存的游戏会话恢复，并检查持久设备身份。确需新认证时才用保存的密码，经保护状态与预算约束进入登录分支 | 同样复用缓存恢复。需要新认证时尝试仍可用的渠道授权。渠道授权无效时由用户重新扫码。此能力依赖支付宝渠道流程 |
| 公共会话 | 两条路径通过 `FinishLoginWithGameLogin` 读取游戏网关的区服和会话信息，统一为 `Session`。Runner 建立游戏 WSS、处理同步和账号保护，再将事实供状态及规划层使用 | 工作区 WebSocket 使用的是本地系统访问令牌。它与上游游戏 WSS 是两条独立连接，用户登录 Web 控制台不会产生渠道授权 |

[登录收敛点](../internal/babigame/login.go) · [iOS 身份探测](../internal/apiserver/account_identity.go) · [支付宝适配](../internal/babigame/alipay.go) · [扫码管理](../internal/apiserver/alipay_login.go) · [iOS 重授权](../internal/apiserver/account_reauthentication.go) · [凭据加密](../internal/store/credentials.go) · [Runner 恢复](../internal/runner/lifecycle.go) · [工作区 WS](../internal/apiserver/workspace_socket.go)

会话恢复检验当前的**游戏会话**能否继续。重新登录需要仍有效的**渠道授权**，首次登录还需要玩家完成正式授权。上游 #112 的结果支持继续评估前两者的技术复用，但没有说明独立 Windows 首次授权、长期续期或玩家撤销后的行为。错误或过期状态应降为等待用户重新授权，网络故障与会话拒绝也应分别处理。 [上游 #112](https://github.com/SilkageNet/mygardenworld/issues/112#issuecomment-5675666028) · [重连流程](../internal/runner/reconnect.go) · [恢复保护](../internal/runner/session_recovery.go)

## 4. 有正式授权时的最小改动面

| 分类 | 模块 | 最小需求与验收 |
| --- | --- | --- |
| 原样复用基础设施 | 本地系统登录、用户隔离、配额事务、工作区 WS 框架、政策存储、日志和通知框架 | 保留现有所有权和维护门槛。沿用加密设施，但新授权数据的用途、保留期及删除策略按官方契约定义 |
| 优先复用并验证协议 | `babigame` 的公共游戏会话、网关/WSS 客户端、心跳与请求门面 | 以官方允许的测试身份验证真实渠道及区服映射、断线恢复、重复登录及错误分类。若只获签发令牌或一种不同的只读 API，应以正式 API 为边界，相应读模型可能需要新适配 |
| 按接口语义复用业务 | `state`、`automation`、执行器、工作区查询与目录 | 先验证只读命名空间、角色范围、解锁条件、枚举和目录是否一致。规划器可在离线或获准测试状态上用原逻辑验证。受渠道影响的兑换码、活动、商品与消耗应逐项验证，默认关闭未经验证或未获授权的操作 |
| 必须补充渠道身份与授权 | `platform.go`、登录适配、API／工作区授权状态、Web 新渠道入口 | 按官方契约实现首次授予、新授权替换、过期、取消、拒绝及撤销路径。保留用户和账号隔离，防止绑定到错误角色。获取合法授权前无需抽象新的登录框架，也没有依据预设扫码 |
| 必须修改渠道接纳和迁移 | Protobuf 渠道 enum 与生成代码、Go/TS 映射、账户和设备身份的 SQLite CHECK、Runner 渠道分派、硬编码 UI 标签 | 编写顺序迁移和旧库保留测试，自生成 Go/TS。明确区分授权与游戏会话，按需扩展存储。兑换码可延后，但必须显式拒绝未知渠道，不能默认显示成 iOS 或支付宝 |
| 需要验证并补齐安全生命周期 | 会话缓存、重试预算、撤销、停机与暂停、诊断 | 测试冷启动、短时断网、服务端判定会话失效、渠道授权失效、异地登录、用户撤销和账号归属不匹配。验证失败时停止相关请求并保留用户暂停意图，日志与产物不携带授权数据 |

[状态](../internal/state) · [计划器](../internal/automation/planner.go) · [执行循环](../internal/runner/loop.go) · [渠道与设备身份](../internal/store/device_identity.go) · [账号和会话](../internal/store/db.go) · [迁移](../internal/store/migrations.go) · [兑换映射](../internal/redeem/service.go) · [API schema](../proto/mygardenworld/v1/channel.proto) · [构建与生成约定](../AGENTS.md)

## 5. 方案对比

成本为相对判断，基于当前源码改动面与外部依赖，未估算工期。账号风险按拟使用方式比较，不代表发行方承诺。

| 方案 | 实现条件及当前状态 | 开发／维护成本 | 技术和账号风险 |
| --- | --- | --- | --- |
| 使用官方账号互通或绑定，再走现有 iOS／支付宝入口 | 官方确认存量角色互通，目标认证方式与现有入口一致。当前未证实 | 低／低，优先做人工官方核验 | 最大不确定性是区服和角色是否一致。若使用项目自动化，仍需核对平台规则及授权 |
| 官方一次性迁移至现有渠道 | 客服列出明确适用条件，玩家接受影响且确认迁移后入口可用。当前未证实 | 低／低，主要成本在官方人工流程 | 迁移可能不可逆，需优先确认资产、付费、区服和原抖音入口。自动化风险与迁移资格分别核验 |
| 发行方授权独立 Windows 客户端 | 平台与发行方确认接入方式、合法授权和会话生命周期，提供接口契约与测试环境。当前未具备 | 中高／中高，涉及授权、迁移、Runner、UI、渠道版本与回归 | 身份和区服错配、失效处理、换版及接口差异是主要风险。落地范围应以只读验收起步，写操作须获得明确权限 |
| 发行方提供官方桌面端、网页端或正式合作入口 | 必须支持该抖音原角色和所需使用范围。当前未核实是否存在 | 低／低，可能无需改造此仓库 | 依赖官方产品能力。官方支持手动游玩本身不能推导可接入此项目或可无人值守 |
| 保持当前官方抖音入口，暂缓集成 | 玩家继续使用已知可用的官方客户端 | 无新增开发／维护 | 继承日常官方使用的风险范围，无法在此项目管理该账号。作为获取授权证据前的默认选择 |

上游已明确把依赖抓包、修改客户端或非正式授权流程的方案排除在支持计划之外。本研究仅采纳其公开结论作为协议复用线索。 [上游 #112](https://github.com/SilkageNet/mygardenworld/issues/112#issuecomment-5675666028)

## 6. 所需非敏感信息与推荐实施方

| 由谁确认 | 所需信息 | 决策依据 |
| --- | --- | --- |
| 玩家提供公开信息 | 抖音内游戏详情的公开分享入口或准确名称、可见运营主体、官方客服入口。可提供脱敏后的设置页菜单名称，例如是否出现绑定、账号中心、跨端登录、转服。客服答复可只给公开链接或去除玩家标识后的文字 | 锁定游戏和渠道，获得发行方可核对的账号政策 |
| 玩家确认使用目标 | 是否必须保留原角色、区服与全部资产，是否接受在官方客户端手动再次授权，是否接受一次性迁移，实际需求是手动桌面使用、只读管理还是已授权自动化 | 决定互通、迁移、独立授权哪条路能满足目标 |
| 游戏发行方及平台确认 | 面向该小游戏的公开互通规程，目标入口及支持渠道。若考虑开发，确认第三方 Windows 使用资格、正式接口、授权与撤销规则、测试环境及允许的操作范围 | 形成可核验的继续或停止决策 |
| fork 维护者实施 | 取得正式依据后，先做无真实玩家凭据的离线契约测试，再用发行方授权的测试环境验证首次授权、目标角色读取、恢复及撤销 | 只有只读验证完成并明确得到业务操作授权，才评审自动化 |

咨询客服可询问：“我的角色从抖音小游戏创建。是否有官方方式登录同一角色到 iOS App 或支付宝小游戏？若支持，请说明目标登录入口、存量角色和区服要求、数据保留范围，以及绑定或迁移是否可撤销。另请问是否有面向第三方 Windows 客户端的正式登录或合作接口？”公开交流只需要产品入口和脱敏政策说明。不要发送密码、短信码、授权二维码、登录 code、token、账户标识、订单号或原始网络日志。

**推荐顺序。** 优先核实官方互通，确认现有登录入口确实对应同一角色时走低成本复用。若没有互通路径，仅在发行方或获授权合作方提供正式 Windows 接入时继续工程评估。最小验收是测试身份的首次授权、正确角色和区服读取、重启恢复、过期、撤销和误绑拒绝，并保持自动化关闭。当前缺少上述外部确认，保持项目渠道代码原状。

## 附录　验证边界

本次检查了上游记录、源码和资料可达性。使用 Go 1.27.3 运行 13 项现有定向测试（另含表驱动子用例），全部通过，覆盖支付宝扫码及账号隔离、设备身份、会话加密与恢复预算。 这些结果只覆盖现有实现，未验证抖音实号、官方授权或跨端角色。未使用真实玩家凭据或运行真实游戏请求。 [支付宝适配测试](../internal/babigame/alipay_test.go) · [扫码协调测试](../internal/apiserver/alipay_login_test.go) · [会话恢复测试](../internal/runner/session_recovery_test.go) · [恢复预算测试](../internal/runner/verified_recovery_test.go) · [存储测试](../internal/store/db_test.go)
