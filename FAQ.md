# 常见问题

### 应该下载哪个 jar？

- 给整合包/客户端使用：`hiore-26.56.79+26.2.jar`（独立前置 mod，唯一内嵌全部模块的包）。
- 想看全部控件：再额外下载 `HiOreOfficialExample+3c3dfdb-26.2.jar`（Showcase，轻量 add-on，依赖前置 mod，本身不内嵌模块）。

两者**一起安装**：前置提供库，展示包提供界面，不会重复类。

### 需要 Fabric API 吗？

需要。运行时依赖 Fabric API `0.161.0+26.2`（或兼容版本）；HiOre 自身不复制 Fabric API。

### 支持 NeoForge / Forge 吗？

不支持；当前只提供 Fabric 26.2 的 adapter。

### 为什么要求 Java 25？

Minecraft 26.2 的运行时基线是 Java 25，HiOre 的 Gradle toolchain 也锁定 25。

### 26.2 为什么没有 mappings？

26.1 起 Minecraft 不再混淆；HiOre 不使用 Yarn/Mojang mappings，直接在 adapter 中引用 26.2 类。

### 为什么是 client-only？

HiOre 是界面库，不修改服务端逻辑。`fabric.mod.json` 的 environment 为 `client`，服务端不会加载 UI 类。

### 可以在自己的 Screen 里只挂一个按钮吗？

可以。最小用法是 `SceneBuilder.create(...).button(...)` + `HiOreHost.mount(this, scene)`；不需要接管整个 Screen 的渲染。

### 如何固定某个界面的 GUI Scale？

用 `SceneBuilder.preferredGuiScale(int)`（`0` 表示跟随原版/全局 override，`2` 表示固定 GUI Scale 2）：

```java
SceneBuilder.create(800f, 450f)
        .preferredGuiScale(2)
        .label("Fixed canvas")
        .build();
```

该缩放只由当前 `HiOreHost` 在自己的布局、渲染、输入逆变换与 PIP 路径内应用，不会改动其他界面的缩放；不要为此调用进程级 `OreGuiScale.setOverride`。

### 重复 mount 会怎样？

同一 Screen 上重复 `mount` 会复用已有 host，不会创建第二棵树。窗口 resize 后 tick 与 remove 钩子自动重绑。

### 如何提前销毁？

保留 `HiOreHost` 引用并调用 `unmount()`；一般只有需要确定性销毁时才需要手动调用。

### 输入框支持中文吗？

支持。`OreTextField` 由 adapter 托管原版 `EditBox`，中文 IME、候选窗、剪贴板、撤销可用。

### 如何切换字体？

```java
OreFonts.setBodyFamily(OreFonts.Family.DEFAULT);
OreFonts.setBodyFamily(OreFonts.Family.HARMONY);
```

下一帧生效，不需要重启。

### 开关 / 滑块 / 按键怎么拿到变化回调？

用带回调的重载，交互时触发，**不需要遍历组件树轮询**：

```java
SceneBuilder.create(SceneSize.LARGE)
        .toggle(true, on -> saveFlag(on))
        .slider(0.5f, v -> saveVolume(v))
        .keybind(KeyConflictPolicy.WARN, keyCode, code -> saveKey(code));
```

程序化调用 `setOn`/`setValue`/`setKeyCode` 不会触发回调；按键捕获中按 `Esc` 取消并保留原键。

### 中文标题为什么以前显示成方框？

旧版 `TypeRole.TITLE` 固定使用 `Minecraft Ten` 展示字体，该字体不含中文字形。自 `26.45.55+26.2` 起：标题仅纯 ASCII 时用 `Minecraft Ten`，含中文/非 ASCII 时自动回退正文默认字体，中文标题正常显示。

### 如何做“一个底板内多组字段、无每行内层边框”？

用无绘制的布局分组容器 `OreLayoutGroup` / `SceneBuilder.group()`（自 `26.46.55+26.2` 起）：

```java
SceneBuilder.create(SceneSize.MEDIUM)
        .surface(SurfaceVariant.CARD, SizeToken.MODAL_W_MD, SizeToken.MODAL_W_SM,
                SceneBuilder.column()
                        .group(LayoutStyle.Direction.ROW, Space.MD,
                                SceneBuilder.column().label("分组1").slider(0.2f))
                        .group(LayoutStyle.Direction.ROW, Space.MD,
                                SceneBuilder.column().label("分组2").slider(0.5f)));
```

`group()` 参与 `direction/gap/padding` 布局，但不包 `OreSurface`、不提交像素，所以**没有内层边框**；`.row()/.column()` 才会每组包一层 CARD。

### `SceneModel` 能直接 `new` 吗？

可以（自 `26.46.56+26.2` 起）。用公开构造器（Token 尺寸）：

