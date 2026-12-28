# 交互模式 · [Patterns](https://developer.apple.com/design/human-interface-guidelines/patterns)

设计一条流程时，先写成功路径，再找出用户可能中断、拒绝、误触或遇到网络失败的节点。只为相关节点补状态。实际控件在[组件选择](components.md)中查找。

## 第一次使用与日常返回

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 启动 | [Launching](https://developer.apple.com/design/human-interface-guidelines/launching) | 尽快显示可用界面。启动画面接近首屏，广告、教学和权限请求不占用启动过程。再次打开时恢复合适的上下文。 |
| 新手引导 | [Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding) | 先让人试做一件事，按情境解释陌生功能。必要的前置步骤保持短小，可选教学可跳过、能重看。 |
| 账号管理 | [Managing accounts](https://developer.apple.com/design/human-interface-guidelines/managing-accounts) | 需要同步、购买或保护数据时解释登录的价值。处理取消登录、凭证过期、退出、切换账号和删除账号，区分设备数据与云端数据。 |
| 设置 | [Settings](https://developer.apple.com/design/human-interface-guidelines/settings) | 用合适默认值减少配置。当前任务的临时选择就近放置，稳定偏好集中管理。说明全局、单设备和当前对象的区别。 |
| 帮助 | [Offering help](https://developer.apple.com/design/human-interface-guidelines/offering-help) | 在遇到困难的具体位置提供可执行的短提示。复杂任务直达相关帮助段落，返回后保留工作现场。 |
| 评分与评论 | [Ratings and reviews](https://developer.apple.com/design/human-interface-guidelines/ratings-and-reviews) | 选在已有成功体验且任务自然结束时，采用平台提供的请求机制。避免反复打断，别让评价成为继续使用的前提。 |
| 通知管理 | [Managing notifications](https://developer.apple.com/design/human-interface-guidelines/managing-notifications) | 用户理解价值后再申请通知权限。设置可按有意义的类别管理，拒绝或关闭后保留应用内查看方式。 |

## 输入、等待与恢复

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 数据录入 | [Entering data](https://developer.apple.com/design/human-interface-guidelines/entering-data) | 仅收集必要字段，选择适合内容的键盘、自动填充和安全输入。明确必填和格式，在可判断时就地提示，保留已填值。 |
| 搜索 | [Searching](https://developer.apple.com/design/human-interface-guidelines/searching) | 搜索是主路径时给稳定入口。显示搜索范围、筛选条件和清除方式。返回结果时保留查询与位置，区分无结果与服务失败。 |
| 加载 | [Loading](https://developer.apple.com/design/human-interface-guidelines/loading) | 优先展示已有内容，等待时允许无关操作。进度可靠时显示完成比例，未知时给活动信号，长任务考虑后台、取消和恢复。 |
| 反馈 | [Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback) | 将结果放在操作或对象附近。成功可通过状态改变表达，错误给出恢复动作。严重且需要决策的问题再使用警告。 |
| 模态 | [Modality](https://developer.apple.com/design/human-interface-guidelines/modality) | 仅在短而独立的任务确需暂时中断时使用。说清标题、完成条件与退出后果，避免一层接一层打开模态界面。 |
| 撤销与重做 | [Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo) | 让用户预判会撤销什么，按可理解的操作分组并展示结果。能可靠撤销的日常动作可减少提前确认。 |

### 用保存流程检查中断

| 情况 | 用户应看到或能做什么 | 实现时检查 |
|---|---|---|
| 未修改、修改中 | 知道编辑的是哪个对象，能结束或放弃 | 关闭时只在确有丢失风险时询问 |
| 提交中 | 原按钮就地表达进展，无关内容仍可用 | 防止重复提交，标明取消能否中止远端动作 |
| 已成功 | 新值出现在原处，必要时可撤销 | 返回上层后也显示新值，焦点回到合理位置 |
| 字段不合法 | 文本说明修改方式，可快速到错误处 | 读屏能获知错误，其他输入保留 |
| 响应中断、结果未知 | 说明尚未确认，提供检查结果的路径 | 避免把超时误报为失败或盲目重复写入 |
| 被其他人修改 | 能比较差异、保留副本或重新加载 | 不无声覆盖他人的变更 |

## 文档、协作与工作空间

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 文件管理 | [File management](https://developer.apple.com/design/human-interface-guidelines/file-management) | 遵循系统打开、保存、重命名、移动和导出方式。说明保存位置与同步状态，处理同名冲突和不可用文件。 |
| 协作与共享 | [Collaboration and sharing](https://developer.apple.com/design/human-interface-guidelines/collaboration-and-sharing) | 区分发送副本与邀请协作。发出前展示对象、收件人和读写权限，发送后能查看成员与调整访问。 |
| 拖放 | [Drag and drop](https://developer.apple.com/design/human-interface-guidelines/drag-and-drop) | 显示被拖对象、可放区域与移动或复制结果。无效目标不给成功暗示，提供菜单或键盘等价路径。 |
| 多任务 | [Multitasking](https://developer.apple.com/design/human-interface-guidelines/multitasking) | 切走时保留工作，暂停需要持续注意的操作。回来时反映实际任务状态。多窗口同时编辑要处理冲突。 |
| 全屏 | [Going full screen](https://developer.apple.com/design/human-interface-guidelines/going-full-screen) | 让主要内容受益于可用空间。进入后保留关键操作和退出方式，退出后恢复窗口与浏览位置。 |
| 打印 | [Printing](https://developer.apple.com/design/human-interface-guidelines/printing) | 在内容可打印时提供熟悉入口，预览分页、边缘和颜色。打印版去除无关操作控件，确认纸面信息完整。 |
| 数据可视化 | [Charting data](https://developer.apple.com/design/human-interface-guidelines/charting-data) | 先定义要回答的问题。比较类别看条形，时间趋势看折线。标明单位、范围与缺失，提供摘要及数据访问。 |

## 媒体、触感与运动

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 音频 | [Playing audio](https://developer.apple.com/design/human-interface-guidelines/playing-audio) | 根据内容用途决定与其他声音的关系。检查静音、耳机断开、来电、路由变化和恢复。尊重用户设置与播放意图。 |
| 视频 | [Playing video](https://developer.apple.com/design/human-interface-guidelines/playing-video) | 优先平台播放器，保持宽高比。检查字幕、进度、倍速、全屏切换与播放位置，控件消失后仍易唤回。 |
| 直播 | [Live-viewing apps](https://developer.apple.com/design/human-interface-guidelines/live-viewing-apps) | 让当前直播易发现且快速进入。标明直播、回看与时间偏移，离开直播点后能回到实时位置。 |
| 触感 | [Playing haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics) | 用熟悉的反馈表达选择、成功或边界。与可见状态同步，避免频繁振动。关闭触感后信息仍完整。 |
| 体能训练 | [Workouts](https://developer.apple.com/design/human-interface-guidelines/workouts) | 运动中突出当前指标、进行状态和暂停。区分暂停与结束，避免误触丢失记录，结束后提供摘要。 |
