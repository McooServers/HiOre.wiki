# 版本号规则

## 格式

```text
<年份>.<累计功能数>.<累计修复数>+<目标MC版本>
```

当前发布版本：

```text
26.52.60+26.2
```

上一版本：

```text
26.52.57+26.2
```

| 字段 | 含义 |
| :--- | :--- |
| `26` | 目标 Minecraft 大版本（26.x） |
| `52` | 上线以来累计新增的用户可见功能数 |
| `60` | 上线以来累计修复的问题数 |
| `+26.2` | jar 适用的 Minecraft 版本 |

中间两位累计计数，不随每次发布重置。

## 版本审计口径

**26.52.60+26.2（已发布）：功能 52 / 修复 60**

- 32 个控件；4 个页面布局模板；18 项能力（与上一版相同）。
- 本版为缺陷修复（+3）：E2 `FitPolicy.CONTAIN` 裁剪逆变换（`pushClip`/`currentScissor` 用 pose 逆变换/变换，弹窗与滚动区不再被裁空）；E3 `OreModal` 关闭后即时从浮层栈清理、`closeTop` 跳过已关闭条目、POINTER_DOWN 原始事件透传子控件；E6 `OreModSwitcherDrawer` 独占拦截所有输入、`HiOreHost.openModSwitcher` 再次调用为开关切换（不叠层）。Showcase 24 页不变。
- 发布基线：`./gradlew check` 381 tests / 0 failures；release workflow completed success。

**26.52.57+26.2（更早）：功能 52 / 修复 57**

- 32 个控件；4 个页面布局模板；18 项能力（新增 6 项：E1 定位/约束 + `OreBox`、E2 `FitPolicy` 等比自适应、E3 自定义内容 + 多层弹窗栈、E4 物品槽单数/动态数量色、E5 纹理 + 图标按钮 + `MENU`、E6 跨模组切换器）。
- 本次为能力扩展：功能 46→52，修复数不变；新增控件 `OreIconButton`、`OreModSwitcherDrawer`；Showcase 18→24 页。
- 发布基线：`./gradlew check` 374 tests / 0 failures；release workflow completed success。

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

**修复：60**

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
| 品牌 / mod id 迁移（oreui → hiore） | 1 |
| Phase 52（E2/E3/E6 实机修复：CONTAIN 裁剪 / 弹窗清理+透传 / 抽屉独占防重） | 3 |
| **合计** | **60** |

## 递增规则

- 新增一个用户可见功能：功能数 +1。
- 修复一个问题：修复数 +1。
- 目标 MC 跨年（如 26.2 → 27.1）：
  - 年份 +1；
  - 功能数 +1（移植本身计为一个功能）；
  - 修复数保持不变。

示例：

```text
26.52.60+26.2   → 修复 3 个问题（E2 CONTAIN 裁剪 / E3 弹窗清理+透传 / E6 抽屉独占防重）
26.52.61+26.2   → 新增 1 个控件
26.52.62+26.2   → 新增 1 个能力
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
- Git tag：已发布 `v26.52.60+26.2`；展示 mod 资产名由 workflow 自动生成。

`fabric.mod.json` 的版本由构建从 Gradle `version` 展开，不需要手写。