```java
SceneModel model = new SceneModel(
        SizeToken.MODAL_W_MD, SizeToken.MODAL_W_MD,
        OreTokens.DARK, Space.XS, Space.XXS,
        List.of(ctx -> new OreLabel(ctx, new LiteralText("Hi"), TypeRole.BODY,
                LabelOverflow.CLIP, 200)));
SceneInstance instance = model.instantiate(componentContext);
```

`SceneBuilder.build()` 仍是推荐创建路径；直接构造适合已有 `IWidgetFactory` 集合的高级场景。

宽场景（448 / 480）用 `SizeToken.SCENE_WIDE` / `SizeToken.SCENE_EXTRA_WIDE`（自 `26.46.57+26.2` 起）。包内 `float` 构造器不公开（ArchUnit 禁止公开裸 float 尺寸），无需也不能再反射调用。

### 如何改变 GUI 缩放？

```java
OreGuiScale.setOverride(OreGuiScale.SYNC); // 跟随原版
OreGuiScale.setOverride(2);
```

不要在控件里直接读窗口设备像素。

### 可以做自定义图表/绘制吗？

可以，但只能用 `OreSurface.setCustomRender(OreCustomRender)`；不能直接访问 `IRenderContext`。

### 如何预览自定义 3D 模型（如 `.bbmodel`）？

使用 `OreModelPreview`，但模型解析与 PIP 提交由你的 adapter 实现 `IModelPreviewRenderer`，并通过 `HiOreHost.mount(screen, scene, renderer)` 注入。HiOre 只提供控件、布局、输入、占位与 PIP 提交点，不包含 `.bbmodel` 解析器。

- `FREE_ORBIT`：左键拖拽 + 滚轮缩放；
- `AUTO_ORBIT`：不可拖拽，斜上俯视恒速旋转；
- `FIXED`：不可拖拽/旋转，可设角度与正交投影。
- `setChromeVisible(false)`：隐藏边框与背景，只提交模型（使用完整 bounds）。

`OreModelPreview` 自 `26.44.52+26.2` 起提供；chrome 开关自 `26.45.52+26.2` 起提供。详见 [游戏对象](Components-Game-Objects)。

### 为什么业务代码不能写 `0x` 颜色？

颜色必须走 `ColorRole`；主题值表之外出现裸色值会被 Checkstyle 拦截。这样换主题/状态色不会分叉。

### 是否支持 HTML/CSS？

有可选的声明式输入层，但它只产出同一个 `SceneModel`，不是主路径；HiOre 不以“写 HTML/CSS 文件”为接入方式。

### 性能如何？

- 布局按脏节点重算，不是每帧全树；
- 稳态 300/1000 叶子节点的布局预算在 0.2/0.5ms 内；
- 单个控件异常会被隔离，不会拖垮整帧。

### 可以二次分发吗？

可以，遵循 LGPL-3.0-only。发布产物必须携带 `LICENSE` / `NOTICE`；不要打包基岩版提取纹理、未授权字体或其他受限资产。

### 如何做等比自适应缩放？

用 `SceneBuilder.fitPolicy(FitPolicy.CONTAIN)`（自 `26.52.57+26.2`）；`minFitScale` / `maxFitScale` / `fitMargin` 控制缩放范围与留边。基准画布始终按逻辑尺寸布局，渲染与输入侧统一变换，指针命中在缩放下保持正确。

### 如何弹出自定义内容弹窗？

用自定义内容模式 `new OreModal(ctx, title, content, width, height)`（自 `26.52.57+26.2`），把任意 `OreWidget` 作为内容；通过 `ComponentTree.overlayManager().push(modal, OverlayManager.Layer.MODAL)` 显示并 `setOpen(true)`。点内部控件不关闭，遮罩 / × / ESC 关闭并触发 `setOnClose`；多个 Modal 可叠加，仅栈顶接收输入。

### 跨模组切换器与全局快捷键？

用 `HiOreScreenRegistry.register(new Entry(id,title,icon,texture,priority,available,opener))` 注册界面；`HiOreHost.openModSwitcher(currentId)` 打开左侧抽屉。全局键 `key.hiore.open_menu` 默认未绑定，可在“控制→按键绑定”的 HiOre 分类里绑定，无界面（`screen==null`）时按下调用 `openLastOrDefault()`。

### 物品槽如何显示单数或动态数量颜色？

`OreItemSlot.setShowSingleCount(true)` 让数量 1 也显示；`setCountArgb(int)` 用自定义 ARGB（如缺料红 / 达标绿），`setCountColor(ColorRole)` 用主题色，`clearCountColor()` 恢复默认。物品图标按实际 `bounds()` 居中缩放。

### 遇到问题怎么反馈？

在 GitHub Issues 提供：Minecraft/Fabric 版本、HiOre 版本、是否使用独立前置 mod、复现步骤、`latest.log` 与截图。涉及视觉问题时请标注具体控件与 GUI scale。
## 开发版 · 聚合页快捷键

