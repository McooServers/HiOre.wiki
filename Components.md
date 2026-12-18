# 组件总览

已发布版共 **32 个控件**（v1 20 + v2 10 + E 扩展 2：`OreIconButton`、`OreModSwitcherDrawer`）。全部通过 `SceneBuilder` 可达；需要更细粒度控制时，也可以直接构造对应的 `Ore*` 类并加入 `ComponentTree`。

> E1–E6 扩展（`26.52.57+26.2`）在不破坏既有 API 的前提下新增：布局定位/`wrap`/`OreBox` 容器、`FitPolicy` 等比自适应、`OreModal` 自定义内容与多层弹窗栈、`OreItemSlot` 单数与动态数量色、`OreIconButton`、跨模组切换器。`OreBox` 为无绘制布局容器，不计入控件（同 `OreLayoutGroup`）。

## 基础原子与表单（13）

| 控件 | SceneBuilder | 说明 |
| :--- | :--- | :--- |
| `OreLabel` | `label(...)` | 文本、换行、省略、对齐 |
| `OreDivider` | `divider(Orientation)` | 1px 双色分隔线 |
| `OreIcon` | `icon(IconKey, SizeToken)` | 8/16/32 单色点阵 |
| `OreSurface` | `surface(...)` / `row` / `column` | 面板、卡片、井槽、工具栏 |
| `OreButton` | `button(...)` | PRIMARY / SECONDARY / DANGER / HERO / GHOST |
| `OreToggle` | `toggle(bool)` | 开关 |
| `OreChoiceBox` | `choiceBox(ChoiceMode, bool)` | 复选 / 单选 |
| `OreSlider` | `slider(...)` | 连续 / 分段 |
| `OreProgressBar` | `progressBar(...)` | 连续 / 分段 / 不确定 |
| `OreTextField` | `textField(...)` | 文本、整数、浮点、搜索；中文 IME |
| `OreSpinner` | `spinner()` | 不确定进度环 |
| `OreBadge` | `badge(text, severity)` | 状态徽章 |
| `OreKeybind` | `keybind(policy, keyCode)` | 键位绑定与冲突提示 |

详见 [基础控件](Components-Basic)。

## 导航与选择（5）

| 控件 | SceneBuilder | 说明 |
| :--- | :--- | :--- |
| `OreTabs` | `tabs(Orientation, labels)` | 可滚动标签条、图标、关闭/新建 |
| `OreTabView` | `tabView(placement, labels, pages)` | 标签条 + 内容页 |
| `OreSegmentedControl` | `segmentedControl(...)` | 分段选择 |
| `OreAccordion` | `accordion(...)` | 单开 / 多开折叠 |
| `OreDropdown` | `dropdown(size, items)` | 弹层下拉选择 |

详见 [导航与选择](Components-Navigation)。

## 滚动与布局（2 + 模板）

| 控件 | SceneBuilder | 说明 |
| :--- | :--- | :--- |
| `OreScrollPane` | `scrollPane(policy, content)` | 滚动、裁剪、拖拽拇指 |
| `OreVirtualList` | `virtualList(rowHeight, rows)` | 固定/估算行高虚拟列表 |

`PageLayout` 是组合模板，不是控件：Top Nav、Sidebar、Single Page、Columns。详见 [滚动与页面布局](Components-Scrolling-Layout)。

## 浮层与反馈（5）

| 控件 | SceneBuilder | 说明 |
| :--- | :--- | :--- |
| `OreModal` | `modal(size, title, body)` | 遮罩、尺寸档、焦点锁 |
| `OreTooltip` | `tooltip(text, placement)` | 延迟、换行、视口避让 |
| `OreToast` | `toast(text, severity)` | 队列、自动消失 |
| `OreContextMenu` | `contextMenu(entries)` | 右键菜单、危险项、勾选 |
| `OrePanelFrame` | `panelFrame(title, content)` | 可拖动标题栏面板 |

详见 [浮层与反馈](Components-Overlays)。

## 游戏对象（5）

