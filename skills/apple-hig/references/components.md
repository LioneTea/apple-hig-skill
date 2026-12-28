# 组件选择 · [Components](https://developer.apple.com/design/human-interface-guidelines/components)

先按意图筛选，再读对应分组的原文，确认目标平台和不同尺寸下的呈现。八组分别是内容、布局与组织、菜单与操作、导航与搜索、呈现、选择与输入、状态、系统体验。

| 需求 | 优先比较 | 关键区别 |
|---|---|---|
| 去另一个地方 | 标签栏、侧边栏、逐级进入 | 平级目的地用稳定导航，层级深入保留返回路径 |
| 只改变眼前内容 | 分段控件、选择器、弹出式按钮 | 少数选项可并排，长列表按需展开，保留当前值 |
| 执行操作 | 按钮、工具栏、下拉式按钮 | 高频命令直接可见，相关低频命令可收拢 |
| 需要额外输入 | 内联、锚定弹出层、表单页 | 就近编辑、小范围选择、独立任务分别处理 |
| 需要打断 | 操作表、警告框 | 前者承接主动发起的选择，后者用于必须关注的情况 |
| 查看进展 | 原位进度、实时活动、通知 | 取决于人在应用内、持续关注中还是只需要获知事件 |

## 导航与搜索 · [Navigation and search](https://developer.apple.com/design/human-interface-guidelines/navigation-and-search)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 标签栏 | [Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars) | 放相对稳定的顶层目的地，图标与简短名称配对。新建、上传等命令另设按钮。暂时为空时保留目的地并说明空状态。 |
| 侧边栏 | [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars) | 目的地较多或分层时展示结构和当前选择。收起后保留重开路径，宽窄切换时避免同时显示重复的主导航。 |
| 路径控件 | [Path controls](https://developer.apple.com/design/human-interface-guidelines/path-controls) | 在层级路径中显示当前位置，允许访问上级。很长的路径保留能辨认当前位置的部分。 |
| 搜索框 | [Search fields](https://developer.apple.com/design/human-interface-guidelines/search-fields) | 提示可搜索的对象，提供清除和取消方式。适合即时搜索时只展示与当前查询相符的结果。 |
| 词元输入框 | [Token fields](https://developer.apple.com/design/human-interface-guidelines/token-fields) | 收件人、标签等多个独立值可变成可选择和移除的词元。检查粘贴、编辑和键盘删除。 |

## 布局与组织 · [Layout and organization](https://developer.apple.com/design/human-interface-guidelines/layout-and-organization)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 列表与表格 | [Lists and tables](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables) | 扫读文本用列表，多字段比较用表格。区分选择、进入详情与独立行操作，排序后跟踪同一对象。 |
| 集合与网格 | [Collections](https://developer.apple.com/design/human-interface-guidelines/collections) | 以图片或作品为主时用规则行列。让单元随容器变化，检查不同内容比例和焦点边界。 |
| 分栏视图 | [Split views](https://developer.apple.com/design/human-interface-guidelines/split-views) | 同时查看列表和详情时保持来源选中。折叠时保留当前层级，展开后恢复关联和焦点。 |
| 多列层级 | [Column views](https://developer.apple.com/design/human-interface-guidelines/column-views) | 适合按路径逐列深入。首列呈现根层，末端显示叶子详情或内容预览。 |
| 大纲视图 | [Outline views](https://developer.apple.com/design/human-interface-guidelines/outline-views) | 层级可展开比较时在首列显示父子关系和展开状态。平面数据直接用表格。 |
| 标签视图 | [Tab views](https://developer.apple.com/design/human-interface-guidelines/tab-views) | 在同一上下文里切换紧密相关的面板，面板操作只影响本面板。与应用顶层标签栏区分。 |
| 展开控件 | [Disclosure controls](https://developer.apple.com/design/human-interface-guidelines/disclosure-controls) | 隐藏暂时无关的详情，明确展开状态。折叠前处理子项焦点和未完成输入。 |
| 分组框 | [Boxes](https://developer.apple.com/design/human-interface-guidelines/boxes) | 少量相关设置需要明确边界时使用。框内可依靠对齐和留白分组，避免重复套框。 |
| 标签 | [Labels](https://developer.apple.com/design/human-interface-guidelines/labels) | 简短、只读、与所描述的值或控件相邻。大字时允许增长，辅助功能中维持两者关系。 |
| 图文组合 | [Lockups](https://developer.apple.com/design/human-interface-guidelines/lockups) | 以图像配标题和说明组成可聚焦单元。同组保持尺寸一致，为焦点展开留空间。 |

## 内容 · [Content](https://developer.apple.com/design/human-interface-guidelines/content)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 图表 | [Charts](https://developer.apple.com/design/human-interface-guidelines/charts) | 选择能回答问题的图形标记，提供轴、单位、系列及可访问的数据说明。详情按需显示。 |
| 图像视图 | [Image views](https://developer.apple.com/design/human-interface-guidelines/image-views) | 展示图片时明确完整显示或允许裁切。交互动作需通过可识别的控件暴露，装饰图不重复朗读。 |
| 文本视图 | [Text views](https://developer.apple.com/design/human-interface-guidelines/text-views) | 长文、多行、富文本或长段编辑使用。保留选择、滚动、复制和插入点可见性。 |
| 网页视图 | [Web views](https://developer.apple.com/design/human-interface-guidelines/web-views) | 嵌入网页时明确加载、导航和失败恢复。多页内容可前进后退，处理好网页返回与应用返回的边界。 |

## 菜单与操作 · [Menus and actions](https://developer.apple.com/design/human-interface-guidelines/menus-and-actions)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 按钮 | [Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons) | 以动词或熟悉符号说明结果。用样式突出最可能动作，自定义按钮要有按下反馈。破坏性动作避免设为默认主按钮。 |
| 工具栏 | [Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars) | 就近放当前视图常用命令，按作用分组，次要操作溢出到更多菜单。调整窗口时优先保留关键命令。 |
| 菜单 | [Menus](https://developer.apple.com/design/human-interface-guidelines/menus) | 标签简短一致，相关操作成组，互斥选项标明当前值。区分危险命令，遵循平台语言和大小写习惯。 |
| 弹出式按钮 | [Pop-up buttons](https://developer.apple.com/design/human-interface-guidelines/pop-up-buttons) | 从单层互斥列表选择当前值，例如排序依据。关闭后能看见选中的值。 |
| 下拉式按钮 | [Pull-down buttons](https://developer.apple.com/design/human-interface-guidelines/pull-down-buttons) | 展示与按钮相关的一组命令，例如导出为不同格式。按钮名称说明这组操作的用途。 |
| 上下文菜单 | [Context menus](https://developer.apple.com/design/human-interface-guidelines/context-menus) | 长按或右键只出现对当前对象有意义的少数命令。关键功能另有可发现入口。 |
| 编辑菜单 | [Edit menus](https://developer.apple.com/design/human-interface-guidelines/edit-menus) | 对选择内容优先复用系统复制、粘贴、替换等动作及唤起方式。自定义命令贴合当前选择。 |
| 共享面板 | [Activity views](https://developer.apple.com/design/human-interface-guidelines/activity-views) | 使用系统共享目标和相关操作，避免重复系统已有命令。共享前核对实际发送的对象和范围。 |
| 菜单栏 | [The menu bar](https://developer.apple.com/design/human-interface-guidelines/the-menu-bar) | 保留标准菜单与顺序。随窗口和选区改变菜单项可用状态，保持常用命令可预测，标明快捷键。 |
| 程序坞菜单 | [Dock menus](https://developer.apple.com/design/human-interface-guidelines/dock-menus) | 桌面快捷入口留给少数高价值任务，应用中也提供相同命令。 |
| 主屏幕快捷操作 | [Home Screen quick actions](https://developer.apple.com/design/human-interface-guidelines/home-screen-quick-actions) | 让常用任务直达对应状态，避免频繁改变操作顺序。处理登录过期和对象已失效。 |
| 窗口附属控件 | [Ornaments](https://developer.apple.com/design/human-interface-guidelines/ornaments) | 空间界面常用操作可附在窗口边缘，避免挡住内容。大段辅助内容考虑相邻窗口。 |

## 呈现 · [Presentation](https://developer.apple.com/design/human-interface-guidelines/presentation)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 操作表 | [Action sheets](https://developer.apple.com/design/human-interface-guidelines/action-sheets) | 用户主动发起后，提供与该动作有关的选项及取消路径，例如选择照片来源。查看宽屏上的锚点与关闭方式。 |
| 警告框 | [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts) | 仅在确需立即关注或作决定时打断。写明对象、后果和具体动作，避免用来报告普通成功。 |
| 模态表单页 | [Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets) | 短而独立的编辑或创建任务，明确完成与取消。复杂多层流程考虑正常导航。下滑关闭时保护未保存内容。 |
| 锚定弹出层 | [Popovers](https://developer.apple.com/design/human-interface-guidelines/popovers) | 从触发处展示少量相关信息或选择。检查点击外部关闭、窗口变化、窄屏适配和焦点返回。 |
| 面板 | [Panels](https://developer.apple.com/design/human-interface-guidelines/panels) | 桌面检查器或工具面板支持边看边改。明确作用对象，切换文档时同步面板内容。 |
| 窗口 | [Windows](https://developer.apple.com/design/human-interface-guidelines/windows) | 为并行任务或独立文档开窗。提供可识别标题，支持缩放、恢复和关闭。避免一项操作产生多余窗口。 |
| 滚动视图 | [Scroll views](https://developer.apple.com/design/human-interface-guidelines/scroll-views) | 保留平台滚动手势与键盘行为，展示还有内容的线索。验证同轴嵌套、浮动栏下方的可读性和末项可达性。 |
| 分页指示器 | [Page controls](https://developer.apple.com/design/human-interface-guidelines/page-controls) | 用于少量有顺序的同级页面，显示当前位置并允许换页。大量或命名目的地用其他导航。 |

## 选择与输入 · [Selection and input](https://developer.apple.com/design/human-interface-guidelines/selection-and-input)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 开关 | [Toggles](https://developer.apple.com/design/human-interface-guidelines/toggles) | 表达两种相反状态，用明确标签说明对象。若修改依赖远端，区分请求中、真实值和失败。 |
| 分段控件 | [Segmented controls](https://developer.apple.com/design/human-interface-guidelines/segmented-controls) | 少量紧密关联的选项影响同一视图或对象，例如日、周、月。文字过长时换成列表或选择器。 |
| 选择器 | [Pickers](https://developer.apple.com/design/human-interface-guidelines/pickers) | 有限集合按可预测的顺序排列。给合理默认值，日期、时间、计量按地区与范围处理。 |
| 组合框 | [Combo boxes](https://developer.apple.com/design/human-interface-guidelines/combo-boxes) | 既能选建议值又能输入其他值时使用。标明允许格式，处理输入与建议不匹配的情形。 |
| 滑块 | [Sliders](https://developer.apple.com/design/human-interface-guidelines/sliders) | 连续或近似调节时立即预览，说明两端与方向。需要精确值时另给可输入或可步进的方式。 |
| 步进器 | [Steppers](https://developer.apple.com/design/human-interface-guidelines/steppers) | 小范围离散增减时紧邻当前值，处理上下限。跨越大量数值时搭配直接输入。 |
| 文本框 | [Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields) | 短输入要有可持续识别的字段名，配格式提示和错误。区分输入值、占位示例和只读内容。 |
| 虚拟键盘 | [Virtual keyboards](https://developer.apple.com/design/human-interface-guidelines/virtual-keyboards) | 依据邮箱、数字、小数等内容选键盘。确保所需符号可输入，并有下一项或结束编辑的路径。 |
| 数字输入视图 | [Digit entry views](https://developer.apple.com/design/human-interface-guidelines/digit-entry-views) | 短数字代码说明用途与长度，敏感内容使用安全输入，允许更正，考虑遥控器焦点。 |
| 色样控件 | [Color wells](https://developer.apple.com/design/human-interface-guidelines/color-wells) | 显示当前色并打开熟悉的系统选色器。提供颜色名或值，透明色能和背景区分。 |
| 图像槽 | [Image wells](https://developer.apple.com/design/human-interface-guidelines/image-wells) | 明确接受图像的位置和空状态。允许选择、替换或移除，支持拖放时也给其他导入路径。 |

## 状态 · [Status](https://developer.apple.com/design/human-interface-guidelines/status)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 进度指示器 | [Progress indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators) | 可测量时显示准确进度，未知时表达正在处理。结束后替换为实际结果，长任务说明能否取消。 |
| 仪表 | [Gauges](https://developer.apple.com/design/human-interface-guidelines/gauges) | 呈现当前值在范围内的位置，标清数值、单位与两端含义。区分测量结果与任务完成度。 |
| 评分指示器 | [Rating indicators](https://developer.apple.com/design/human-interface-guidelines/rating-indicators) | 表明评分尺度、当前值和能否编辑。允许修正，支持辅助技术调节。 |
| 健身记录圆环 | [Activity rings](https://developer.apple.com/design/human-interface-guidelines/activity-rings) | 仅用于匹配 Apple 活动、锻炼、站立含义的数据。其他业务指标用普通仪表或进度条。 |

## 系统体验 · [System experiences](https://developer.apple.com/design/human-interface-guidelines/system-experiences)

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 小组件 | [Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets) | 一眼看到有时效的信息，可含简短交互。适配不同尺寸及着色，点内容直达相关对象，考虑过期和隐私。 |
| 实时活动 | [Live Activities](https://developer.apple.com/design/human-interface-guidelines/live-activities) | 跟踪有开始和结束的正在进行的事件。为锁屏和灵动岛不同空间选最关键状态，完成或失效后及时收尾。 |
| 通知 | [Notifications](https://developer.apple.com/design/human-interface-guidelines/notifications) | 用户离开应用时传达有价值的新事件。标题具体，合并重复消息，隐藏敏感预览，打开后定位相关内容。 |
| 系统控制项 | [Controls](https://developer.apple.com/design/human-interface-guidelines/controls) | 从控制中心等位置快速执行单个动作或切换状态。完成后同步真实结果，限制锁屏下的敏感操作。 |
| 应用快捷指令 | [App Shortcuts](https://developer.apple.com/design/human-interface-guidelines/app-shortcuts) | 把常用且意图明确的任务暴露给系统，给自然的名称和合适参数。缺参数或权限时有补全路径。 |
| 结果摘要 | [Snippets](https://developer.apple.com/design/human-interface-guidelines/snippets) | 在系统交互中给紧凑、可读的任务结果或必要选择，详细编辑可继续进入应用。 |
| 状态栏 | [Status bars](https://developer.apple.com/design/human-interface-guidelines/status-bars) | 保持时间和系统指示可读，处理背后滚动内容。沉浸媒体可临时隐藏，退出时恢复。 |
| 表盘复杂功能 | [Complications](https://developer.apple.com/design/human-interface-guidelines/complications) | 在极小空间表达动态信息，适配不同表盘位置，支持进入具体任务。 |
| 表盘 | [Watch faces](https://developer.apple.com/design/human-interface-guidelines/watch-faces) | 共享含本应用复杂功能的表盘前展示准确预览，说明依赖，处理缺少应用的情形。 |
| 顶层展示区 | [Top Shelf](https://developer.apple.com/design/human-interface-guidelines/top-shelf) | 在电视主界面展示可直接进入的内容，保持素材新鲜并确认焦点和跳转目标。 |