以上快捷键行为适用于已发布的 26.56.79+26.2。开发版在游戏内没有打开其他界面时，使用同一按键直接打开模组中心。左侧抽屉仍只显示主动注册的可用页面。

在 Fabric 元数据的 `depends` 中声明 `hiore` 即可被发现。客户端初始化时可调用 `HiOreModCatalog.registerLauncher(modId, opener)` 提供入口，无需单独绑定按键。已有切换项可使用 `modId:页面名` 归入同一卡片，独立 launcher 优先。没有入口时仅允许收藏。收藏按模组 ID 保存至 `config/hiore-favorites.txt`。

## 可以直接用 Vue 编写已发布版本的界面吗？

当前发布版请使用 Java SceneBuilder。开发示例 Preset.vue 仅用于验证 Vue 3 单文件组件与原生控件的绑定，支持标签、输入框、开关和按钮。可用 `<div direction="row">` 横排或 `<div direction="column">` 竖排，分组可嵌套。分组只负责布局，方向必须是静态值。保存只更新本页状态，关闭后清空。示例依赖独立开发环境，常规安装无需 Node 或 GraalJS。暂未支持 CSS 和 TypeScript 静态类型检查。

在已配置编译依赖的开发工作区，给 Vue 表单探针追加 `-PhioreVueLive=true` 可监听 Preset.vue。支持增删、重排控件和切换分组方向。为 input 和 toggle 指定唯一且稳定的静态 id，刷新时按相同类型和 id 恢复输入值与开关状态。其他 Vue 状态重新初始化。模板编译错误保留原页面，日志输出 JSON。

在开发示例的 `<form theme="modern">` 中可将主题改为 `ore` 或 `soft`，省略时使用 `modern`。仅接受静态主题名。使用 `node tools/hiore-vue/compile-sfc.cjs --diagnose` 可在配置好 Vue 编译依赖的工作区读取主题、控件和源码位置，无需运行页面脚本。客户端日志的 `hiore.live/1` 记录刷新状态和生效版本。

开发示例支持 `<input id="name" v-model="name" />` 和 `<toggle id="enabled" v-model="enabled" />`。在 TypeScript 的 script setup 中用 `const name = ref('')` 和 `const enabled = ref(true)` 声明，ref 从 vue 具名导入。仅支持直接绑定变量，暂不支持修饰符和对象路径。需要自定义处理时可沿用 :value 搭配 @input 或 @change，同一控件只能选一种写法。

开发示例的按钮支持布尔绑定 `:disabled="!name.trim()"`。名称为空或只有空格时，保存按钮禁用，Tab 跳过该按钮。省略绑定时按钮默认可用。

开发探针另已验证：
- **源码定位与离线诊断**：运行时日志 `hiore.layout/1` 与纯离线命令 `./gradlew :hiore-official-example:hioreValidate -PhioreVueProbe=true -PhioreVueSfc=true`（输出 `hiore.validate/1`，无需启动 Minecraft）共用 `VueLayoutInspector`，覆盖零尺寸、越界、兄弟重叠、命中遮挡、文本截断、光标越界/滚动、WCAG 对比度、焦点不可达与滚动死区，定位至 `.vue` 文件行列；`verifyHioreValidate` 自证反例与正常样本。
- **输入框裁剪与选区**：开发版 `OreTextField` 支持内容区水平裁剪、光标跟随、鼠标拖拽与键盘选区，并与托管 `EditBox` 双向同步选区锚点；补充 32 步 `Ctrl+Z` 撤销与光标位置恢复（组合态 preedit 期间不拦截）。
- **构建期 AOT 工具链与通用预览（开发版）**：`hiore-schema.json`、`compile-sfc.cjs` 与 `compile-java.cjs` 已抽离至 `tools/hiore-vue/`（经 `gradle/hiore-vue.gradle` 复用）；`hioreValidate` 新增强制 AOT 编译与纯 `hiore-components` `javac -Xlint:all -Werror` 门禁；`:hiore-official-example:hiorePreview` 支持零 GraalJS 预览任意受限 `.vue`（`F6` 循环切换 `Ore`/`Modern`/`Soft`，主菜单 `F9` 重开）。常规发布包仍保持零 Vue/GraalJS 依赖，已发布基线仍为 `26.56.79+26.2`。
- **聚合页原型与同题对照**：`-PhioreVueHub=true` 可运行 `ModHub.vue` 增量渲染探针驱动真实 `HiOreModCatalog`（支持收藏原位复用置顶、Tab 与搜索筛选、空状态）；`./gradlew :hiore-official-example:compareHub -PhioreVueProbe=true -PhioreVueSfc=true` 可离线对照 Java `ToolHubScene` 与 Vue `ModHub.vue` 的源码行数、节点复用、性能与诊断结果。以上仍仅限开发探针，常规发布包不包含 Vue 或 GraalJS。
