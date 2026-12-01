# 版本号规则

## 格式

```text
<年份>.<累计功能数>.<累计修复数>+<目标MC版本>
```

当前发布版本：

```text
26.45.53+26.2
```

上一版本：

```text
26.45.52+26.2
```

| 字段 | 含义 |
| :--- | :--- |
| `26` | 目标 Minecraft 大版本（26.x） |
| `45` | 上线以来累计新增的用户可见功能数 |
| `53` | 上线以来累计修复的问题数 |
| `+26.2` | jar 适用的 Minecraft 版本 |

中间两位累计计数，不随每次发布重置。

## 版本审计口径

**26.45.53+26.2（已发布）：功能 45 / 修复 53**

- 30 个控件（含 `OreModelPreview`：自由拖拽 / 自动环绕 / 固定正交，`setChromeVisible` 可隐藏外壳）；
- 4 个页面布局模板（Top Nav / Sidebar / Single Page / Columns）；
- 11 项能力：
  1. 声明式 Scene DSL；
  2. `HiOreHost` 一条式挂载；
  3. 语义主题与内置暗色值表；
  4. 字体打包与热切换；
  5. 独立 GUI scale；
  6. 中文 IME；
  7. 浮层栈（content/popup/tooltip/toast/modal）；
  8. 8/16/32 图标网格；
  9. 可选 HTML/CSS 输入层；
  10. 独立前置 mod 分发；
  11. 模型预览外壳开关（chrome，只提交模型）。
- 发布基线：`./gradlew check` 312 tests / 0 failures；release workflow completed success。

**26.44.52+26.2（更早）：功能 44**

- 30 个控件；4 个页面布局模板；10 项能力，均与上一版相同。
- 含 `OreModelPreview`，但无 chrome 开关。

**26.43.52+26.2（更早）：功能 43**

- 29 个控件；4 个页面布局模板；10 项能力。
- 不含 `OreModelPreview`。

**修复：53**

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
| 品牌 / mod id 迁移（oreui → hiore） | 1 |
| **合计** | **53** |

## 递增规则

- 新增一个用户可见功能：功能数 +1。
- 修复一个问题：修复数 +1。
- 目标 MC 跨年（如 26.2 → 27.1）：
  - 年份 +1；
  - 功能数 +1（移植本身计为一个功能）；
  - 修复数保持不变。

示例：

```text
26.45.53+26.2   → 修复 3 个问题
26.45.55+26.2   → 新增 1 个控件
26.45.56+26.2   → 新增 1 个能力
```

## 展示 mod 命名

Showcase 不使用常规版本号，文件名格式为 `HiOreOfficialExample+<short-commit>-<mc>.jar`（`+` 在 commit 前、`-` 在 MC 前，刻意与常规版本号相反）。`<short-commit>` 由构建时 `git rev-parse --short=7 HEAD` 自动生成；`<mc>` 为目标 MC 版本（当前 26.2）。

例如：`HiOreOfficialExample+11d7e0d-26.2.jar`。

## 发布同步点

发布时必须同时更新：

- `gradle.properties` 的 `mod_version`；
- `dev.hiore.api.HiOre.VERSION`；
- README 的依赖/下载示例；
- 本 Wiki 的当前版本；
- Git tag：已发布 `v26.45.53+26.2`；展示 mod 资产名由 workflow 自动生成。

`fabric.mod.json` 的版本由构建从 Gradle `version` 展开，不需要手写。