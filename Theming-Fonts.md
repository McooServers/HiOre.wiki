# 主题与字体

## Token 类型

| 类别 | 类型 | 例子 |
| :--- | :--- | :--- |
| 颜色 | `ColorRole` | `TEXT_PRIMARY`、`ACCENT`、`SURFACE_CARD`、`BORDER_OUTER` |
| 间距 | `Space` | `XXS`、`XS`、`SM`、`MD`、`LG` |
| 尺寸 | `SizeToken` | `CONTROL_HEIGHT_MD`、`ICON_SM`、`MODAL_W_MD` |
| 圆角 | `Radius` | `SM`、`MD`、`PILL` |
| 边框 | `Border` | `HAIRLINE`、`THICK` |
| 字体角色 | `TypeRole` | `TITLE`、`HEADING`、`BODY`、`CAPTION` |
| 动效 | `Motion` | `FAST`、`BASE`、`SLOW` |
| 资源 | `AssetKey` | `PANEL_NINE_SLICE`、`SHADER_SDF_UI` |
| 音效 | `SoundRole` | 语义音效键 |

业务组件参数只接受这些类型；数值型状态（滑块值、进度、滚动偏移）允许 `float`/`int`。

## 内置主题

```java
SceneBuilder.create(SceneSize.MEDIUM)
        .theme(OreTokens.DARK)
        .label("Dark theme")
        .build();
```

`OreTokens.DARK` 是内置值表。需要派生主题时：

```java
OreTheme theme = OreTokens.DARK.derive()
        .override(Space.MD, 10)
        .override(SizeToken.CONTROL_HEIGHT_MD, 22)
        .build();
```

颜色/字体/资源覆盖使用对应的 `override(ColorRole, int)`、`override(TypeRole, TypeStyle)`、`override(AssetKey, String)`。第三方 mod 优先注册自己的 Token 变体，不要在业务界面写裸色值。

## 按钮外观（开发版）

此入口尚未随 `26.56.79+26.2` 发布。使用开发版时，将派生主题传入新挂载的页面即可复用相同的场景描述与回调。

```java
import dev.hiore.theme.ButtonAppearance;
import dev.hiore.theme.OreTheme;
import dev.hiore.theme.OreTokens;

// 在页面创建代码中
OreTheme theme = OreTokens.DARK.derive()
        .buttonAppearance(ButtonAppearance.ROUNDED)
        .build();
HiOreHost.mount(screen, scene, theme);
```

- `ORE` 为默认值，保留像素立体按钮和 HERO 阴影。
- `FLAT` 使用矩形底色。`ROUNDED` 使用主题的 `Radius.LG`。两者的文字均按完整高度居中，GHOST 仅在悬停、按压时显示底色。
- 外观只影响 `OreButton`。按钮用途仍由 `ButtonVariant` 决定，状态色、焦点、键鼠与音效契约不变。`derive()` 继承外观。挂载时选择初始主题，运行中可以显式切换兼容的主题。

## 表单主题与运行中切换（开发版）

以下 API 尚未随 `26.56.79+26.2` 发布。默认沿用 `OreTokens.DARK`。Modern 提供蓝色直角表单，Soft 提供紫色圆角表单与弹簧动效。已覆盖面板、卡片、工具栏、凹槽、按钮、开关、选择框、滑块、输入框（`FLAT`/`ROUNDED` 水平内边距 6px，`Soft` 下 `SURFACE_SUNKEN` `#131020` 与 `ACCENT_DEFAULT` 底线），以及复合与辅助控件（`OreTabs`、`OreToolCard`、`OreScrollPane`、`OreDropdown`、`OreModal`、`OreToast`、`OreTooltip`、`OreContextMenu`、`OreAccordion`、`OreProgressBar`）。

```java
HiOreHost host = HiOreHost.mount(screen, scene, OreTokens.MODERN);
// 在客户端线程的事件回调中切换，保留原组件实例和焦点。
host.setTheme(OreTokens.SOFT);
host.setTheme(OreTokens.SOFT.derive().reducedMotion(true).build());
```

- `setTheme` 要求间距、尺寸、描边、排版、资源和音效映射兼容。变更这些配置需要重新挂载，不兼容的切换会抛出 IllegalArgumentException，原主题不变。
- `formAppearance(FormAppearance.FLAT)` 可单独覆盖表单和容器，按钮与开关仍可独立指定外观。
- `reducedMotion(true)` 使按钮状态过渡、圆角开关/滑块滑动与 Tab 活动指示条即时完成。圆角开关、滑块与 Tab 指示条响应用户输入时可以中途反向，程序赋值直接到位且不触发交互回调。

## 状态样式

- 按钮状态由 `OreTheme.state(ButtonVariant, ControlState)` 提供。
- 变体：`PRIMARY`、`SECONDARY`、`DANGER`、`HERO`、`GHOST`。
- 状态：默认、悬停、按下、禁用、聚焦等。
- 不要为单个按钮重写颜色；使用变体或主题覆盖。

## 字体

```java
OreFonts.setBodyFamily(OreFonts.Family.DEFAULT);  // Minecraft Ten + 默认正文
OreFonts.setBodyFamily(OreFonts.Family.HARMONY);  // HarmonyOS Sans
```

- 切换下一帧生效，无需重启或重载资源。
- 标题仅纯 ASCII 时使用 `Minecraft Ten`；含中文/非 ASCII 时回退正文默认字体（避免缺字方框）。正文/控件字体跟随 `Family`。
- 字体缓存按 `FontSet` 代次重建；资源重载窗口期会跳过异常帧。
- 只使用内置字体，不要在业务层直接加载任意 TTF 绕过字体系统。

## 独立 GUI scale

```java
OreGuiScale.setOverride(OreGuiScale.SYNC); // 跟随原版
OreGuiScale.setOverride(2);                // 固定为 2
```

- `SYNC`（0）跟随原版 GUI scale；`1..N` 为 HiOre 独立 scale。
- `OreGuiScale.width()/height()` 给出 HiOre 视口；输入坐标用 `toOreX/toOreY`。
- 不要直接读窗口设备像素；控件统一走 HiOre 视口。
- 修改 scale 后不要在渲染中立即重建布局；让下一帧的脏标记处理。

## 性能与一致性

- 不要用百分比推导状态色；状态色来自 `OreTheme`。
- 不要在热路径创建主题或 Token 查询缓存；Token 查询是轻量的。
- 新增 Token 时同步更新主题值表与文档；不要让业务层出现魔法数。