# 基础控件

本页覆盖 13 个原子/表单控件。所有示例都使用 `SceneBuilder`；完整代码可在 Showcase 与 `HiOreSceneDemoScreen` 中看到。

## 文本与装饰

### OreLabel

```java
.label("Section title", TypeRole.HEADING, LabelOverflow.ELLIPSIS)
.label("Long text that may wrap", TypeRole.BODY, LabelOverflow.WRAP)
```

- `TypeRole` 决定字号/字重：`TITLE`、`HEADING`、`BODY`、`CAPTION` 等。
- `LabelOverflow`：`CLIP`、`ELLIPSIS`、`WRAP`。
- 控件内的文本宽度来自布局约束；不要在业务层用 `Font.width()` 手动测量。

### OreDivider

```java
.divider(Orientation.HORIZONTAL)
```

水平分隔线占满父容器；垂直分隔线用于行内分组。

### OreIcon

```java
.icon(OreIcons.CHECK, SizeToken.ICON_SM)
.icon(OreIcons.SEARCH, SizeToken.ICON_MD)
```

- 内置：`CHECK`、`CHEVRON_DOWN`、`CLOSE`、`SEARCH`、`DOT`、`PLUS`、`MENU`（16×16 汉堡）。
- 只支持 8/16/32 单色网格；`IconRegistry.register(IconKey, IconSpec)` 注册自定义点阵。
- `IconSpec.ofStrings("..##....", ...)` 自动推断网格；非法行宽会被拒绝。
- 16/32 大图标按行游程提交；不要在高密度列表中大量使用 32×32。

#### 本地 SVG 图标（开发版）

使用 `dev.hiore.components.IconRegistry` 在客户端初始化时一次性注册本地 SVG 源码。该入口尚未随 `26.56.79+26.2` 发布。

```java
IconKey bolt = IconKey.of("example:bolt");
IconRegistry.registerSvg(bolt, """
        <svg viewBox="0 0 24 24">
          <path fill="currentColor" d="M14 1 3 14H10L9 23 21 9H14Z"/>
        </svg>
        """);
sceneBuilder.icon(bolt, SizeToken.ICON_LG);
```

- 可复用同一个键调用 `iconButton`。传入源码字符串，不传文件名或 URL。使用 viewBox 或正宽高。支持 path（含曲线、弧）、g、rect、circle、ellipse、line、polygon、polyline、填充和描边。
- 注册时保存矢量路径。客户端按目标物理像素抗锯齿绘制并缓存，缩放变化时从路径重新生成。首次显示需等待客户端准备纹理。单边上限 4096 像素。
- 工作室 Logo 可使用 `sceneBuilder.icon(logo, SizeToken.LOGO_LG)`，LOGO_SM、MD、LG 为 32、64、128 个 GUI 单位。多色图形推荐 #RGB、#RGBA、#RRGGBB、#RRGGBBAA。默认填充黑色，主题图标请显式使用 currentColor。支持分组变换与填充、描边透明度。

- 使用静态 SVG 子集。文字请先转路径，CSS 请展开为属性，渐变、滤镜、遮罩、外链、脚本和动画不支持。组透明度按各图形计算。无效输入或相同键注册不同源码会抛出 IllegalArgumentException。SVG 与点阵共享键空间，用 getSvg 查询矢量文档。

### OreIconButton

```java
.iconButton(OreIcons.MENU, 16, () -> openMenu())
.iconButton("mymod:textures/gui/icon.png", 16, () -> run())
```

- 无边框图标按钮（自 `26.52.57+26.2`）：默认无背景无边框，hover 轻微底色；图标在 bounds 中居中。
- 两种模式：内置 `IconKey` 点阵，或外部纹理 id（缺失/非法时静默占位并限频日志）。
- `setActive(true)` 使用 `ACCENT_DEFAULT`；`setIconColor/setHoverColor` 改色；`setHitPadding` 扩大命中。

本版支持 Token 重载。若使用外部纹理，在派生主题上配置资源路径。

```java
var theme = OreTokens.DARK.derive()
        .override(AssetKey.ICON_BUTTON_TEXTURE, "mymod:textures/gui/icon.png")
        .build();
var scene = SceneBuilder.create(SceneSize.MEDIUM).theme(theme)
        .iconButton(OreIcons.MENU, SizeToken.ICON_LG, this::openMenu)
        .iconButton(AssetKey.ICON_BUTTON_TEXTURE, SizeToken.ICON_MD, this::run)
        .build();
```

同一主题的按钮共享该纹理键。直接构造按钮时可用 `setTexture(AssetKey.ICON_BUTTON_TEXTURE)` 切换纹理，用 `setHitPadding(Space.XS)` 调整命中区域。旧版整数尺寸和字符串入口保留。

### OreSurface

```java
.surface(SurfaceVariant.PANEL, SizeToken.MODAL_W_MD, SizeToken.MODAL_H_MD,
        SceneBuilder.column()
                .label("Panel content")
                .button("OK", ButtonVariant.PRIMARY, ControlSize.MD, () -> {}))
```

变体：

- `PANEL`：页面/面板主背景；
- `CARD`：内容卡片；
- `WELL`：内凹区域；
- `TOOLBAR`：顶部/侧边工具条。

`OreSurface.setCustomRender(...)` 是自绘入口，见 [自定义绘制](Custom-Rendering)。

## 表单与操作

### OreButton

```java
.button("Primary", ButtonVariant.PRIMARY, ControlSize.MD, this::onPrimary)
.button("Secondary", ButtonVariant.SECONDARY, ControlSize.SM, this::onSecondary)
.button("Delete", ButtonVariant.DANGER, ControlSize.MD, this::onDelete)
.button("Hero", ButtonVariant.HERO, ControlSize.LG, this::onHero)
.button("Ghost", ButtonVariant.GHOST, ControlSize.MD, this::onGhost)
```

