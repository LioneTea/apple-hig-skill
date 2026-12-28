# 设计基础 · [Foundations](https://developer.apple.com/design/human-interface-guidelines/foundations)

## 如何让人先看到重要内容

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 布局与安全区 | [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) | 用阅读顺序、对齐、缩进和留白建立分组。宽度不足时先允许换行和纵向堆叠，再调整分栏。让背景延伸，重要内容避开系统遮挡。 |
| 字体排版 | [Typography](https://developer.apple.com/design/human-interface-guidelines/typography) | 优先动态文字样式，靠字号、字重和语义色建立层次。自定义字体也要响应文字大小变化，检查汉字、数字、货币和多语言混排。 |
| 颜色 | [Color](https://developer.apple.com/design/human-interface-guidelines/color) | 用用途定义颜色，例如主文字、次文字、分隔、背景、选中、危险。让同一种含义保持一致，用图标或文字补充状态。 |
| 深色模式 | [Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode) | 跟随系统外观，分别验证基础表面和抬升表面。检查透明素材边缘、空状态插画、禁用文字和阴影，避免直接反色。 |
| 材质与液态玻璃 | [Materials](https://developer.apple.com/design/human-interface-guidelines/materials) | 把导航和操作层从内容层分出。用标准材质组织内容背景，优先采用系统控件自带的 Liquid Glass，检查不同背景下的前景可读性。 |
| 动效 | [Motion](https://developer.apple.com/design/human-interface-guidelines/motion) | 用运动解释来源、去向或状态变化，响应手势，允许打断。频繁操作减少重复动效，提供减少动态效果时的等价反馈。 |
| 无障碍 | [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) | 让人能看清、听懂、操作和纠错。文字、颜色、热区、读屏与替代输入的检查见[无障碍与数值](accessibility.md)。 |

### 布局推演

1. 把导航、内容、主要操作和辅助信息分开。先在最窄的可用宽度画出主路径，再决定宽窗多展示哪一栏。以容器空间决定断点，iOS 与 iPadOS 可参考水平和垂直 size class。宽且矮时还要检查工具栏占用的高度。
2. 从系统边距、安全区和可读文本宽度开始，避免两层容器同时补安全区。内容可穿过浮动栏下方，滚动到两端时首末项都能完全露出并接受操作。弹出键盘后检查光标、错误提示和提交入口。
3. 用最长本地化文本、最大支持字号和最小窗口组合试排。数字与单位共同移动，标题可多行，次要动作可收入菜单。优先让容器随内容增高，避免缩小正文来挤进固定行高。
4. 列表变分栏时，同一条记录仍被选中。布局切换期间保留滚动位置与输入焦点。桌面上避免唯一的关键操作只能在窗口最底部找到。
5. 查看 [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) 的平台段落再取数值。电视网格、手表按钮数量和空间控件间距只用于对应环境。

### 材质如何选择

- 先让正文、图片和数据在普通背景上成立。列表单元、文章段落和内容卡片避免叠加整块液态玻璃。滑块、开关等短暂出现的交互部分可按系统行为呈现玻璃。
- 带文字的导航、侧栏、弹出层和复杂背景优先使用 regular。照片或视频需要明显透出时再考虑 clear。根据 [Materials](https://developer.apple.com/design/human-interface-guidelines/materials) 的条件，亮媒体下可试用不透明度 35% 的深色衬层，暗媒体或自带压暗的播放器无需再叠。实际对比仍需验证。
- 用滚动边缘效果维持浮动控件的可读性。图片主体会被侧栏截住时，可延展边缘背景。减少透明度、增强对比度、低性能设备或缺少材质支持时，保留清楚的表面和边界。
- 控件形状跟随平台、容器和内容。圆角、间距、折射参数、模糊半径、动画时长与曲线如由项目确定，就按项目参数说明。不要从示意图推导通用常数。

## 如何处理图像与品牌

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 应用图标 | [App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons) | 先检验缩小后的轮廓和辨识度，再按目标平台的图层、遮罩和外观制作。用系统预览检查浅深色与着色变体，导出前查当前模板。 |
| 品牌 | [Branding](https://developer.apple.com/design/human-interface-guidelines/branding) | 通过内容、语气、图像和有限的强调色表达个性，保留平台熟悉的控件行为。避免让标志挤占任务区。 |
| 界面图标 | [Icons](https://developer.apple.com/design/human-interface-guidelines/icons) | 图形先传达动作，保持线重和视觉尺寸一致。按视觉重心校正，给单独使用的图标可朗读的动作名称。 |
| 系统符号 | [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols) | 根据语义、相邻文字、选中状态选择变体、粗细和渲染方式。检查最低系统支持，准备等义替代符号。 |
| 图片 | [Images](https://developer.apple.com/design/human-interface-guidelines/images) | 位图按显示尺寸和屏幕倍率准备，保留比例。区分装饰背景可裁切与需完整阅读的内容。检查透明边缘和占位空间。 |

制作时从 [Apple Design Resources](https://developer.apple.com/design/resources/) 取当前模板。跨平台使用前单独确认字体、符号及图像的授权和可用性。没有对应资源时使用项目已授权的替代品。

## 如何让内容易懂、可信

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 界面文案 | [Writing](https://developer.apple.com/design/human-interface-guidelines/writing) | 保持一致称呼和语气。按钮说清动作与对象。错误说明发生了什么、影响什么和如何继续，避免怪罪用户。 |
| 包容性 | [Inclusion](https://developer.apple.com/design/human-interface-guidelines/inclusion) | 避免预设家庭关系、性别、能力、姓名结构和文化背景。留出合适的选择或跳过路径，测试多种姓名与日期格式。 |
| 从右到左 | [Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left) | 使用起始和结束方向，正文按语言自然对齐。区分有阅读方向的导航符号与固定含义的图片、标志，检查混排标点和数字。 |
| 隐私 | [Privacy](https://developer.apple.com/design/human-interface-guidelines/privacy) | 在用户需要功能的情境中解释用途，只获取必要信息。优先系统选择器等最小授权路径，准备拒绝、撤回和受限后的可用状态。 |

例如导入照片时，入口写「选择照片」，尽量通过系统选择器完成。没有可用照片时解释如何重新选择。若确需权限，说明用途并保留返回路径。避免用自制弹窗模仿系统授权或诱导同意。

## 空间与沉浸

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 空间布局 | [Spatial layout](https://developer.apple.com/design/human-interface-guidelines/spatial-layout) | 将常用内容置于舒适视野，按任务安排深度，避免关键操作相互遮挡或随头部强制移动。检查坐姿、站姿和视线移动。 |
| 沉浸体验 | [Immersive experiences](https://developer.apple.com/design/human-interface-guidelines/immersive-experiences) | 从完成任务所需的较低沉浸程度开始。说明进入与退出方式，控制周边运动，考虑现实环境的可见性和舒适度。 |
