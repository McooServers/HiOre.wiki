# 架构与模块

HiOre 按职责拆成七个模块，依赖方向严格单向。

| 模块 | 职责 |
| :--- | :--- |
| `hiore-core` | 纯 Java 基元：矩形、Insets、颜色、缓动、文本几何、像素吸附、对象池 |
| `hiore-layout` | vendored taffy 桥接、LayoutNode 树、脏标记、两趟布局、ViewportClamp |
| `hiore-theme` | 语义 Token、`OreTheme` 实例、状态矩阵、内置暗色值表 |
| `hiore-components` | 32 个控件、Scene DSL、焦点/输入、OverlayManager、平台接口 |
| `hiore-adapter-262` | 唯一引用 Minecraft/Fabric 的模块：渲染、字体、资源、声音、输入、Screen 宿主 |
| `hiore-official-example` | 开发/发布用 Showcase 示例 |
| `hiore-consumer-test` | 只依赖公开 API 的编译期消费方 |

## 依赖方向

```text
hiore-core  ←  hiore-layout  ←  hiore-components
     ↑            ↑                  ↑
     └── hiore-theme ─────────────────┘

hiore-adapter-262  →  hiore-components
hiore-official-example / hiore-consumer-test  →  公开 API
```

- `core/layout/theme/components` 不 import `net.minecraft`、`com.mojang`、`net.fabricmc`。
- 只有 `hiore-adapter-262` 可以接触 MC 26.2。
- 纯 Java 模块可以单独用于布局/主题/场景构建，不要求启动游戏。

## 公开 API 分层

| 包 | 用途 |
| :--- | :--- |
| `dev.hiore.api` | 零依赖基础契约：`HiOre`、`OreScene`、`OreCanvas`、`SceneSize` |
| `dev.hiore.components.scene` | `SceneBuilder` / `SceneModel` / `SceneInstance` |
| `dev.hiore.components.layout` | `PageLayout` 四种页面模板 |
| `dev.hiore.components.render` | `OreCustomRender` / `CustomRenderContext` 逃生舱 |
| `dev.hiore.adapter262` | 26.2 宿主 API：`HiOreHost`、`OreFonts`、`OreGuiScale`、句柄实现；模型预览由 `IModelPreviewRenderer` 注入，`OreGuiRenderState` 暴露自定义 PIP 状态 |

`SceneModel` 可以在没有 Minecraft 的环境里构建；真正实例化时才需要 `ComponentContext`。

## 一帧的管线

```text
input → update(dt) → layout（仅脏节点） → extract（提交渲染状态） → 原版 render
```

- 控件只在 `update` 中推进状态。
- 布局只在脏标记后计算；不会每帧全树重算。
- 控件绘制只提交图元。请在更新或布局阶段准备文本与几何数据，避免在绘制时修改状态、触发布局或创建临时对象。原版客户端记录渲染状态仍会产生分配。
- 所有 `push*` 必须配对 `pop*`，退出时恢复裁剪、矩阵、透明度和 pipeline。

## 宿主生命周期

`HiOreHost.mount(screen, scene)`：

1. 按 Screen identity 去重；
2. 在 `Screen.init` 时挂载；
3. 开发版在 `beforeExtract` 中先更新一次，再布局并按当前边界刷新悬停。挂载与 resize 只布局，不额外推进时间。
4. 输入进入 `ComponentTree`；
5. 窗口 resize 后重绑 tick 与 remove 钩子；
6. Screen 移除时调用 `unmount()`。

## 故障隔离

- `ComponentTree` 对每个控件的 `update/render/input/wheel/hitTest` 做隔离。
- 子节点 layout 失败时退化为逐子独立布局。
- 焦点、悬停、`isFocusable`、`children`、`collectFailures` 均逐控件隔离。
- 浮层渲染/输入/update 逐 overlay 隔离。
- 一个坏控件只会被 quarantine，不会拖垮整帧。

## 主题模型

- 颜色是 `ColorRole`，尺寸是 `Space` / `SizeToken`，圆角是 `Radius`，时长是 `Motion`，资源是 `AssetKey`。
- `OreTokens.DARK` 是内置值表；业务通过 Token 查询，不写死色值。
- 状态样式由 `OreTheme.state(ButtonVariant, ControlState)` 提供。

更多：[主题与字体](Theming-Fonts)、[组件总览](Components)。