| 控件 | SceneBuilder | 说明 |
| :--- | :--- | :--- |
| `OreItemSlot` | `itemSlot(...)` | 单物品槽、数量、耐久 |
| `OreItemGrid` | `itemGrid(columns, counts...)` | 物品网格 |
| `OreFluidSlot` | `fluidSlot(level)` | 流体槽、刻度 |
| `OreEntityPreview` | `entityPreview()` | PIP 实体预览与拖拽旋转 |
| `OreModelPreview` | `modelPreview(handle?)` | 通用 3D 模型预览：自由拖拽 / 自动环绕 / 固定正交 |

详见 [游戏对象](Components-Game-Objects)。

## 复杂布局

```java
SceneBuilder.create(SceneSize.LARGE)
        .row(SceneBuilder.column()
                .label("Left column")
                .button("Action", ButtonVariant.PRIMARY, ControlSize.MD, () -> {})
                .build())
        .column(SceneBuilder.column()
                .label("Full width")
                .scrollPane(ScrollBarPolicy.AUTO,
                        SceneBuilder.column().label("row 1").label("row 2"))
                .build())
        .build();
```

> `row` / `column` 返回的容器是普通 `OreSurface(CARD)`，不是透明分组层；不要用全屏透明容器做布局分组。需要无内层边框的扁平分组用 `group()` / `OreLayoutGroup`。
> `SceneModel` 自 `26.46.56+26.2` 起提供公开构造器（Token 尺寸），不经过 `SceneBuilder` 也可直接 `new SceneModel(...)` 并 `instantiate(context)`。宽场景（448 / 480）用 `SizeToken.SCENE_WIDE` / `SCENE_EXTRA_WIDE`（自 `26.46.57+26.2`）。

## E 扩展控件与能力（26.52.57+26.2）

| 名称 | 类型 | SceneBuilder / 入口 | 说明 |
| :--- | :--- | :--- | :--- |
| `OreIconButton` | 控件 | `iconButton(IconKey,String, int, Runnable)` | 无边框图标按钮：`IconKey` 或外部纹理、active=ACCENT、`hitPadding` 命中外扩、默认无背景 |
| `OreModSwitcherDrawer` | 控件 | `HiOreHost.openModSwitcher(currentId)` | 左侧 160px 跨模组切换抽屉，当前项强调条，点条目切换 |
| `OreBox` | 容器（不计控件） | `SceneBuilder.box(w,h,content)` | 无绘制布局容器，支持 `clipChildren` |
| `OreModal`（自定义内容） | 控件 | `new OreModal(ctx,title,OreWidget,w,h)` | 内嵌任意控件；多层弹窗栈 |
| `OreItemSlot`（增强） | 控件 | — | `setShowSingleCount` / `setCountArgb` / `setCountColor`，`bounds()` 居中 |
| `FitPolicy` | API 枚举 | `SceneBuilder.fitPolicy(FitPolicy.CONTAIN)` | 等比缩放适配视口（`minFitScale/maxFitScale/fitMargin`） |
| `HiOreScreenRegistry` | adapter API | `register/entries/availableEntries/open/openLastOrDefault` | 跨模组界面注册表 + 全局快捷键 `key.hiore.open_menu` |

`LayoutStyle`（E1）新增 `position(Position)`、`wrap(Wrap)`、`inset/left/top/right/bottom`、`maxWidth/maxHeight`、`flexShrink`、`margin`；`SceneBuilder.create(float,float)` 支持任意基准尺寸。

> 需要固定某个界面的 GUI scale 时用 `SceneBuilder.preferredGuiScale(int)`（`0` 跟随原版/全局；自 `26.53.62+26.2` 起），`HiOreHost` 只在当前界面的布局/渲染/输入/PIP 作用域内生效。

## 开发版 · 模组中心

新增第 33 个控件 `OreToolCard`。整卡响应打开，右上星标独立响应收藏。没有入口的卡片仍可收藏。使用 `dev.hiore.components.scene.ToolHubScene.create(source, labels, close)` 组合双列目录。数据源返回收藏优先的 Tool 列表，切换筛选或收藏时重新读取。画布按 16:9 等比适配窗口。
