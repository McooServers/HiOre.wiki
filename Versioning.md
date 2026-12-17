# 版本号规则

## 发布前校验

在仓库根目录使用 JDK 25 运行 `./gradlew verifyRelease --rerun-tasks --warning-mode fail`。可追加 `-PreleaseTag=v<完整版本号>` 核对计划标签。此任务只做本地验证，不创建标签或发布版本。

发布工作流会核对检出提交，在同一工作区运行全部模块检查、校验版本与许可、检查前置包和示例包结构，并仅依赖前置 jar 编译运行消费方。任一检查失败即停止，成功后直接收集本次验证过的双包。本地另有 verifyUnattendedAcceptance，依赖历史截图和开发文档，不属于发布工作流。

## 格式

```text
<年份>.<累计功能数>.<累计修复数>+<目标MC版本>
```

当前发布版本：

```text
26.56.79+26.2
```

上一版本：

```text
26.53.62+26.2
```

| 字段 | 含义 |
| :--- | :--- |
| `26` | 目标 Minecraft 大版本（26.x） |
| `56` | 上线以来累计新增的用户可见功能数 |
| `79` | 上线以来累计修复的问题数 |
| `+26.2` | jar 适用的 Minecraft 版本 |

中间两位累计计数，不随每次发布重置。

## 版本审计口径

