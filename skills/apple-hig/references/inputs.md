# 输入方式 · [Inputs](https://developer.apple.com/design/human-interface-guidelines/inputs)

## 通用输入

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 焦点与选中 | [Focus and selection](https://developer.apple.com/design/human-interface-guidelines/focus-and-selection) | 焦点是下一次输入作用的位置，选中是当前对象或值。让焦点、选中、悬停与不可用状态可区分。优先系统焦点效果，避免异步刷新抢焦点。 |
| 手势 | [Gestures](https://developer.apple.com/design/human-interface-guidelines/gestures) | 保留平台返回、缩放、滚动等熟悉动作。跟随手势展示可取消的中间态。滑动、长按或多指操作另有可见入口。 |
| 键盘 | [Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards) | 复用标准快捷键，支持完整键盘操作。逻辑顺序遍历，焦点清晰，弹层有退出路径。与系统输入法组合时检查回车键语义。 |
| 鼠标与触控板 | [Pointing devices](https://developer.apple.com/design/human-interface-guidelines/pointing-devices) | 让光标形态、悬停反馈和点击区域一致。尊重系统手势和精确选择。悬停揭示的命令也能用键盘或触摸访问。 |
| 手写笔与随手写 | [Apple Pencil and Scribble](https://developer.apple.com/design/human-interface-guidelines/apple-pencil-and-scribble) | 落笔立即反馈，区分画布绘制、手指平移与输入框手写。保留手势选择和撤销，处理手写转文字后的更正。 |

### 用同一任务核对等价操作

例如重排一条待办。以下是产品方案示例，按目标平台选择，避免把示例快捷键当成系统约定。

| 输入 | 入口和反馈 | 完成或取消 |
|---|---|---|
| 触控 | 拖柄或行菜单，显示插入位置，可滚到屏幕外 | 松手后显示新位置，可撤销 |
| 指针 | 拖动预览与有效落点，右键提供移动命令 | 无效落点返回原位 |
| 键盘 | 可聚焦的移动菜单，上移、下移或移到指定位置 | 完成后焦点跟随原对象，取消时顺序不变 |
| 读屏或语音 | 可识别的项目名与独立移动动作 | 报出新位置及总数，边界时不提供无效操作 |

## 专用硬件和空间输入

| 主题 | Apple 原文 | 设计选择与检查点 |
|---|---|---|
| 操作按钮 | [Action button](https://developer.apple.com/design/human-interface-guidelines/action-button) | 选择少数高价值、能迅速开始的任务，短名称描述实际效果。处理设备锁定、权限不足和当前状态不允许执行的情况。 |
| 相机控制 | [Camera Control](https://developer.apple.com/design/human-interface-guidelines/camera-control) | 让常用拍摄调节可快速访问，符号和短名称清晰，数值带单位，调节时保持取景可见。 |
| 数码表冠 | [Digital Crown](https://developer.apple.com/design/human-interface-guidelines/digital-crown) | 遵循手表的滚动导航。无需滚动时可用于调值或检查数据，明确当前所控对象，转动就有可见反馈。 |
| 遥控器 | [Remotes](https://developer.apple.com/design/human-interface-guidelines/remotes) | 按平台方向移动焦点，选择与返回含义稳定。确认各边缘都能退出，进入详情再返回时回到原对象。 |
| 眼动 | [Eyes](https://developer.apple.com/design/human-interface-guidelines/eyes) | 注视用于定位，留出明确确认动作和足够目标间隔。关注视线移动的舒适度，提供其他输入选项。 |
| 游戏控制 | [Game controls](https://developer.apple.com/design/human-interface-guidelines/game-controls) | 让虚拟按键可达，避开重要画面。提示匹配当前手柄、键鼠或触摸输入，检查热插拔、暂停与自定义控制。 |
| 陀螺仪与加速度计 | [Gyroscope and accelerometer](https://developer.apple.com/design/human-interface-guidelines/gyro-and-accelerometer) | 体感要有明确收益。提供校准、停用和传统控件路径，避免要求持续保持某种姿势。 |
| 近距离交互 | [Nearby interactions](https://developer.apple.com/design/human-interface-guidelines/nearby-interactions) | 用距离、方向和场景共同解释下一步。信号不确定、目标离开或没有权限时，给明确状态和恢复方法。 |

## 复测容易漏掉的边界

- 中文输入法候选确认、回车提交和快捷键分开处理。检查选中替换、粘贴、自动填充、长文本、软键盘收起与外接键盘切换。
- 列表删除后，把焦点送到合理的相邻对象。最后一项消失时，空状态有可操作入口。打开模态后背景不能误触，关闭后恢复到触发源或合理替代位置。
- 按下后移出、拖到一半中断、系统返回手势被取消、方向键长按，都不应意外提交。高风险操作不绑定到易误触的单一步骤。
- 对复杂控件验证可访问名称、角色、值与自定义动作，具体方法见[无障碍与数值](accessibility.md)。
