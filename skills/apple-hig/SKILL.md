---
name: apple-hig
description: >-
  Apply or explain Apple's Human Interface Guidelines (HIG) when designing, implementing, or reviewing Apple-platform UI, navigation, accessibility, and interaction flows. 用于苹果人机界面规范查询、iOS / iPadOS / macOS / watchOS / tvOS / visionOS 界面设计与审查，以及明确要求苹果风格、借鉴苹果交互设计的 Web、Windows、Android 界面。纯玻璃材质与折射特效优先用专门的效果技能。普通跨平台开发、非界面代码无需触发。
---

# Apple HIG · 苹果人机界面设计

本技能把 [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) 转成设计判断、实现提示与验收问题。中文内容是工作摘要，具体产品方案由项目决定。用用户的语言回复。

## 先定位任务

- **查规范**　直接回答所问，说明适用平台、条件和例外，附对应 Apple 主题链接。无需改项目。
- **出方案**　从用户要完成的动作、信息优先级、入口和退出路径开始。用一条真实任务串起页面，说明控件选择、状态和尺寸变化。按需给线框、规格或原型。
- **做界面**　先读已有界面、组件库、目标系统和最低版本。沿用现有技术栈、品牌和数据流，落实到可运行的修改并检查结果。优先使用系统组件已有的适配能力。
- **做审查**　先列可复现的问题。定位到界面区域或文件行，交代触发条件、用户后果、依据、修法和复测方式。区分实际观察与推测。仅要求评审时保留原文件。

## 按问题选择资料

只读有关段落。本地索引于 2026-12-28 按 [HIG 目录](https://developer.apple.com/design/human-interface-guidelines/) 整理，覆盖六个板块、158 个主题。每个主题都附 Apple 原文链接，可按中英文词在 references 中查找。

| 正在决定什么 | 本地参考 |
|---|---|
| 产品目标、各平台差异、游戏、多屏、跨平台借鉴 | [入门与平台](references/getting-started.md) |
| 布局和安全区、字号、色彩、图标、文案、动效、材质、隐私、空间体验 | [设计基础](references/foundations.md) |
| 首次使用、账号、输入、反馈、搜索、撤销、媒体、协作 | [交互模式](references/patterns.md) |
| 列表、工具栏、导航、表单、弹窗、窗口、进度、小组件等八组控件 | [组件选择](references/components.md) |
| 触摸、指针、键盘、焦点、遥控、眼动、手柄、硬件输入 | [输入方式](references/inputs.md) |
| Apple Pay、CarPlay、生成式 AI、健康、云同步、VoiceOver 等集成体验 | [系统技术与服务](references/technologies.md) |

另有两份按需参考。涉及字号、对比度、热区、辅助操作或测量时读 [无障碍与数值](references/accessibility.md)。做完整界面或审查时用 [实施与验收](references/review.md) 选择测试和示例。

## 做决策

1. 优先照顾核心内容和高频动作。分别标出「去哪里」「对当前对象做什么」「现在是什么状态」。把目的地、命令、状态分别交给导航、操作控件和反馈。
2. 按可用空间、输入方式和系统设置调整。缩窄、放大文字、切换方向或返回时保留选中项、草稿与上下文。允许减少可见入口，保持功能可达。
3. 选择与任务相称的打断程度。能原位解决的错误就地解释。不可逆操作说明对象和后果。为异步操作设计等待、取消或恢复路径。
4. 先保证文字、焦点、触控和辅助技术可用，再调材质与动画。涉及 Liquid Glass 时读设计基础。仅需具体视觉实现且本机有 `apple-liquid-glass` 时可结合使用。区分其实现参数与 Apple 建议，冲突时复核对应原文。
5. Web、Windows、Android 等平台只在用户希望借鉴时应用这些原则，保留目标平台的返回、窗口、键盘、单位和无障碍习惯。把移植方案标为设计选择。

## 查证与交付

- 本地摘要供快速选择。遇到具体数值、例外、版本、新增功能或用户要求依据时，打开对应主题的相关段落和平台小节。若只显示 JavaScript 提示，可用页面提供的 “View Markdown” 链接，如 [Layout Markdown](https://developer.apple.com/design/human-interface-guidelines/layout.md)。给用户链接时优先使用正常网页。
- 对 API 可用性、审核要求和资源使用条件分别查 [开发文档](https://developer.apple.com/documentation/)、[审核指南](https://developer.apple.com/app-store/review/guidelines/) 和 [设计资源](https://developer.apple.com/design/resources/) 的相关条目。HIG 的设计建议本身不能证明通过审核。新主题可从 [设计更新](https://developer.apple.com/design/whats-new/) 或 HIG 首页定位。
- 优先采用适用于该平台、该组件和相关版本的具体说明。分别说明官方建议、项目决定和实测结果，避免把样例值写成通用规定。无法联网时仍可用本地摘要，明确未复核的细节。
- 只交付任务需要的内容。实现或审查时说明已验证的设备、状态和限制。截图只能证明画面中看得到的现象。
