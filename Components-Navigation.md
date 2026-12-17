# 导航与选择

## OreTabs

```java
.tabs(Orientation.HORIZONTAL, "Home", "Settings", "About")
```

- 支持 `TOP`/`BOTTOM`/`LEFT`/`RIGHT` 放置（直接使用 `OreTabs` 时）。
- `EQUAL`/`AUTO`/`FIXED` 三种宽度策略；`FIXED` 超宽省略。
- 支持图标前缀、关闭/新建按钮、溢出滚动。
- 直接构造时可用 `setOnSelect(IntConsumer)`、`setOnClose`、`setOnAdd`、`setScrollable`。

## OreTabView

```java
.tabView(OreTabs.TabPlacement.TOP,
        List.of("Overview", "Advanced"),
        List.of(
                SceneBuilder.column().label("Overview page"),
                SceneBuilder.column()
                        .label("Advanced page")
                        .button("Apply", ButtonVariant.PRIMARY, ControlSize.MD, () -> {})))
```

- 页面对象在切换时保留，不会每次重建。
- 标签条 + 内容区；`setContentVariant(SurfaceVariant)` / `setContentPadding(Space)` 可配置。
- TOP/LEFT 使用反向 flex 定位标签条；内容先绘制、标签条后绘制。
- 关闭/新建可选；`setCloseable(true)`、`setOnClose`、`setOnAdd`。

## OreSegmentedControl

```java
.segmentedControl(Orientation.HORIZONTAL, "Day", "Week", "Month")
```

井槽 + 选中凸起段；适合 2–5 个互斥选项。选项更多时用 Dropdown。

## OreAccordion

```java
.accordion(AccordionMode.SINGLE, "Details",
        SceneBuilder.column()
                .label("Collapsed content")
                .button("Action", ButtonVariant.SECONDARY, ControlSize.SM, () -> {}))
```

- `SINGLE`：一次只展开一个；`MULTI`：可同时展开多个。
- 内容在 header 之后插入；展开/收起不改变页面宽度。
- 直接构造时用 `addSection(IText, OreWidget)` / `setExpanded(index, boolean)`。
- 控件内部使用网格行与单一绘制源，避免双框/黑缝。

## OreDropdown

**自 26.56.79 起**　按 Esc 收起菜单后，`isOpen()` 返回 `false`，单击即可再次展开。在自定义弹窗内，菜单按内容视口定位，窗口大小改变后会重新定位。

```java
.dropdown(DropdownSize.STANDARD, "Option A", "Option B", "Option C")
```

- `COMPACT` / `STANDARD` / `FULL_WIDTH`。
- 弹层必须通过 `OverlayManager` 的 `POPUP` 层；`ComponentTree` 会自动注入，业务不要自己创建浮层。
- `setOnSelect(IntConsumer)` 返回选中索引；点击浮层外自动关闭。
- 不要用普通 `OreSurface` 手写一个“下拉列表”来绕过 OverlayManager。

## 选择建议

| 场景 | 控件 |
| :--- | :--- |
| 顶部/侧边多页面 | `OreTabs` / `OreTabView` |
| 2–5 个互斥选项 | `OreSegmentedControl` |
| 可折叠的多段设置 | `OreAccordion` |
| 选项较多、需要弹层 | `OreDropdown` |
| 右键操作 | `OreContextMenu`（见浮层页） |