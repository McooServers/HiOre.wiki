# 组件总览

HiOre 共 **30 个控件**（v1 20 + v2 10）。全部通过 `SceneBuilder` 可达；需要更细粒度控制时，也可以直接构造对应的 `Ore*` 类并加入 `ComponentTree`。

> `OreModelPreview` 自 **26.44.52+26.2** 起提供；上一版本 `26.43.52+26.2` 为 29 个控件。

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