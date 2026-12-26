# 滚动与页面布局

## OreScrollPane

```java
.scrollPane(ScrollBarPolicy.AUTO,
        SceneBuilder.column()
                .label("row 1")
                .label("row 2")
                .label("row 3"))
```

- `ScrollBarPolicy`：`AUTO`、`ALWAYS`、`HIDDEN`。
- `SceneBuilder.scrollPane(policy, content)` 默认**填满父可用高度**（`flexGrow=1` + 自适应高），适合整页长表单；需要固定高度用 `scrollPane(policy, SizeToken, content)`。
- 命中测试与指针事件会按 `scrollY` 换算，滚出视口的控件滚入后可正常点击。
- 使用 `minHeight` 锁定内容高度，避免被父 flex 压扁。
- 支持滚轮、拖动手柄、PageUp/PageDown、空闲淡出和裁剪。
- 滚动容器负责 scissor；不要自己再叠加 per-widget 文本裁剪。

## OreVirtualList

```java
.virtualList(20f, List.of("row 1", "row 2", "row 3", "row 4"))
```

- 列表只创建可视行和少量相邻缓存行。滚出缓存后，行控件可能重建，请按数据键保存选中状态。
- 开发版（尚未发布）会在估算行高回填时补齐短行，并在视口上方的行变高或变矮时调整滚动偏移。按住行内开关后滚动会取消本次按下，松开时不会误切换。
- 开发版支持用 Tab、Shift+Tab 和方向键在可见的可聚焦行之间导航。行完全滚出或数据替换时清除焦点。拖动滑块跨行时仍操作原滑块，滚动列表会取消拖动。
- 开发版支持点击复合行中的子控件。焦点移到可视区边缘后，Tab、Shift+Tab 和上下方向键可以滚动到相邻行。单行窗口中，上下键优先选择横向位置相近的控件。
- 固定行高用 `RowHeightPolicy.FIXED`；估算行高用 `ESTIMATED`（直接构造时）。
- 行高、滚动偏移是数值状态，可用 `float`；控件尺寸/色值仍用 Token。

## 行/列容器

```java
.row(SceneBuilder.column()
        .label("Left")
        .button("Action", ButtonVariant.PRIMARY, ControlSize.MD, () -> {})
        .build())
.column(SceneBuilder.column()
        .label("Right")
        .scrollPane(ScrollBarPolicy.AUTO, SceneBuilder.column().label("Content"))
        .build())
```

`row` / `column` 是普通 `OreSurface(CARD)` 的布局方向封装；它们参与包围盒层级推断，不是透明分组层。若需要**无每行内层边框**的扁平分组，用 `group()` / `OreLayoutGroup`（见下节）。

## 无绘制分组容器（OreLayoutGroup）

`SceneBuilder.group(direction, gap, content)` 返回 `OreLayoutGroup`：参与 `direction/gap/padding` 布局，但**不包 `OreSurface`、不提交像素**，所以没有背景/边框、不形成绘制层（不污染包围盒层级推断）。它不是控件。

```java
.surface(SurfaceVariant.CARD, SizeToken.MODAL_W_MD, SizeToken.MODAL_W_SM,
        SceneBuilder.column()
                .group(LayoutStyle.Direction.ROW, Space.MD,
                        SceneBuilder.column().label("分组1").slider(0.2f))
                .group(LayoutStyle.Direction.ROW, Space.MD,
                        SceneBuilder.column().label("分组2").slider(0.5f)))
```

- `group(direction, content)` 默认 gap `Space.XS`；直接构造用 `new OreLayoutGroup(context, direction).gap(Space).padding(Space)`。
- 对比：`.row()/.column()` 每组包一层 `CARD`（有内层边框）；`group()` 不包。
- 自 `26.46.55+26.2` 起提供。

## PageLayout 模板

`dev.hiore.components.layout.PageLayout` 是**组合工厂**，不是控件，也不新增渲染路径。

| 模板 | 结构 |
| :--- | :--- |
| `topNav` | 纵向面板：顶部 toolbar（brand + 水平 Tabs + actions）+ 内容 |
| `sidebar` | 横向面板：左侧 Card（垂直 Ghost Button）+ 右侧内容 Card |
| `singlePage` | ScrollPane 包裹纵向 sections（Card + Heading + Divider） |
| `columns` | 横向面板：固定 Token 宽度列或 `flexGrow` 权重列 |
| `settings`（开发版） | 顶栏（`TOOLBAR` 标题/副标题/操作）+ `AUTO` 滚动分组卡片与键值行（空态居中）+ 可选底栏 |
| `browser`（开发版） | 顶栏 + `OreTabs` / `SEARCH` `OreTextField` 筛选条 + `AUTO` 滚动目录/空态切换 + 底栏 |
| `dialog`（开发版） | 居中定宽卡片（`DialogSize.COMPACT`=`MODAL_W_SM` / `STANDARD`=`MODAL_W_MD`）+ 标题栏 + `AUTO` 滚动正文 + 右对齐操作栏 |

API：

```java
PageLayout.topNav(context, NavSpec.of("HiOre", items), content);
PageLayout.sidebar(context, SidebarSpec.of("Menu", items), content);
PageLayout.singlePage(context, List.of(Section.of("Section", content)));
PageLayout.columns(context, List.of(
        ColumnSpec.flex(left, 2),
        ColumnSpec.fixed(right, SizeToken.TAB_STRIP_WIDTH)));
// 开发版新增：
PageLayout.settings(context, SettingsSpec.of("设置", groups));
PageLayout.browser(context, BrowserSpec.of("目录", categories, items));
PageLayout.dialog(context, DialogSpec.of("确认", DialogSize.STANDARD, body, actions));
```

`NavSpec` / `SidebarSpec` / `Section` / `ColumnSpec` / `NavItem` / `SidebarItem` 都是 typed records；宽度走 `SizeToken`，比例走 `int`。

> `PageLayout` 返回 `OreWidget`，需要 `ComponentContext` 与宿主/`ComponentTree`，属于 adapter 级高级用法。普通 Screen 优先用 `SceneBuilder`；不要把 `PageLayout` 作为新的渲染路径。

## 约束

- 不支持 percent 宽度、media query、响应式断点。
- 不用全屏透明容器做布局分组；需要无绘制分组用 `OreLayoutGroup` / `group()`。
- 滚动偏移属于数值状态，允许 `float`；外观参数必须 Token 化。