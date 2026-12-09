# HiOre — HiOre

HiOre 是面向 **Minecraft Java Edition 26.2**（Fabric）的客户端 UI 前置库，提供基岩版 OreUI 风格的控件、主题与声明式 Scene DSL。它适合整合包 UI、模组配置页、HUD/面板和游戏内展示界面。

> 项目为 **client-only**。服务端不需要安装，也不会在服务端加载 UI 类。

## 能做什么

- **32 个控件**：按钮、开关、滑块、输入框、标签页、滚动容器、模态框（含自定义内容）、无边框图标按钮、物品槽、实体预览、3D 模型预览、跨模组切换抽屉等。
- **声明式 Scene DSL**：`SceneBuilder` 用 Token 和回调描述整个界面，`HiOreHost.mount(screen, scene)` 一次挂载。
- **页面布局模板**：Top Nav、Sidebar、Single Page、Columns。
- **主题与字体**：语义 Token、内置暗色主题、`Minecraft Ten` / `HarmonyOS Sans` 热切换。
- **独立 GUI scale**：不修改原版设置即可按 1/2/3/Auto 渲染。
- **中文 IME**：输入框由 adapter 托管原版 `EditBox`。
- **浮层与错误隔离**：Modal、Tooltip、Toast、ContextMenu、PanelFrame；单个控件异常不会中断整帧。
- **游戏对象**：物品槽、物品网格、流体槽、实体预览、通用 3D 模型预览（可选隐藏外壳），全部通过句柄接口隔离原生类型。
- **两种接入方式**：源码 / Maven，或下载单 jar 独立前置 mod。

## 运行要求

| 项 | 版本 |
| :--- | :--- |
| Minecraft Java Edition | 26.2 |
| Fabric Loader | 0.19.3 或更高 |
| Fabric API | 0.161.0+26.2（运行时） |
| Java | 25 |
| 环境 | 客户端 |

26.2 不再混淆，因此不需要 Yarn / Mojang mappings。

## 两种使用方式

1. **独立前置 mod**：从 [GitHub Releases](https://github.com/GeminiAlpha-1/HiOre/releases) 下载 `hiore-26.46.57+26.2.jar`，放入 `mods/`；jar 内嵌 `core/layout/theme/components`。
2. **源码 / Maven**：克隆仓库，`publishToMavenLocal` 后用 `modImplementation` 依赖 adapter；四个纯 Java 模块通过 POM 传递。

详见 [安装](Installation) 与 [接入](Getting-Started)。

## 文档导航

- [安装](Installation)
- [快速开始](Getting-Started)
- [架构与模块](Architecture)
- [主题与字体](Theming-Fonts)
- [组件总览](Components)
- [基础控件](Components-Basic)
- [导航与选择](Components-Navigation)
- [滚动与页面布局](Components-Scrolling-Layout)
- [浮层与反馈](Components-Overlays)
- [游戏对象](Components-Game-Objects)
- [自定义绘制](Custom-Rendering)
- [演示 mod](Showcase)
- [版本号规则](Versioning)
- [常见问题](FAQ)

## 当前版本

当前发布版本：**26.52.57+26.2**

上一版本：**26.46.57+26.2**。本版为 GUI 能力扩展（E1–E6）：`LayoutStyle` 新增 `position/wrap/inset/maxSize/flexShrink/margin` 与无绘制容器 `OreBox`；`FitPolicy.CONTAIN` 等比自适应；`OreModal` 自定义内容与多层弹窗栈；`OreItemSlot` 单数与动态数量色；`OreIconButton`（含 `MENU` 汉堡图标）；跨模组切换器 `HiOreScreenRegistry` + 可绑定全局快捷键。新增 2 个控件（共 32），Showcase 24 页。

版本号含义见 [版本号规则](Versioning)。

## 许可与免责声明

HiOre 以 **LGPL-3.0-only** 发布。内置字体与第三方许可见仓库的 `NOTICE` / `LICENSE`。本项目与 Mojang Studios、Microsoft 无隶属或官方关系；Minecraft 是 Mojang Studios 的商标。