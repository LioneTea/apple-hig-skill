# Apple HIG 中文设计指南 · Codex Skill

用 `$apple-hig` 让 Codex 查找苹果设计建议、设计界面或评审交互流程。覆盖 [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) 六个板块的 158 个主题，每个主题都附有原文链接。

<p align="center">
  <a href="./demo/Glass-UI-9x16.mp4"><img src="./demo/preview.gif" width="288" alt="动效演示，点击爱心、调整透明度、切换照片和日期"></a>
</p>

<p align="center"><a href="./demo/Glass-UI-9x16.mp4">查看 12 秒高清演示 · 1080 × 1920 · 60 fps</a></p>

演示参考了本技能和独立的 `apple-liquid-glass` 技能，使用 Python、Skia 和 FFmpeg 制作。仓库提供 HIG 技能和演示成片。使用 HIG 技能无需安装动画工具或玻璃特效技能。

## 安装

在 GitHub 上点 **Code → Download ZIP**，解压后将 [skills/apple-hig](skills/apple-hig/) 整个文件夹复制到下列一个位置。若已有同名技能，请先比较版本。

| 使用范围 | 复制后的入口文件 |
| --- | --- |
| Windows 当前用户 | `%USERPROFILE%\.agents\skills\apple-hig\SKILL.md` |
| macOS、Linux 当前用户 | `~/.agents/skills/apple-hig/SKILL.md` |
| 仅当前项目 | `<项目根目录>/.agents/skills/apple-hig/SKILL.md` |

在 Codex 中输入 `$apple-hig` 试用。若列表尚未更新，可重启 Codex。详见 [OpenAI 的技能文档](https://developers.openai.com/codex/skills/)。

## 试试这些提问

**查规范**

> $apple-hig 一个 iPhone 按钮里的加号只有 20 pt 宽，怎么判断点击范围够不够？请给出 Apple 原文链接。

**评审现有界面**

> $apple-hig 检查这个页面在窄窗口、大字号和深色模式下的问题。按影响排序，区分已确认的问题和需要真机验证的风险。只评审，先不要改代码。

**实现交互**

> $apple-hig 改进笔记编辑页。宽窗并排展示列表与正文，缩窄后保留选中项、未保存的草稿和滚动位置。沿用项目现有组件并验证切换过程。

## 按主题阅读

| 板块 | 主题数 | 常见问题 |
| --- | ---: | --- |
| [入门与平台](skills/apple-hig/references/getting-started.md) | 9 | 如何为不同设备选择导航和布局？ |
| [设计基础](skills/apple-hig/references/foundations.md) | 18 | 如何运用字号、色彩、材质和动效？ |
| [交互模式](skills/apple-hig/references/patterns.md) | 25 | 加载、权限、失败和撤销如何处理？ |
| [组件选择](skills/apple-hig/references/components.md) | 64 | 什么时候用标签栏、工具栏或弹出层？ |
| [输入方式](skills/apple-hig/references/inputs.md) | 13 | 如何兼顾触控、键盘、指针和焦点？ |
| [系统技术与服务](skills/apple-hig/references/technologies.md) | 29 | 如何设计小型系统任务和服务接入流程？ |

另见 [无障碍与尺寸](skills/apple-hig/references/accessibility.md) 和 [实施与验收](skills/apple-hig/references/review.md)。

## 来源与范围

这是独立整理的中文工作摘要，未经 Apple 或 OpenAI 官方发布或背书。索引整理于 2026-12-28。平台差异、组件细节和版本变化请以 [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) 及对应开发文档为准。示例中的项目方案供参考。
