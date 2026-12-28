# 系统技术与服务 · [Technologies](https://developer.apple.com/design/human-interface-guidelines/technologies)

仅当产品需要相应集成时查这一页。下表用于判断入口、状态和退路。实施前核对目标版本、设备能力、服务可用地区、必要授权和最新官方要求。具体 UI、品牌素材、支付流程或权限文案以对应专题与开发文档为准。

## 身份、购买与凭证

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 通过苹果登录 | [Sign in with Apple](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple) | 先说明账号价值，在需要时提供标准登录入口。检查取消、隐藏邮箱、老账号关联与再次登录，避免重复创建身份。 |
| 证件核验 | [ID Verifier](https://developer.apple.com/design/human-interface-guidelines/id-verifier) | 只请求达成验证目的所需的属性。若只需资格结论，评估能否免取完整资料。说明发起方、结果、取消和其他核验途径。 |
| 应用内购买 | [Apple In-App Purchase](https://developer.apple.com/design/human-interface-guidelines/apple-in-app-purchase) | 先展示商品价值，说明价格、期限、续订及权益。区分等待确认、取消、购买成功、恢复和权益尚未同步。不要只凭按钮点击展示已购买。 |
| 顾客支付 | [Apple Pay](https://developer.apple.com/design/human-interface-guidelines/apple-pay) | 有条件时展示标准支付按钮，按钮用于发起支付或适用的设置流程。确认前核对金额、项目和配送信息，取消后保留购买上下文。 |
| 商家收款 | [Tap to Pay on iPhone](https://developer.apple.com/design/human-interface-guidelines/tap-to-pay-on-iphone) | 区分商家启用服务和顾客付款。管理员设置提前完成，收款时清楚提示金额、设备摆放、等待和交易结果。 |
| 钱包与凭证 | [Wallet](https://developer.apple.com/design/human-interface-guidelines/wallet) | 创建后在相关位置提供添加凭证入口。关联票券可成组处理，说明是否已添加、更新和可用时间。 |

容易混淆的角色包括购买数字权益的用户、用 Apple Pay 结账的顾客和拿 iPhone 收款的商户。先确定交易对象与业务场景，再查对应条款。原型使用模拟状态，避免触发真实交易。

## 智能、语音与辅助功能

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 生成式人工智能 | [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai) | 说明功能能做什么、会使用哪些上下文。生成中可停止，结果可检查、编辑或放弃。重要操作执行前让用户看清范围与后果。 |
| 机器学习 | [Machine learning](https://developer.apple.com/design/human-interface-guidelines/machine-learning) | 让推荐或预测与当前任务相关。允许纠错和忽略，置信不足时保留手动方法，避免把推测写成确定事实。 |
| 语音助手 | [Siri](https://developer.apple.com/design/human-interface-guidelines/siri) | 围绕自然表达的动作和对象设计意图。缺信息时只追问所需参数，消除同名歧义。语音环境中结果简短且注意隐私。 |
| 旁白 | [VoiceOver](https://developer.apple.com/design/human-interface-guidelines/voiceover) | 给重要元素可理解的名称、值和动作。图表与有意义图片有等价描述，动态变化能被感知，详见[读屏检查](accessibility.md)。 |

生成式功能示例。选中文字后发起润色，明确所选范围，结果在预览中可比对，接受后可撤销。请求超时保留原文。若涉及发送、发布或删除，把生成草稿与执行外部动作分开。

## 设备、环境与系统

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 隔空播放 | [AirPlay](https://developer.apple.com/design/human-interface-guidelines/airplay) | 通过熟悉的系统播放器选择输出，清楚标示播放设备。只投送预期媒体，检查断开、切回本机和隐私。 |
| 常亮 | [Always On](https://developer.apple.com/design/human-interface-guidelines/always-on) | 隐去敏感信息，保留一眼可读的必要状态，弱化次要内容。验证变暗和再次唤醒后显示是否一致。 |
| 轻量应用 | [App Clips](https://developer.apple.com/design/human-interface-guidelines/app-clips) | 从具体入口直达一个能独立完成的任务。减少输入，检查无完整应用时的完成路径与后续过渡。 |
| 增强现实 | [Augmented reality](https://developer.apple.com/design/human-interface-guidelines/augmented-reality) | 检查设备能力和环境。引导扫描、放置、调整与重置，反馈跟踪丢失，提供安全退出和非 AR 路径。 |
| 车载界面 | [CarPlay](https://developer.apple.com/design/human-interface-guidelines/carplay) | 使用适用的系统模板，减少驾驶中阅读和操作。避免要求在 iPhone 上解锁或输入才能继续，处理需停车后完成的配置。 |
| 智能家居 | [HomeKit](https://developer.apple.com/design/human-interface-guidelines/homekit) | 明确家庭、房间、配件和场景层级。区分目标状态与设备回报，展示离线、无响应和权限不足。 |
| 云同步 | [iCloud](https://developer.apple.com/design/human-interface-guidelines/icloud) | 尽量自然地保持资料更新。区分本地已保存、正在同步、云端不可用与版本冲突，离线编辑后能恢复。 |
| iPad 应用适配 Mac | [Mac Catalyst](https://developer.apple.com/design/human-interface-guidelines/mac-catalyst) | 重新检查桌面菜单、快捷键、窗口、拖放、右键和内容密度。避免只放大触屏布局。 |
| 地图 | [Maps](https://developer.apple.com/design/human-interface-guidelines/maps) | 地图强调与任务有关的信息，支持熟悉的探索动作。保持选中地点与列表同步，定位不可用时允许手选或搜索。 |
| 近场通信 | [NFC](https://developer.apple.com/design/human-interface-guidelines/nfc) | 用日常语言提示将设备靠近目标。说明等待、成功、失败、取消和再次尝试，避免要求设备碰撞或贴紧。 |

## 健康与研究

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 健康数据 | [HealthKit](https://developer.apple.com/design/human-interface-guidelines/healthkit) | 需要时解释各类数据用途，区分读取和写入。数据缺失时如实说明可见性，避免把不可见推断为数值为零或确定拒绝。 |
| 照护 | [CareKit](https://developer.apple.com/design/human-interface-guidelines/carekit) | 明确计划、当日任务、记录与进展的关系。说明数据分享对象，保护隐私，允许更正误录。 |
| 研究 | [ResearchKit](https://developer.apple.com/design/human-interface-guidelines/researchkit) | 清楚介绍研究目标、资格、参与过程与退出方式，按要求组织知情同意环节。长问卷考虑进度、暂停和恢复。 |

## 内容、交流与游戏

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 游戏中心 | [Game Center](https://developer.apple.com/design/human-interface-guidelines/game-center) | 在菜单等合适位置放访问入口，避免遮挡关键按钮。打开系统覆盖层时处理暂停、返回、成就和玩家身份变化。 |
| 信息应用与贴纸 | [iMessage apps and stickers](https://developer.apple.com/design/human-interface-guidelines/imessage-apps-and-stickers) | 紧凑视图先实现单个主要体验，复杂创作再展开。发出前预览，考虑收件人看到的结果。 |
| 实况照片 | [Live Photos](https://developer.apple.com/design/human-interface-guidelines/live-photos) | 编辑时保持所有帧的效果一致，保留动态内容与声音，说明分享为静态图片或动态照片的差异。 |
| 照片编辑 | [Photo editing](https://developer.apple.com/design/human-interface-guidelines/photo-editing) | 在系统编辑环境中沿用现有导航。展示编辑预览和原图对比，取消时保护未提交修改。 |
| 同播共享 | [SharePlay](https://developer.apple.com/design/human-interface-guidelines/shareplay) | 共同观看或操作时，分别说明共享进度和个人选择。处理中途加入、延迟、离开以及仅为自己结束的情况。 |
| 音乐识别 | [ShazamKit](https://developer.apple.com/design/human-interface-guidelines/shazamkit) | 明示正在聆听与停止入口，获得所需结果后及时停录。识别失败允许重试，保存至个人资料库前尊重选择。 |
