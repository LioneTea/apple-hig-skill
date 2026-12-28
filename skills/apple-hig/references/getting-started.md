# 入门与平台 · [Getting started](https://developer.apple.com/design/human-interface-guidelines/getting-started)

从一项任务出发，辨认人在哪里使用、拿什么操作、能投入多久、换窗口后希望保留什么。下列中文简表是对官方主题的应用解读，例子用于帮助选型。

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 设计原则 | [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles) | 先写下用户完成任务后的结果。删去干扰结果的步骤，检查控制权、信任、熟悉感和异常恢复。 |
| iPhone | [Designing for iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios) | 竖屏单手先保证主要内容和高频操作可达。用层级导航承载逐级深入，允许系统返回。横屏和大字时按可用空间重新排布。 |
| iPad | [Designing for iPadOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados) | 宽窗口按需要并排展示来源与详情，减少反复弹窗。缩窄后保留触控能力，检查键盘、指针、分屏、拖放和手写。 |
| Mac | [Designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos) | 多窗口支持缩放、移动和并行任务。高频命令进入菜单栏并遵循快捷键习惯。让可选工具和检查器让位于内容。 |
| Apple Watch | [Designing for watchOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos) | 抬腕先看到关键值或接下来的一步。减少导航深度和输入，长内容用数码表冠滚动，检查常亮时的隐私。 |
| Apple TV | [Designing for tvOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-tvos) | 以远距离阅读和遥控器焦点为准。焦点放大要留空间，来回移动和返回列表时让位置可预测。 |
| 空间计算 | [Designing for visionOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-visionos) | 阅读和常规操作从窗口开始。需观察立体对象时再用体积空间，沉浸程度随任务变化，保留舒适的视线和退出方式。 |
| 游戏 | [Designing for games](https://developer.apple.com/design/human-interface-guidelines/designing-for-games) | 先给可玩的默认设置，在操作中教学。检查暂停、恢复、输入切换、字幕、难度和 HUD 在不同宽高比下的可读性。 |
| iPhone Duo | [Designing for iPhone Duo](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo) | 展开、合上、切换显示区域和分屏都按尺寸变化处理。让同一任务连续进行，保留输入、播放点与选中对象。 |

## 八项原则怎么用于评审

下面的问题分别对应 [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles) 的八个维度。挑出最影响当前任务的一两项，用实际操作检验。

| 维度 | 用来做决定的问题 |
|---|---|
| Purpose · 目的 | 用户为什么打开这里？打开后第一眼能看见所需内容或下一步吗？ |
| Agency · 自主 | 用户能按自己的节奏探索、返回、取消、撤销或改选吗？ |
| Responsibility · 责任 | 操作前知道会使用哪些信息、影响哪些对象吗？拒绝后还有可走的路径吗？ |
| Familiarity · 熟悉感 | 相同符号和位置是否保持相同含义？操作的结果符合该平台预期吗？ |
| Flexibility · 适应性 | 窗口、语言、输入设备或辅助设置改变后，原任务还做得完吗？ |
| Simplicity · 简明 | 初次看到的选择都与当下有关吗？收起次要项后仍能找到它们吗？ |
| Craft · 细节 | 长标题、慢请求、空列表、失焦和动画被打断时是否仍然连贯？ |
| Delight · 愉悦 | 精心设计的反馈是否帮助理解或带来成就感？高频重复时会挡住下一步吗？ |

## 同一个任务的几种布局

以「从收件箱打开一封信并继续写回复」为例。共享状态可以包含邮箱 ID、信件 ID、筛选与顺序、列表锚点、回复草稿、当前焦点。各窗口独立保存导航状态。

- 窄窗从列表进入正文，再展开回复。返回时回到原信件附近。键盘出现后，光标和发送入口仍可达。
- 宽窗并列列表与正文。选中信件只更新详情。缩窄时优先展示正在编辑的内容，再次展开时恢复选择。
- 桌面环境可让信件单独成窗，当前窗口决定菜单命令作用的对象。新邮件到达时避免抢走输入焦点。
- 小组件或腕上入口可只给摘要和合适的快捷操作，打开主应用时定位至对应对象。

## 用户要求移植苹果设计时

以下为工程取舍。保留用户指定的平台、品牌和原有操作。跨平台应用可共享信息架构、状态语义和文案，各端分别适配手势、输入、系统栏和窗口行为。

| 目标 | 可借鉴 | 需要留给宿主的部分 |
|---|---|---|
| Windows 桌面 | 侧栏、主内容、详情的优先级与折叠逻辑 | 标题栏拖动和窗口按钮、系统缩放、高对比度、Ctrl 快捷键、右键菜单 |
| Android | 内容分组、主次动作、可恢复的状态 | 系统返回、边到边与窗口边衬、字体缩放、dp/sp、平台触控目标 |
| Web / Electron | 信息层次、克制的材质、宽窄窗口切换 | 语义元素、URL 与历史、焦点顺序、浏览器缩放、CSS 像素及系统偏好 |

原生开发先确认部署目标与框架支持。优先从已有容器、标准控件和平台动态样式入手，需要时再加定制效果并提供旧系统可用的版本。
