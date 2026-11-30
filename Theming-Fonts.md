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
- 标题始终使用 `Minecraft Ten`；正文/控件字体跟随 `Family`。
- 字体缓存按 `FontSet` 代次重建；资源重载窗口期会跳过异常帧。
- 只使用内置字体，不要在业务层直接加载任意 TTF 绕过字体系统。

## 独立 GUI scale

```java
OreGuiScale.setOverride(OreGuiScale.SYNC); // 跟随原版
OreGuiScale.setOverride(2);                // 固定为 2
```

- `SYNC`（0）跟随原版 GUI scale；`1..N` 为 OreUI 独立 scale。
- `OreGuiScale.width()/height()` 给出 OreUI 视口；输入坐标用 `toOreX/toOreY`。
- 不要直接读窗口设备像素；控件统一走 OreUI 视口。
- 修改 scale 后不要在渲染中立即重建布局；让下一帧的脏标记处理。

## 性能与一致性

- 不要用百分比推导状态色；状态色来自 `OreTheme`。
- 不要在热路径创建主题或 Token 查询缓存；Token 查询是轻量的。
- 新增 Token 时同步更新主题值表与文档；不要让业务层出现魔法数。