- `PRIMARY`：主操作；`SECONDARY`：次操作；`DANGER`：破坏性操作；`HERO`：大标题按钮；`GHOST`：低强调。
- `ControlSize.SM/MD/LG` 控制高度与字号。
- 回调在按钮释放时触发；不要在回调里触发布局计算。

### OreToggle

```java
.toggle(true)
.toggle(true, on -> saveFlag(on))   // 交互回调
```

直接构造时用 `setOn(boolean)`（不触发回调）、`setOnChanged(Consumer<Boolean>)` 注册交互回调。与 `ChoiceBox` 不同，Toggle 是开关而不是多选项。

开发版提供 `OreTokens.DARK.derive().toggleAppearance(ToggleAppearance.ROUNDED).build()`。在挂载时传入主题即可单独选择 ORE、FLAT 或 ROUNDED。开关操作、声音和键盘焦点语义保持一致。

### OreChoiceBox

```java
.choiceBox(ChoiceMode.CHECKBOX_MULTI, true)
.choiceBox(ChoiceMode.RADIO_SINGLE, false)
```

- `CHECKBOX_MULTI`：复选；`RADIO_SINGLE`：单选。
- 选中态使用内置 DOT 点阵；不要再用额外图标模拟。
- 开发版新增 `setOnChanged(Consumer<Boolean>)` 交互回调；程序化 `setSelected(boolean)` 保持静默不触发。

### OreSlider

```java
.slider(0.4f)
.slider(0.4f, v -> saveVolume(v))             // 交互回调
.slider(SliderMode.DISCRETE_TICKS, 0.5f)
```

- `CONTINUOUS`：连续值；`DISCRETE_TICKS`：离散刻度。
- `setOnChanged(Consumer<Float>)` 在用户拖动/按键改变数值时回调；程序化 `setValue` 不触发。
- 支持拖拽、方向键、指针捕获；值范围 0..1。
- 数值是业务状态，允许 `float`；尺寸/颜色仍必须 Token 化。

### OreProgressBar

```java
.progressBar(ProgressStyle.CONTINUOUS, 0.6f)
.progressBar(ProgressStyle.SEGMENTED, 0.8f)
.progressBar(ProgressStyle.INDETERMINATE, 0f)
```

不确定进度用 `Spinner`，不要给 ProgressBar 一个虚假的值。

### OreTextField

```java
.textField("hello")
.textField(InputValidation.INT, 8, "42")
.textField(InputValidation.SEARCH, 64, "")
```

- `InputValidation`：`TEXT`、`INT`、`FLOAT`、`SEARCH`。
- 自 26.56.79 起通过 `HiOreHost.mount(screen, scene)` 为 `SceneBuilder.textField` 的 TEXT、SEARCH 字段分别创建原版 `EditBox`。原版处理预编辑和提交，组件同步文本与光标。失焦或卸载时，若先前的宿主控件仍在 Screen 中则恢复其焦点。INT、FLOAT 保留本地校验。HUD 仅展示。
- 开发版已补充长文本内容区水平裁剪与光标跟随滚动、鼠标点击定位/拖拽选区、键盘 `Shift` 扩展 / `Ctrl+A` / 选区复制与替换（无选区 `Ctrl+C` 保持复制全文），以及托管 `EditBox` 路径下的 32 步 `Ctrl+Z` 撤销与光标位置恢复（组合态 preedit 期间不拦截），`MODERN`/`SOFT` 主题同步提供对应 `ColorRole.SELECTION` 高亮。
- 只会绘制 HiOre 外观；不要自行创建原版输入框绕过主题。

### OreSpinner

```java
.spinner()
```

8×8 像素环放大；无进度语义。用于加载/等待状态。

### OreBadge

```java
.badge("NEW", BadgeSeverity.INFO)
.badge("Deprecated", BadgeSeverity.WARNING)
.badge("Failed", BadgeSeverity.ERROR)
```

严重级别：`NEUTRAL`、`INFO`、`SUCCESS`、`WARNING`、`ERROR`。

### OreKeybind

```java
.keybind(KeyConflictPolicy.WARN, GLFW.GLFW_KEY_O)
.keybind(KeyConflictPolicy.WARN, GLFW.GLFW_KEY_O, code -> saveKey(code))  // 捕获完成回调
```

- `WARN`：冲突时红色外框 + Tooltip；`ALLOW`：允许冲突。
- 键码使用 GLFW key code；显示名与冲突检测由 adapter 处理。
- `setOnChanged(IntConsumer)` 在捕获成功时回调新键码；捕获中按 `Esc` 取消并保留原键。
- 不要用字符串键名作为主创建路径。

## 组合示例

```java
SceneBuilder.create(SceneSize.MEDIUM)
        .label("Account", TypeRole.HEADING, LabelOverflow.ELLIPSIS)
        .divider(Orientation.HORIZONTAL)
        .textField(InputValidation.TEXT, 32, "Player")
        .toggle(true)
        .choiceBox(ChoiceMode.CHECKBOX_MULTI, true)
        .slider(SliderMode.CONTINUOUS, 0.5f)
        .progressBar(ProgressStyle.CONTINUOUS, 0.5f)
        .badge("OK", BadgeSeverity.SUCCESS)
        .keybind(KeyConflictPolicy.WARN, GLFW.GLFW_KEY_O)
        .button("Save", ButtonVariant.PRIMARY, ControlSize.MD, () -> {})
        .build();
```

所有尺寸、颜色、圆角、时长都应从 Token 选择；不要在业务界面写 `0x` 色值或裸像素。