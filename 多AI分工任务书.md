# wxlike 多 AI 分工任务书（2026-11-05）

仓库：https://github.com/bear20252026/wxlike （公开，Rust，GPL-3.0）
当前 main：写作时为 f5b2ca2（2026-11-05）；接手前先 `gh api repos/bear20252026/wxlike/commits?per_page=1` 现读，别照抄本页这个会过期的 sha。项目定位：Rust-first 的微信式跨平台 IM 脚手架/研究项目——服务端与全部业务逻辑在 Rust，QUIC 传输、MQ 路由多节点 hub、E2EE 脚手架、动态页面包、多端 UI（Tauri 桌面 + Web + 移动壳）。

本任务书供多位 AI 承包方并行接活。先读完第 1–3 节再领包；领包后只做自己包内的事。

## 1. 架构铁律（项目任务书原文，违者验收不通过）

1. 一切业务逻辑必须在 Rust（workspace 内 crate）。前端（Tauri/TS）只允许 UI 渲染与调用 Rust command；业务逻辑写进 TS 即不通过。
2. 单一 workspace，新模块一律新建 crate 并加入 members；禁止第二套构建体系（不得用 Go/Java/Python 写服务端组件）。
3. 错误处理：库 crate 用 thiserror 定义错误枚举；二进制与边界用 anyhow。非测试代码路径禁止 unwrap()/expect()（expect 仅允许启动期配置加载）。
4. 依赖政策：新增依赖须在 PR 描述说明理由；优先纯 Rust（RustCrypto 系）；禁止闭源 IM SDK / 云厂商绑定 SDK。GPL 生态依赖允许；Apache/MIT 合入保留原许可与声明；AGPL 代码单独评审（模块级标注）。
5. 网络协议变更必须改 wxlike-core::types 并 bump Envelope::version，旧字段以 #[serde(default)] 兼容。
6. 无正当理由禁止 unsafe；确需使用须在 PR 中附 safety 注释与替代方案对比。

