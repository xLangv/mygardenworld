# 《我的花园世界》Windows 本地技术选型

调研日期为 2026 年 12 月 10 日。目标是在个人 Windows 电脑上辅助操作玩家已有的**抖音小游戏角色**。按已确认的渠道隔离前提，抖音、支付宝和 iOS 各自拥有独立角色。人工登录可接受。这里的「本地」指识别、任务状态和调度留在电脑上，官方游戏仍需联网。

## 结论

**采用混合架构，保留 `mygardenworld` 作为研究与管理文档所在仓库，为抖音原角色独立验证官方客户端画面路径。** 首选玩家在受支持的官方抖音入口人工登录并进入原角色，Windows 侧用局部模板匹配、按需中文 OCR 和确定性状态机提供屏幕助手。先交付基于脱敏截图的识别与提醒，随后验证官方入口的可见画面。只有发行方和平台规则明确允许拟执行的自动操作，才启用对应输入，并逐次核验操作结果。若只能在手机上的官方抖音进入原角色，可评估获允许的有线投屏，将识别和调度留在 Windows 上，游戏仍在手机运行。

**未发现能直接满足全部需求的成熟方案。** `mygardenworld` 有 Windows 发布物和最完整的游戏业务，但发行版只接 iOS 和支付宝。GardenWorldAuto 是 Android 原型，触控锁定官服独立包名，模型调用也没有消费截图。Gitee 的 AutoJs 项目确实以抖音为目标，源码能佐证部分订单路径，但缺模板资产、覆盖面窄，且尚无端到端可用性或操作许可证据。三者分别提供业务规则、Android 机制和抖音画面流程的设计参考。 [mygardenworld 发布](https://github.com/SilkageNet/mygardenworld/releases/tag/v1.1.12) · [GardenWorldAuto 源码](https://github.com/wzlggg/GardenWorldAuto/tree/05191c8da0485ce5f94255f700ce67f632ec88e8) · [Gitee AutoJs](https://gitee.com/heng_fei/my-garden-world-autojs)

## 1. 指定项目横向对比

提交和日期来自各仓库默认分支快照，提交数为本次所查默认分支的可达历史。发布物用 GitHub Release API 核对。公开可读代码与获得修改、移植或再分发许可是两件事。未发现项目级许可的仓库仅作设计研究，代码和资源移植须先取得授权。 [GitHub 关于仓库许可](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)

| 项目与维护 | 实现、渠道及登录 | Windows、完整度和复用判断 |
| --- | --- | --- |
| **SilkageNet/mygardenworld** · `0b8c1bf` · 10 月 30 日 · 335 提交 · 最新 `v1.1.12` | Go `gardend` 聚合游戏 HTTP/WS 会话、游戏状态、计划器和执行器，SQLite 保存配置与运行记录，Connect 和 Protobuf WebSocket 服务内嵌 Next.js 控制台。iOS 用游戏账号密码，支付宝通过扫码绑定，支持游戏会话恢复。渠道枚举与配置只接受 iOS、支付宝。业务由状态和 RPC 驱动，涵盖种收浇水、居民/顾客订单、公会、赛事和已实现活动。 | 完整应用源码、测试和跨平台发布流程。正式 Windows x64／ARM64 ZIP 约 13.8／12.9 MB，内嵌静态前端，运行无需另启 Node。未发现整仓许可证，第三方声明仅覆盖对应部件。可参考资源门控、串行任务和日志设计，现有协议执行和会话层不能为原抖音角色提供产品入口。 [提交](https://github.com/SilkageNet/mygardenworld/commit/0b8c1bf488a6973a4b2fc96021377a06a4806458) · [渠道源码](../internal/babigame/platform.go) · [登录服务](../internal/apiserver/services.go) · [支付宝扫码](../internal/apiserver/alipay_login.go) · [发布流程](../.github/workflows/release.yml) · [第三方声明](../THIRD_PARTY_NOTICES.md) |
| **wzlggg/GardenWorldAuto** · `05191c8` · 5 月 28 日 · 7 提交 · 无公开 Release | Kotlin／Compose Android APK，系统录屏、端侧模型、无障碍手势和协程循环。官服包 `cn.lbwdhysj.gf` 写死，游戏由玩家另行进入。源码没有游戏登录或抖音渠道适配。 | 有可审查应用和 Gradle/CI 配置，模型外置，未见测试源文件、项目许可证或可验证构建产物。Windows 可作安卓开发宿主，应用运行依赖 Android，ARM ABI 与模型运行时还会约束模拟器。只参考系统录屏、分层和用户授权思路。 [提交](https://github.com/wzlggg/GardenWorldAuto/commit/05191c8da0485ce5f94255f700ce67f632ec88e8) · [构建配置](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/build.gradle.kts) · [发布](https://github.com/wzlggg/GardenWorldAuto/releases) |
| **weiweirj/wdhysj_auto_game** · `1442ae5` · 4 月 16 日 · 3 提交 | 仓库只有 Readme，声称支持播种、浇水、收获、广告加速、主线、动物事件和订单，指向外部网站。渠道、授权、识别、调度、真实数据处理方式和所谓独立版均无公开实现可查。 | 无可审查源码、项目许可证或 Release。Windows 浏览器能访问站点的可能性无法证明本地业务运行。Fork `pakhoyy` 默认 HEAD 相同。 [仓库快照](https://github.com/weiweirj/wdhysj_auto_game/tree/1442ae5165d2c22a551d1c185d0cf5290ab50caa) · [Fork](https://github.com/pakhoyy/wdhysj_auto_game) |
| **wegod286/MyFlower-release** · `2cc3521` · 8 月 21 日 · 1 提交 | 仓库只有 README。发布者描述支付宝「玩一玩」网页用户先登录，Chrome／Edge 扩展向游戏 iframe 注入脚本，使用游戏内部接口，声明有收花、补种、浇水、订单等。源码、清单、调度、网络与隐私声明均无法独立验证。 | 扩展设计适合 Windows 浏览器，但目标为支付宝站点。此次查询公开 Releases 为空，未找到所述 ZIP／校验文件，无可验证安装包或项目许可证。 [仓库快照](https://github.com/wegod286/MyFlower-release/tree/2cc3521a8e47e7c200c800d774457a41bf826802) · [Releases](https://github.com/wegod286/MyFlower-release/releases) |
| **JoenHune/garden-world** · `f08d97c` · 4 月 12 日 · 18 提交 | Python CLI，Playwright 用于小红书搜索与扫码登录，具备兑换码解析、交叉校验、定时和微信推送。调度对象是信息抓取与推送，登录属于小红书／推送渠道，无游戏登录、截图控制或代输兑换码。 | 源码、测试和 `pyproject.toml` 可查，许可为 MIT-0。Python 和 Playwright 可在 Windows 安装，仓库的 Shell 运维脚本需用相应环境或换入口。可复用独立解析/调度代码，但与抖音游戏控制无直接接口，首版无需引入浏览器常驻进程。 [源码](https://github.com/JoenHune/garden-world/tree/f08d97cd0af0085ab9a14b49dd7e7e57476ea7ea/src/garden_world) · [定时器](https://github.com/JoenHune/garden-world/blob/f08d97c/src/garden_world/scheduler.py) · [许可证](https://github.com/JoenHune/garden-world/blob/f08d97c/LICENSE) |

现有 Go 计划器虽不直接发网络请求，输入仍是从游戏协议投影的权威 `state.State`，输出 `PlannedOp` 对应现有业务执行契约。视觉观测只有局部画面与时间戳，重接执行器前必须处理静态画面、未知余额、陈旧观测和动作结果不明。适合重建或经授权提取的是「先判断条件，再发单个动作，再核验」的业务规则。直接把视觉数据填进现有游戏状态会让缺失信息看起来像确定事实。 [计划器](../internal/automation/planner.go) · [操作类型](../internal/automation/types.go) · [四秒循环](../internal/runner/loop.go) · [执行门控](../internal/runner/operation_gates.go)

## 2. GardenWorldAuto 源码验证

### 人工登录后的实际链路

| 环节 | 可在源码确认的行为 | 对官方抖音小游戏的含义 |
| --- | --- | --- |
| 人工登录 | `MainActivity` 管模型、录屏授权与运行按钮，未实现游戏账号登录。MediaProjection 授权仅是用户同意系统采集画面。 | 正常登录与进入原角色仍由玩家在官方抖音完成。工具没有证明自己能识别已登录、原角色或目标游戏。 [MainActivity](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/MainActivity.kt#L72) |
| 截图 | `ScreenCaptureManager` 调用系统权限界面，经 MediaProjection、VirtualDisplay、ImageReader 取帧。UI 启动初始化前固定等 1.5 秒，未与授权回调同步。取投影在 Activity 中，源码未找到启动声明的 `AutoPlayService` 接入点，也未见投影事件回调注册。 | 普通可见表面在 OS 和应用允许时理论可采集。Android 14+ 对此目标 SDK 的前台服务、用户授权和回调生命周期有明确要求，当前链路需验证。目标小游戏在具体版本的可采集性没有实测，黑屏或保护表面应停止。 [ScreenCaptureManager](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/vision/ScreenCaptureManager.kt#L47) · [前台服务](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/service/AutoPlayService.kt#L48) · [Android MediaProjection](https://developer.android.com/media/grow/media-projection) |
| 识别 | `analyzeGameScreen(bitmap)` 收到 Bitmap 后，只把文本提示词传给 `generateResponse(prompt)`。解析仅提取屏幕类型与数字，互动元素、任务和通知三个数组恒为空。节点树遍历主要记录可见节点，未补齐视觉状态。 | 当前推理与实际画面断开，即便拿到截图并成功运行模型，也不能据此判断游戏状态。主界面上以待办数组为前提的收获、浇水和施肥分支无法由该解析结果触发。 [推理与解析](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/ai/GemmaInferenceEngine.kt#L247) · [主界面决策](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/automation/GameAutomationEngine.kt#L214) |
| 操作 | 无障碍服务 XML 只订阅 `cn.lbwdhysj.gf`，Kotlin 再用相同包名判断前台。点击首先检查 `isGameForeground` 再发手势。多处业务动作使用固定像素坐标。 | 抖音宿主窗口不满足所声明的目标前台条件。即便获得 Android 无障碍权限，也不能从改包名推导可用性，仍欠缺目标画面辨识、坐标映射、失焦拦截、动作确认和平台许可。 [服务配置](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/res/xml/accessibility_service_config.xml) · [前台检查](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/service/GardenAccessibilityService.kt#L22) · [点击检查](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/service/GardenAccessibilityService.kt#L116) |
| 调度与业务完整性 | 协程循环为截帧、推理、分派、等待，默认间隔 3 秒、错误等待 5 秒。部分种植、收获、浇水、施肥、领任务有坐标分支，购买种子仅写日志，未知画面仍尝试点返回。错误计数按轮处理，未见跨重启的任务账本或基于新帧的写入确认。 | 有行为骨架，无可验证的无人值守闭环。固定坐标会随分辨率、DPI、弹窗和版本变动，手势成功也只代表系统派发，不代表游戏状态改变。 [循环与处理器](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/automation/GameAutomationEngine.kt#L142) · [商店和未知画面](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/automation/GameAutomationEngine.kt#L315) |

### 构建、性能和许可

- GitHub 仓库仅有 `master`，公开 Actions API 返回零工作流运行和零现存产物，未查到 Release。Gradle 声明 JDK 17、minSdk 28、targetSdk 35，应用只打包 ARM ABI。至少两个声明的依赖在 Google Maven 元数据入口返回 404。这是依赖可解析性的疑点，未执行完整 Gradle 构建。 [Android CI](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/.github/workflows/android-build.yml) · [Gradle](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/build.gradle.kts) · [Actions](https://github.com/wzlggg/GardenWorldAuto/actions)
- 模型不随 APK 提供。下载代码列出约 125 MB、2.5 GB、5 GB 的选项，README 对 E4B 给出约 3.6 GB，并标注 6 GB 内存起步。数字来自仓库且互有差异，未下载测量。Android 与模型叠加的内存、磁盘、GPU/CPU、推理延迟都高于局部识别路线。项目的源码许可和模型权重条款应分别核验。 [模型选项](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/app/src/main/java/com/gardenworld/auto/service/ModelDownloadService.kt#L30) · [设备要求](https://github.com/wzlggg/GardenWorldAuto/blob/05191c8/README.md)
- GitHub 检索命中的 14 个公开 Fork 逐个核对默认 HEAD，13 个与上游相同，`huahua980` 的 `626d28e` 只改了顶层 Gradle 与 CI。未找到修复视觉输入、增加抖音支持或证明可部署的默认分支版本。 [Fork 网络](https://github.com/wzlggg/GardenWorldAuto/forks) · [异动 Fork](https://github.com/huahua980/GardenWorldAuto/commit/626d28edecc5297e041e307e3fa6cb1d770a9694)

**判定。** 现有 GardenWorldAuto 在正常登录后仍不能形成抖音小游戏识别与操作闭环。Android 录屏和无障碍是 OS 提供的能力，用户允许录屏或开启服务仅证明 OS 授权，无法证明游戏与平台允许特定自动化。

## 3. 扩展检索与公开技术方案

通过 GitHub 仓库搜索、Fork HEAD 和 Gitee 搜索 API 检索「我的花园世界」「花园世界」「GardenWorldAuto」「mygardenworld」「wdhysj」，再读有希望的仓库目录和源码。通用网页检索也用了平台名加「电脑版／自动化／Gitee」，结果受验证码、空页面和低相关命中限制。结论覆盖本次可检索的公开资料。 [GitHub 游戏名搜索](https://github.com/search?q=%E6%88%91%E7%9A%84%E8%8A%B1%E5%9B%AD%E4%B8%96%E7%95%8C&type=repositories) · [Gitee 搜索](https://so.gitee.com/?q=%E8%8A%B1%E5%9B%AD%E4%B8%96%E7%95%8C)

| 候选 | 实际发现与价值 |
| --- | --- |
| **Gitee heng_fei/my-garden-world-autojs** | 公开 API 读取了六个 JavaScript 文件。代码明确使用抖音宿主包、系统截图授权，基于图标模板、OCR、区域过滤、坐标点击和等待循环处理顾客订单与丝绸/建材订单，含重启并重新进入游戏的分支。未见获取游戏凭据的登录链路，依赖官方 App 中已有登录状态。需要 AutoJs6 与外部本地图像模板，公开目录未包含所需 PNG，也未见许可证、发布包或回归测试。部分分支自动处理授权提示、分享和消耗型订单，不适合作为首版默认行为。Gitee 元数据显示最后推送 11 月 18 日，有近期代码活动。是**抖音画面可研究**的最直接源码线索，尚无 Windows 原生运行、端到端成功或平台允许自动执行的证据。 [项目](https://gitee.com/heng_fei/my-garden-world-autojs) · [公开源码目录 API](https://gitee.com/api/v5/repos/heng_fei/my-garden-world-autojs/contents) |
| **mygardenworld 公开 Fork** | `panghupanghu` 的 `c4d4a33` 和 `jiangjie3465` 的 `93796a5` 仍只有 iOS／支付宝渠道，本次 PR 目标 `xLangv` 的 `84467fb` 追加评估文档。未发现三者增加抖音官方登录入口。 [panghupanghu](https://github.com/panghupanghu/mygardenworld/blob/c4d4a33/internal/babigame/platform.go) · [jiangjie3465](https://github.com/jiangjie3465/mygardenworld/blob/93796a5/internal/babigame/platform.go) · [当前 Fork](https://github.com/xLangv/mygardenworld/tree/84467fb) |
| **renyanxiang/my-flower-world** | 静态 PWA，手工录入花朵与成熟时间、计时提醒，也可在浏览器用 Tesseract.js 从上传截图整理候选，人工确认后导入。它能作低风险助手原型参考，未接入游戏登录或操作，首次 OCR 有依赖下载，未见仓库许可。 [源码](https://github.com/renyanxiang/my-flower-world/tree/774c42333b5be2ed13107e3832eadd7d68d2000e) |
| **同名仓库和资料** | `zjl4616/garden-world` 默认 HEAD 与 JoenHune 相同。`jasonwu1990/wdhysj` 和默认 HEAD 相同的 `Joy-ful` 副本含微信小游戏适配资源，无可验证抖音助手入口。`tongwz/flowerWorld` 默认分支是财经分析文件。Gitee `baoxu1234/wdhysj` 标注 AGPL-3.0，但目录只有模板 README、许可证和图片。`huayuan_codes` 是兑换码清单，`flower-data` 仅见数据 JSON。 [jasonwu1990](https://github.com/jasonwu1990/wdhysj/tree/bf6f5973288727b1ed5b2b064fc7a69456a385b6) · [tongwz](https://github.com/tongwz/flowerWorld/tree/1f73998) · [baoxu](https://gitee.com/baoxu1234/wdhysj) · [兑换码](https://gitee.com/wangzijie0320/huayuan_codes) · [数据](https://gitee.com/qianxing-202607/flower-data) |

### 运行时选择与授权

- **官方 Windows 入口。** 优先核实个人电脑上的官方抖音客户端是否提供此游戏的同角色入口。下载页可定位，但本次访问返回空正文，未取得支持游戏列表，也没有在 Windows 登录测试。桌面端可登录抖音帐号与可启动同一小游戏角色须分别验收。若官方入口可运行并允许捕获，Windows Graphics Capture 可让用户选取可见窗口，作为本机采集候选。 [抖音下载入口](https://www.douyin.com/download) · [Microsoft 屏幕采集](https://learn.microsoft.com/en-us/windows/apps/develop/media-authoring-processing/screen-capture)
- **官方手机入口，Windows 本地助手。** 现有手机上的官方抖音提供已知人工入口。可评估 `scrcpy` 的 Windows 有线只读投屏，接受用户在设备上确认连接且画面受平台允许的前提。工具能传输本机画面，ADB、投屏权限和连接配置不赋予游戏自动操作权。此路线资源与维护量通常低于模拟器，需处理手机在场、线缆、清晰度、旋转与断连。 [scrcpy 官方仓库](https://github.com/Genymobile/scrcpy)
- **Android 模拟器。** 仅在可从可信源取得官方抖音、目标游戏明确支持该环境并能进入原角色时考虑。虚拟化、显卡渲染、APK 架构、网络与系统版本增加维护面。即便游戏能在模拟器内人工玩，第三方自动输入仍需独立确认。Airtest 的图像匹配和 MaaFramework 的任务管线可参考，首版无需接入其通用控制栈。 [Airtest](https://github.com/AirtestProject/Airtest) · [MaaFramework](https://github.com/MaaXYZ/MaaFramework)
- **游戏授权。** 抖音开放平台 `code2Session` 要求该小游戏的 AppID、服务端 AppSecret 和一次性登录凭证。全端经营 SDK 面向游戏开发者运营的互通游戏端，用户已确认本游戏三个渠道角色独立。上游 #112 报告了客户端授权后的部分协议和恢复验证，关闭原因为 `not_planned`，未发布抖音支持或独立授权入口。公开讨论中依赖修改客户端或提取会话的路线与本任务约束冲突。 [code2Session](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/server/log-in/code-2-session/) · [全端经营 SDK 声明](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/operation1/agreement-and-norms/full-platform-operation-sdk/platform-operation-sdk) · [上游结论](https://github.com/SilkageNet/mygardenworld/issues/112#issuecomment-5675666028)
- **操作权。** 本次未核实适用于此游戏、官方宿主和具体任务的自动化许可，抖音协议入口未返回可审查正文，也未找到发行方明确开放上述操作的资料。应以能核对的实际规则或答复确认截屏、投屏、本地分析和自动点击各自的范围。许可未明时停留在各方允许的人工截图、离线分析、提示及玩家手动执行。出现黑屏、验证码、受保护画面、登录、付费或账号变更界面时暂停。 [抖音协议入口](https://www.douyin.com/agreements/) · [抖音渠道专项评估](DOUYIN-FEASIBILITY.md)

## 4. 识别和调度选型

| 方式 | 适用场景 | 资源与维护 |
| --- | --- | --- |
| **局部模板匹配／几何定位** | 稳定图标、窗口锚点、地块、固定弹窗。先确定画面范围，再在归一化区域匹配，多锚点交叉确认。 | CPU 足够，结果易回放和解释。分辨率、缩放、皮肤或活动换版需重采模板，固定坐标成本在多环境中快速上升。 [OpenCV 模板匹配](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html) |
| **中文 OCR** | 倒计时、数量、花名、状态文字等变化内容。优先对限定 ROI 识别，用格式、单位、上下文与多帧一致性校验。 | 轻量本地 OCR 可以 CPU 运行，延迟通常高于模板，需维护字典与误读样本。候选 PaddleOCR 或 Tesseract，选择以同批中文小字号截图效果为准。 [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) · [Tesseract](https://github.com/tesseract-ocr/tesseract) |
| **本地视觉模型** | 低置信、版式变化或新弹窗的人工排查，可基于脱敏截图输出候选状态。 | 模型下载、内存和推理延迟更高，输出有不确定性，运行时与模型升级均需回归。首版不设为依赖，结果仅辅助标注或提示。 [LiteRT 多模态 LLM](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android) |
| **混合方案，推荐** | 模板负责定位，OCR 补充业务事实，确定性状态机决定待办和是否继续。视觉模型仅在样本证明必要时加入诊断。 | 比固定坐标有更高的初始测试成本，日后可定位是窗口变化、模板、OCR 或业务状态导致偏差。通过裁剪、窗口变化触发与按需 OCR 控制资源。 |

首版实现建议为 Windows Python 小工具，使用公开许可的 OpenCV 与本地 OCR，离线回放和可见窗口采集共用同一识别器。窗口源、观测、任务状态和动作入口之间只传本机结构化数据，识别结果携带时间戳、目标窗口和可信度。默认人工确认。若获许可加入输入，先只开放一个明确低风险动作，要求前台目标正确、观测未过期、画面和业务条件同时成立、动作后新帧确认。状态不明记为待人工确认，重复截图、超时、程序重启和窗口失焦不应触发重复写入。设置暂停/急停，有节制地保存脱敏截图与操作日志。

调度引擎应按任务到期或窗口变化查一次，窗口无效即退回等待。先支持可见状态与成熟提醒，再评估收获等单一步骤。种植与浇水涉及资源，订单涉及库存，广告、分享、购买、支付和复杂活动有额外权限及后果，须逐项评审；固定坐标、模型给出的自由坐标和连续批量点击均不适合作为首版执行策略。

### 开发与长期维护成本

下表是单人、单角色、固定窗口规格、已有样本和明确许可前提下的**工程估算**，不含规则确认、等待游戏方或大范围业务扩展。资源为量级或待实测预算。

| 路线 | 起步投入 | 运行资源 | 主要维护成本 |
| --- | --- | --- | --- |
| 继续扩展 Go 协议项目 | 获正式接口与授权后，单人通常以周计；当前缺授权入口，工期不可承诺 | 已发布压缩包约 13 MB，守护进程加浏览器，不需模型或模拟器 | 渠道版本、授权失效和撤销、协议兼容、业务状态与回归 |
| 以 GardenWorldAuto 或 AutoJs 当应用基础 | Android 工具链与缺失资产/构建或视觉修复均需补齐，预估至少 1–2 周验证；许可是前置 | Android 设备或模拟器。GardenWorldAuto 另需模型磁盘、推理内存与 CPU/GPU，AutoJs 用截图、OCR 与模板 | 宿主/Android 权限升级、坐标偏差、适配分支、模型或脚本业务变化 |
| 新建 Windows 本地混合助手 | 约 2–4 个工程日做离线识别与提醒；入口与权限明确后，单任务操作 PoC 另估 3–7 日 | 用 CPU 实测截图、模板和按需 OCR，目标以单独助手峰值内存低于 500 MB、局部判定 p95 小于 500 ms 为起点；游戏／投屏进程单列 | 维护一套样本与模板、OCR 校验、窗口尺寸变化、可重放任务状态 |
| 纯本地视觉模型主控 | 周级验证，精度和动作结果仍需样本回放 | 权重和运行内存模型相关，常达 GB 级，GPU 加速与 CPU 延迟需实测 | 模型与运行时更新、输出校验、难以复现的误判与误操作 |

## 5. 验收与继续投入的条件

1. **离线第一步。** 用经允许且脱敏的原抖音小游戏截图，覆盖主界面与成熟状态、不同缩放、遮挡与弹窗。截图来源可由玩家自行提供。先识别成熟／待成熟／未知并出提醒，在已选定的代表样本上记录精确率、召回率、p95、峰值内存与未知率。首轮目标为至少 100 张带标签样本，关键状态精确率至少 99%，所有录入的登录、付费、失焦、黑屏和未知画面均拒绝产生操作。该回放门槛用于比较实现，无法代替线上验收。
2. **确认同角色。** 玩家在官方入口人工登录并比对区服和已有进度，分别记录官方 Windows 客户端与手机投屏是否可行。工具在角色校验后才处理游戏画面，无需读取或保存登录信息。若没有可用的 Windows 游戏入口，手机保留运行游戏，Windows 使用获允许的只读采集或离线助手。
3. **受控操作。** 适用规则允许后，逐项验证一个低风险动作。在手工确认和前台校验下，注入断连、遮挡、画面滞后与未知弹窗。测试中出现一次误点、重复写入或无法验证的结果即停止并复盘。调度、重试和进程重启应保持同一任务状态一致。
4. **再决定整合。** 按实测误判、维护量和角色入口决定是否接入现有控制台，以及是否需要更复杂的 OCR 或诊断模型。独立 Windows 助手达到目标时，可保持自身运行边界。若发行方未来提供正式接口，再评估在 `mygardenworld` 内复用 Go 计划器和管理功能。

本次交付是文档级决策。核查了公开源码、提交/Fork、Release、部分官方文档和 Gitee 脚本；没有运行项目构建、模型、Windows 实机或游戏登录。没有获取真实账号凭据、安装第三方客户端、绕过安全机制或修改业务代码。 [既有 Windows 评估](PROJECT-ASSESSMENT.md) · [既有抖音接入调查](DOUYIN-FEASIBILITY.md)