**[26.56.79+26.2](https://github.com/GeminiAlpha-1/HiOre/releases/tag/v26.56.79%2B26.2)（已发布） · 功能 56 / 修复 79**

- 新增 3 项能力，包括只读 HUD 挂载、场景真实游戏对象绑定、图标与布局 Token 接入。旧版已记录的累计数 53 加 3 得 56。
- 渲染状态 2 项，修复裁剪退栈和物品矩阵恢复。
- 故障隔离 4 项，修复浮层绘制、命中、关闭回调和虚拟行异常外溢。
- 浮层交互 4 项，修复混合模态顺序、内层菜单、Esc 状态和声明式弹窗挂载。
- 宿主输入 2 项，修复声明式文本托管与焦点归还、事件透传。
- 游戏对象 2 项，修复液位贴图和实体裁切。
- 时序与滚动 3 项，修复同帧悬停、折叠闪动和列表翻页焦点。合计 17 项修复。
- 32 个控件，4 个布局模板，Showcase 24 页。提交 `3c3dfdb`，示例包 `HiOreOfficialExample+3c3dfdb-26.2.jar`。424 项测试通过。

**26.53.62+26.2（上一版）：功能 53 / 修复 62**

- 32 个控件；4 个页面布局模板；19 项能力。
- 新增：`SceneBuilder.preferredGuiScale(int)` / `SceneModel.preferredGuiScale()` 单界面 GUI 缩放作用域（`0` 跟随原版/全局），由 `HiOreHost` 在 tick/render/输入/PIP 内局部生效，不污染全局 `OreGuiScale.setOverride`；功能数 52→53。
- 修复：鼠标不按键移动时悬停不刷新/移开残留（宿主合成被动 `POINTER_MOVE`，释放后重新命中；#19）；新建禁用控件首帧闪烁 80ms DEFAULT→DISABLED（#7）；修复数 60→62。
- Showcase 24 页（新增 E1–E6 六页）；发布基线 `./gradlew check` 389 tests / 0 failures；release workflow completed success。

**26.52.60+26.2（更早）：功能 52 / 修复 60**

- 32 个控件；4 个页面布局模板；18 项能力。
- 修复 E2 CONTAIN 裁剪逆变换、E3 弹窗关闭清理与原始事件透传、E6 抽屉独占与开关切换；修复数 57→60。

**26.52.57+26.2（更早）：功能 52 / 修复 57**

- 32 个控件（新增 `OreIconButton`、`OreModSwitcherDrawer`）；4 个页面布局模板；18 项能力（新增 6 项：E1 定位/约束 + `OreBox`、E2 `FitPolicy` 等比自适应、E3 自定义内容 + 多层弹窗栈、E4 物品槽单数/动态数量色、E5 纹理 + 图标按钮 + `MENU`、E6 跨模组切换器）；功能数 46→52；Showcase 18→24 页。

**26.46.57+26.2（更早）：功能 46 / 修复 57**

- 30 个控件；4 个页面布局模板；12 项能力（与上一版相同）。
- 本版为修复：新增宽场景尺寸 Token `SizeToken.SCENE_WIDE`(448) / `SCENE_EXTRA_WIDE`(480)（`SceneModel` 公开构造器按 Token 接受 448/480 宽，避免第三方反射包内 float 构造器）；修复 `OreScrollPane` 在首帧宽度未稳定（`bounds().width()==0`）时测量内容导致 `minHeight` 错误的问题。修复数 56→57，功能/能力不变；Showcase 18 页不变。
- 发布基线：`./gradlew check` 331 tests / 0 failures；release workflow completed success。

**26.46.56+26.2（更早）：功能 46 / 修复 56**

- `SceneModel` 构造器改 public（Token 尺寸，跨包可 `new`）；Showcase 18 页。

**26.46.55+26.2（更早）：功能 46 / 修复 55**

- 30 个控件；4 个页面布局模板；12 项能力（新增 `OreLayoutGroup` / `SceneBuilder.group()` 无绘制布局分组容器）；Showcase 18 页。

**26.45.55+26.2（更早）：功能 45 / 修复 55**

- 30 个控件；4 个页面布局模板；11 项能力。
- 修复：滚动容器滚动后命中、`OreToggle`/`OreSlider`/`OreKeybind` 交互回调与 keybind Esc/冲突、`TypeRole.TITLE` 中文回退正文默认字体；Showcase 17 页。

**26.45.53+26.2（更早）：功能 45 / 修复 53**

- 30 个控件；4 个页面布局模板；11 项能力。
- 修复双自包含包启动崩溃（drop-in 前置包改平铺合并）。

**26.44.52+26.2（更早）：功能 44**

- 30 个控件；4 个页面布局模板；10 项能力。
- 含 `OreModelPreview`，但无 chrome 开关。

**26.43.52+26.2（更早）：功能 43**

- 29 个控件；4 个页面布局模板；10 项能力。
- 不含 `OreModelPreview`。

**修复：62**

按问题统计册 / Phase 条目累计（每个条目可能包含多个文件改动）：

| 来源 | 数量 |
| :--- | ---: |
| Phase 17（问题统计 2） | 9 |
| Phase 18（问题统计 3） | 5 |
| Phase 19（问题统计 4） | 8 |
| Phase 20（问题统计 5） | 5 |
| Phase 21（问题统计 6） | 3 |
| Phase 23（字体热切换崩溃） | 1 |
| Phase 25（液体双重缩放） | 1 |
| Phase 31（问题统计 7） | 6 |
| Phase 32（问题统计 12） | 5 |
| Phase 33（问题统计 13） | 3 |
| Phase 34（问题统计 14） | 1 |
| Phase 35（问题统计 15，Accordion 重写） | 1 |
| Phase 36（滚动条拖动） | 1 |
| Phase 39（OreTabs 悬停） | 1 |
| Phase 40（宿主卸载重绑） | 1 |
| Phase 45（drop-in 前置 JiJ 崩溃） | 1 |
| Phase 46（ScrollPane 滚动后命中） | 1 |
| Phase 47（设置页表单：回调/滚动填充/中文标题） | 1 |
| Phase 49（`SceneModel` 构造器公开） | 1 |
| Phase 50（宽场景 Token + ScrollPane 稳定宽度测量） | 1 |
| Phase 52（E2 裁剪 / E3 弹窗清理 / E6 抽屉独占） | 3 |
| Phase 53（被动悬停 / 首帧禁用过渡） | 2 |
| 品牌 / mod id 迁移（oreui → hiore） | 1 |
| **合计** | **62** |

## 递增规则

- 新增一个用户可见功能：功能数 +1。
- 修复一个问题：修复数 +1。
- 目标 MC 跨年（如 26.2 → 27.1）：
  - 年份 +1；
  - 功能数 +1（移植本身计为一个功能）；
  - 修复数保持不变。

示例：

```text
26.53.62+26.2   → 修复 2 个问题 + 新增 1 个能力（单界面 GUI 缩放）
26.53.63+26.2   → 修复 1 个问题
26.54.63+26.2   → 新增 1 个控件
```

## 展示 mod 命名

Showcase 不使用常规版本号，文件名格式为 `HiOreOfficialExample+<short-commit>-<mc>.jar`（`+` 在 commit 前、`-` 在 MC 前，刻意与常规版本号相反）。`<short-commit>` 由构建时 `git rev-parse --short=7 HEAD` 自动生成；`<mc>` 为目标 MC 版本（当前 26.2）。

例如：`HiOreOfficialExample+<7 位提交哈希>-26.2.jar`。

## 发布同步点

发布时必须同时更新：

- `gradle.properties` 的 `mod_version`；
- `dev.hiore.api.HiOre.VERSION`；
- README 的依赖/下载示例；
- 本 Wiki 的当前版本；
- Git tag：已发布 `v26.56.79+26.2`；展示 mod 资产名由 workflow 自动生成。

`fabric.mod.json` 的版本由构建从 Gradle `version` 展开，不需要手写。