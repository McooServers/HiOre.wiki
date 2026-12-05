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

- 只实例化可视区 ± 1 屏的行，适合长列表。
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

`row` / `column` 是普通 `OreSurface(CARD)` 的布局方向封装；它们参与包围盒层级推断，不是透明分组层。

## PageLayout 模板

`dev.hiore.components.layout.PageLayout` 是**组合工厂**，不是第 30 个控件，也不新增渲染路径。

| 模板 | 结构 |
| :--- | :--- |
| `topNav` | 纵向面板：顶部 toolbar（brand + 水平 Tabs + actions）+ 内容 |
| `sidebar` | 横向面板：左侧 Card（垂直 Ghost Button）+ 右侧内容 Card |
| `singlePage` | ScrollPane 包裹纵向 sections（Card + Heading + Divider） |
| `columns` | 横向面板：固定 Token 宽度列或 `flexGrow` 权重列 |

API：

```java
PageLayout.topNav(context, NavSpec.of("HiOre", items), content);
PageLayout.sidebar(context, SidebarSpec.of("Menu", items), content);
PageLayout.singlePage(context, List.of(Section.of("Section", content)));
PageLayout.columns(context, List.of(
        ColumnSpec.flex(left, 2),
        ColumnSpec.fixed(right, SizeToken.TAB_STRIP_WIDTH)));
```

`NavSpec` / `SidebarSpec` / `Section` / `ColumnSpec` / `NavItem` / `SidebarItem` 都是 typed records；宽度走 `SizeToken`，比例走 `int`。

> `PageLayout` 返回 `OreWidget`，需要 `ComponentContext` 与宿主/`ComponentTree`，属于 adapter 级高级用法。普通 Screen 优先用 `SceneBuilder`；不要把 `PageLayout` 作为新的渲染路径。

## 约束

- 不支持 percent 宽度、media query、响应式断点。
- 不用全屏透明容器做布局分组。
- 滚动偏移属于数值状态，允许 `float`；外观参数必须 Token 化。