# 浮层与反馈

HiOre 的浮层由 `OverlayManager` 统一管理，层级从低到高：内容、Popup、Tooltip、Toast、Modal。

## OreModal

**自 26.56.79 起**　`SceneBuilder.modal(...)` 实例化后自动进入浮层栈，不占用普通布局空间。弹窗和切换抽屉按打开顺序叠放，只有最上层接收输入。自定义弹窗中的下拉菜单展开时，第一次按 Esc 关闭菜单，第二次关闭弹窗。

```java
.modal(ModalSize.DIALOG_MD, "Confirm", "Apply these settings?")
```

- 尺寸：`CONFIRM_SM`、`DIALOG_MD`、`FULLSCREEN`。
- 打开时锁定焦点；Esc 关闭最上层 Modal。
- 直接构造时可 `setOpen(true)`、读取 `isFocusLocked()` 与 `setViewport(Rect2f)`。
- 不要在业务层自绘遮罩；使用 Modal。
- **自定义内容模式（`26.52.57+26.2`）**：`new OreModal(ctx, title, OreWidget content, float width, float height)` 可内嵌任意控件（按钮、文本框、滚动区）。内容由内部子 `ComponentTree` 驱动：点内部控件正常触发且**不关闭**；点遮罩 / 右上 × / ESC 关闭并触发 `setOnClose(Runnable)`（每次 open→close 一次）。可选 `setShowHeader/setShowCloseButton/setCloseOnBackdropClick`。
- **多层弹窗栈**：多个 Modal 可叠加，只有栈顶接收输入；`OverlayManager.closeTop()` 只关闭栈顶并恢复下层交互。

## OreModSwitcherDrawer

跨模组切换抽屉（自 `26.52.57+26.2`）。停靠视口左侧宽 160px，模态层（`OverlayManager.Layer.MODAL`），顶部标题栏 + 关闭 ×，下方条目列表（图标 + 名称），当前项左侧 `ACCENT` 强调条；点条目关闭并回调选中 id，点右侧遮罩 / ESC / × 关闭。

```java
host.openModSwitcher("hiore:showcase");
```

结合 `HiOreScreenRegistry` 注册可切换界面，并由全局键 `key.hiore.open_menu`（默认未绑定，可在按键设置绑定）触发 `openLastOrDefault()`。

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
- 键盘只消费显式绑定键；`Esc` 只关闭 HiOre 的最上层浮层。
- 渲染中不要修改浮层状态；状态推进放在 update/事件回调。
- 浮层渲染、输入、update 都按 entry 隔离，单个浮层异常不会中断整帧。
## 开发版 · 聚合页快捷键

以上快捷键行为适用于已发布的 26.56.79+26.2。开发版在游戏内没有打开其他界面时，使用同一按键直接打开模组中心。左侧抽屉仍只显示主动注册的可用页面。

在 Fabric 元数据的 `depends` 中声明 `hiore` 即可被发现。客户端初始化时可调用 `HiOreModCatalog.registerLauncher(modId, opener)` 提供入口，无需单独绑定按键。已有切换项可使用 `modId:页面名` 归入同一卡片，独立 launcher 优先。没有入口时仅允许收藏。收藏按模组 ID 保存至 `config/hiore-favorites.txt`。
