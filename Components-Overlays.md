# 浮层与反馈

HiOre 的浮层由 `OverlayManager` 统一管理，层级从低到高：内容、Popup、Tooltip、Toast、Modal。

## OreModal

```java
.modal(ModalSize.DIALOG_MD, "Confirm", "Apply these settings?")
```

- 尺寸：`CONFIRM_SM`、`DIALOG_MD`、`FULLSCREEN`。
- 打开时锁定焦点；Esc 关闭最上层 Modal。
- 直接构造时可 `setOpen(true)`、读取 `isFocusLocked()` 与 `setViewport(Rect2f)`。
- 不要在业务层自绘遮罩；使用 Modal。

## OreTooltip

```java
.tooltip("Shown after hover", TooltipPlacement.AUTO_CURSOR)
```

- `TooltipPlacement`：`AUTO_CURSOR`、`TOP`、`BOTTOM`、`RIGHT`。
- 延迟 400ms，最大宽 200，超宽换行，自动避让视口边缘。
- 全局唯一：同一时刻只显示一个 tooltip；通过 `OverlayManager.Layer.TOOLTIP` 管理。
- 直接构造时用 `setShown(true/false)`。

## OreToast

```java
.toast("Saved", ToastSeverity.SUCCESS)
```

- `ToastSeverity`：`NEUTRAL`、`INFO`、`SUCCESS`、`WARNING`、`ERROR`。
- 默认停留 3.5s；队列上限 3，同 key 合并，错误可抢占。
- 直接构造时 `show()` / `show(seconds)`；过期由 `OverlayManager.update` 清理。
- 不要在每帧重复 `show()`，否则会刷屏。

## OreContextMenu

```java
.contextMenu(List.of(
        new ContextMenuEntry(new LiteralText("Open"), false, this::open),
        new ContextMenuEntry(new LiteralText("Delete"), true, this::delete)))
```

- 右键弹出，复用 Dropdown 的 Popup 视觉。
- 危险项使用 danger 配色；选中项显示 CHECK 与左侧强调条。
- 点击浮层外关闭；需要 `OverlayManager`，`ComponentTree` 会自动注入。
- 直接构造时 `open(x, y)` / `close()`。

## OrePanelFrame

```java
.panelFrame("Inspector", SceneBuilder.column()
        .label("Floating panel")
        .button("Close", ButtonVariant.SECONDARY, ControlSize.SM, () -> {}))
```

- 标题栏可拖动；拖动不改变布局尺寸。
- 默认只有关闭按钮；`open()` 以 `Layer.POPUP` 浮在页面上。
- 直接构造时 `setContent(OreWidget)`、`setOnClose(Runnable)`、`open()` / `close()`。

## 输入与关闭规则

- 只有命中自有元素时才消费指针；不抢宿主 Screen 的输入。
- 键盘只消费显式绑定键；`Esc` 只关闭 OreUI 的最上层浮层。
- 渲染中不要修改浮层状态；状态推进放在 update/事件回调。
- 浮层渲染、输入、update 都按 entry 隔离，单个浮层异常不会中断整帧。