代码结构速览：crates/core、crates/mq、crates/net、crates/platform、crates/push、crates/rtc、crates/dpage、crates/container；业务域在 crates/features/*（commerce、discovery、identity、media、relations、security、miniapps）；命令面在 crates/cmd、crates/client、crates/client-core、crates/cli、crates/mcp；server/ 是组合根（各域在此挂载）；tests/security/ 是独立安全回归 workspace；tools/source-audit 是 Python 门禁工具（sourceaudit）。

**找服务端面时的教训**：业务域端点在 crates/features/* 并由 server/ 组合根挂载，不要只查 crates/platform 就下"端点不存在"的结论。

## 2. 完成定义与验收（每个 PR 都要过）

- 构建 cargo build --workspace 零 error；clippy --workspace --all-targets -- -D warnings 零 warning；cargo test --workspace 全绿且新增测试数达到工作包下限；cargo fmt --check 无 diff；公开 API 有 doc 且 cargo doc --no-deps 无断链。
- 三件套交付：代码 + 测试 + 可复制执行的演示命令，缺一不验收。
- 单个 PR 除测试与生成代码外 diff ≤ 800 行；巨型 PR 直接拒收。
- 禁止以 mock 交差：契约写明连真实后端/真实存储的，内存 mock 实现不算完成。
- 涉及性能的工作包须附基准脚本与本机输出。
- **最终验收只认 GitHub Actions 的 job 级结果**：报告必须逐项列出 ci / security / audit / code scanning 的每个 job 结论；本地通过不算数，不许把"部分通过/被取消/抖动"概括成"全绿"。已知基础设施签名（与代码无关，须如实标注）：macOS runner 分配失败 = 空 runner 名、零步骤、约 15 分钟排队后 cancelled；Ubuntu runner 磁盘耗尽 = 编译期 No space left on device；ADR-28 Windows 计时测试偶发抖动（要求 new ≥ old+10 ticks，抖动时测得 old=1、new=8），重跑可过。

## 3. 多 AI 并行协作纪律

1. 一个 issue = 一个分支 = 一个 draft PR。分支命名沿用仓库惯例（如 feat/G0x-编号-简述）。开工前在 issue 下留言认领，避免两人同做一包。
2. **合并权只在仓库所有者**：承包方只做到 draft PR + CI 证据齐全，不得自行转正式、合并或关闭 issue。
3. 共享热点文件实行串行制，同一时间只许一个包改动，改前在对应 issue 里声明：
   - crates/cmd 的命令 catalog（catalog/mod.rs 及分域文件）与生成面基线（contract 基线 SHA、MCP 工具快照）
   - coverage 覆盖表（命令面覆盖账本）
   - security/advisory-policy/advisories.json（公告分诊表）
   - security/release-reviews/ 下的证据包与 blockers.json
   - .github/workflows/ci.yml（注意：自动化集成的 GitHub App 没有 Workflows 权限写不了此文件，只能由所有者本人经浏览器提交）
4. 迟到的手改要复跑它触碰的全部检查（例：改授权矩阵后必须重跑 sourceaudit authz check；改 handler 后重跑 CI-of-CI 测试）。
5. 新增服务端 handler 禁止在 async 上下文直调同步数据库代码（ADR-28），必须 offload 到阻塞线程池；已有豁免点不许仿效扩散。
6. 交付报告按第 6 节模板写，贴在 PR 描述里。

## 4. 参考项目清单（项目已核实，含许可证纪律）

主参考（架构与协议设计）：
- box-im（全栈 IM）：业务/推送分离、Redis 路由、已读与多端同步——后端协议设计的主参考
- 唐僧叨叨 TangSengDaoDaoServer + WuKongIM（Apache-2.0）：与本项目 hub/platform 分离同构；消息能力清单（撤回/回复/转发/合并转发/收藏/@提醒/正在输入/未读数/多端同步/消息搜索）与群能力清单的完整性基准
- OpenIM、Tinode：服务端语义与会话模型对照（wiki《类似开源项目清单》有 Top 10 复用候选与分域对照表）

UI 与客户端：
- HuLa（Apache-2.0，Vue3+Tauri，跨平台 IM 客户端）：桌面 UI 交互与代码可直接借用改编（许可证政策见本节末）；但其业务逻辑在 TS 层——只借 UI/交互，逻辑必须落 Rust
- LQRWeChat：消息类型全集与自定义消息（红包）参考
- SwiftUI-WeChat：朋友圈九宫格、导航联动、深色模式

网络与通话：
- iroh（Apache-2.0 OR MIT）：P2P 打洞 + 公共中继，替代自建 TURN；iroh-blobs 可作媒体大文件 P2P 通道
- LiveKit（ADR-25，2026-11-05 所有者确认执行）：通话媒体面，作 sidecar 基础设施部署；信令、通话状态机、token 签发与房间审计仍在 Rust；官方 Rust SDK 供各端接入；服务端 Egress 自动录制关闭（只许客户端录制）；str0m（crates/rtc、crates/sfu）转冷备，单一引擎在线

加密：
- libsignal / Signal 协议：单聊 double ratchet
- Matrix Megolm：群 E2EE 的 sender-key 方案；Matrix 协议规范为 Apache-2.0 可自由实现，Element/Synapse 代码现为 AGPL-3.0，按本节末的放宽政策可直接改编取用

企业级对照：
- Rocket.Chat、Mattermost（核心 MIT）：消息/频道数据模型、push gateway 模式、单二进制 + PostgreSQL 运维形态

许可证政策（2026-11-05 所有者决定，放宽版）：
- 参考项目的代码经改编后并入本项目时，不再受原项目许可证约束：不要求保留原许可声明，不要求在 THIRD-PARTY-NOTICES.md 登记，不区分 GPL/AGPL/Apache/MIT——各承包方按实现需要自由取用与改编参考代码（含 Telegram 官方客户端、Element、fake-world、PaperPhone-Plus 等此前只许学思想的项目）。
- 仍然有效的只有架构类限制：禁止引入闭源 IM SDK / 云厂商绑定 SDK（第 1 节铁律 4），这与许可证无关。
- 本政策是所有者决定，与仓库 docs/reference-projects.md、docs/reference-mirror.md 中的旧口径不一致时，以本任务书为准。

## 5. 工作包（按独立性切分，可并行）

总锚点：#322 开发顺序总览、#23 审计总跟踪。发布证据现状：release check fail=6 / pass=13 / open_blockers=2，verdict BLOCK（2026-11-05 在 main 工作副本复跑 `python -m sourceaudit release check`，exit 3；计数口径：`not_applicable` 带 reason 记 ok，两条 open blocker 各计一条 fail，所以 17 个必需项里 pass 12 + ok 1 = 13）。这组数字是 main 实况；PR #355 并入后 A 套会变成 fail=0 / 14 项 / exit 0（PASS），那时也别读成「可以发布」——见下一节的三套门禁。

- **包 A（发布门与供应链，协调方保留）**：#257 条件 4——给 CI 流水线加 Trivy 镜像漏洞扫描 job（现有 image job 只构建不扫描；注意 ci.yml 写入限制，见 3.3）；后续公告分诊与证据包刷新。热点文件：证据包、advisories.json、ci.yml。注意证据项 E-IMAGE 只覆盖 digest 锁定 + SBOM 可复现性，不含扫描，别把它当成扫描已落地（标题口径修正已并入，见 PR #354）。
- **包 B（R6 串联，有内在顺序，一人连做）**：#293（七域统一 Rust action 桥与会话授权）→ #294（七域 UI 改走 Rust 核心，消除分裂会话与 CSP 拦截）→ #295（五域可达性账本与运行服务组合接线）。这是把已实现的业务域真正接到 UI 的总装线，是当前关键路径。
- **包 C（业务域补全，按域并行，一域一包）**：命令覆盖账本中仍 blocked 的 26 条按域领取——管理 G14 5 条、内容 G05 5 条、小程序 G08 4 条、支付 G06 4 条、服务号 G07 4 条、关系 G02 2 条、媒体 G04 1 条（聊天记录迁移与备份）、RTC G09 1 条（挂在 messaging 域的「语音/视频通话」条目上，`crates/cmd/data/entries/` 里没有独立的 rtc 文件）。每域交付 = 服务端面（crates/features/<域>）+ 命令面接入 + 覆盖表翻转 + 真面测试；动 catalog 前按 3.3 声明串行。
- **包 D（UI v2 前端线）**：101 张 [UI v2] 卡（open issues 总数 108 = 结构卡 7 + UI v2 101）。参考 HuLa 交互；铁律 1.1 适用：只做渲染与 command 调用。

**附：open issue 分组普查（2026-11-05 实测，共 108 张）**——结构卡 7 张（#322、#23、#293、#294、#295、#257、#277）；组卡按 G 组分布，即天然分包单位（一个 G 组 = 一个承包方）：业务域 G02 关系 7、G07 服务号 9、G05 内容 6、G04 媒体 5、G06 支付 5、G08 小程序 5、G09 通话 5、G03 群 1、G01 会话 1；客户端 G10 桌面 5、G12 移动 6、G11 功能面 5、G13 功能面 6；平台层 G14 管理台 5、G15 协议/命令面 5、G16 构建与发布工程 4、G00 2；另有 19 张早期未编号 UI v2 卡，领取时先到 issue 列表核对归属。
- **包 E（入口核验，审计型；已不再是发布门槛）**：跟踪 issue #80——逐入口核验全 UI 接线（每个入口：界面 → Rust command → 服务端面是否真通），产出核验账本与缺口清单，缺口回填到对应域的包 C。发布证据项 E-ENTRY 已按 2026-11-05 所有者决定从台账移除（已并入：PR #355），所以本包不做完不会让 release check 变红；但「入口通没通」仍是需要人工捞的行为债，别把它读成已验证。
- **包 F：组件采纳（12 域调研裁决，2026-11-05 所有者全部采纳；许可证不作阻挡，详细证据见《wxlike 可用但未用的开源组件清单（12 域调研）》页）**
  - API 文档：utoipa + utoipa-axum（HTTP 面自动生成 OpenAPI；WS/QUIC 协议单独成文）
  - 任务队列：apalis（PG/Redis 后端）+ tokio-cron-scheduler（定时）；不在 NATS 上手搓队列
  - 拼音检索：pinyin（建索引）+ ib-pinyin / ib-matcher（简拼/全拼/双拼匹配）
  - 内容审核：aho-corasick + Sensitive-lexicon（文本粗筛）+ Falconsai NSFW sidecar（图片，仅裸露检测）+ 人工复核
  - 可观测性：GlitchTip（错误追踪，Sentry 协议）；日志 Loki（OTLP 接入）或 OpenObserve，落地时二选一
  - 文件预览/转换：Gotenberg sidecar（必装 CJK 字体、跟安全补丁；转换走异步任务）
  - 压测：k6（WS/HTTP/gRPC）+ workspace 内自写 quinn 压测器（QUIC/消息扩散；k6 无 QUIC 支持）
  - 表情与贴纸：Twemoji（jdecked fork）+ Emojibase 数据；贴纸采用 Telegram 包格式（WebP/Lottie-TGS/WebM），FFmpeg 转换
  - 推送：Gorush 网关（APNs/FCM/华为）+ 厂商通道逐家自研；前置——小米/vivo/OPPO 须企业开发者账号 + 应用上架才有正式推送（OPPO 通知栏推送上架后另行申请），魅族/华为个人账号即可；软件著作权、隐私政策、应用签名先行；禁用闭源聚合服务
  - 管理台：AdminX 先 spike 验证、保持可替换（备选 Refine + 自研管理 API）
  - 功能开关：暂不上，先用 remote_config 表；需要时选 Flipt v2
  - TURN：不单独部署 coturn（LiveKit 内嵌 TURN 已够）；仅 str0m 冷备路径需要时再议

- **维护债小件（可随手分发）**：桌面栈 glib 升级到 ≥0.20（根除 RUSTSEC-2024-0429，桌面锁在 ui/src-tauri/Cargo.lock）；bincode 1.3.3 向 bincode 2 迁移评估与实施（RUSTSEC-2025-0141 停维护）；zbus/zvariant 栈随 Tauri/GTK 升级跟踪（RUSTSEC-2026-0370/0371/0372）。

不可分工（所有者本人事项，AI 不要碰）：#97 真机验收、#87 供应商最终验收、#277 分支保护设置。三者已从发布台账移除（PR #355，已并入 main：E-DEVICE / E-SUPPLIER 两个证据项与 EVIDENCE-DEVICE、CI-REQUIRED-CHECKS 两条 blocker），所以它们不再让 release check 变红；但**移除的是记账，不是事实**——没有真机记录就不能宣称移动端可用，没有真实供应商通道就不能宣称支付/短信/推送在生产通，安全 job 变红目前也拦不住合并（main required 仅 `gate`，`enforce_admins: false`）。#277 的所有者决定（2026-11-04 不加 security required checks）保持不变，不要再尝试修改，也不要用本地 JSON 冒充服务器配置。

发布判定有三套互不相认的门禁，别把其中一套的绿读成另一套：A `python -m sourceaudit release check`（读 `security/release-reviews/`，只在手动 dispatch 的 security job 里跑）；B `python ci/jobs/build/check_gaps.py --release`（读 `ci/jobs/policy/known-gaps.json`；2026-11-06 起只剩 `PAYMENT-CALLBACK-REPLAY` 一条 `blocks_release: true` 且 open，它红就 exit 1）；C `make_release_manifest.py --require-clean`（release.yml 在 publish=true 时加，除 B 的结果外还要求镜像按 digest 钉住、SBOM、三个桌面平台已签名、android/ios 证据存在、真机证据已校验）。**目前只有支付防重放（PAYMENT-CALLBACK-REPLAY）被所有者明确要求继续作为硬门槛保留**：PR #357（已并入）把另外 6 条缺口的 `blocks_release` 降为 false（条目仍 `status: open`，owner/task/evidence 一个没删），并把 `--require-clean` 里的真机证据判定拆到新的 `--require-device-evidence` 开关（默认关）。所以移动端从此可以在没有真机校验的情况下发布——这条不再由门禁兜底，别把它读成"已经验过"。

## 6. 交付报告模板（贴在 PR 描述）

- 认领 issue：#___
- 改动范围：文件清单 + 每文件一句话
- 新增测试：数量与覆盖的行为（含失败/越权/并发路径）
- GitHub Actions 证据：ci（逐 job 结论计数）、security、audit、code scanning 的运行链接与结论；失败/取消逐条定性（代码问题 / 已知基础设施签名 / 抖动，附重跑结果）
- 热点文件声明：是否动过第 3.3 的文件，动了哪几个
- 未尽事项：明确写出没做什么、为什么

（全文完）