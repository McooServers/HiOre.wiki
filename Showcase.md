# 演示 mod

HiOre Official Example 是 HiOre 的示例与展示 mod，覆盖全部 30 个控件和页面模板。

## 安装

从 GitHub Releases 下载：

```text
HiOreOfficialExample+<short-commit>-26.2.jar
```

放入 `mods/`，并**同时安装独立前置 mod `hiore-26.46.55+26.2.jar`**。展示包本身不内嵌 `hiore-adapter-262` 与 `core/layout/theme/components`，它声明依赖 `hiore`，由前置 mod 提供这些模块。

> 两个包都是必需的：前置 mod 提供库与 adapter，展示包只提供 Showcase 界面。二者不会重复内嵌模块，也不会冲突。

## 打开

- 启动客户端，标题界面会自动打开 Showcase。
- 按 `Esc` 返回标题界面。
- 在标题界面按 `F8` 可重新打开。
- Showcase 中可翻页、切换标签、打开弹窗/右键菜单，操作与真实控件一致。

## 18 页内容

1. 基础原子
2. 表单控件
3. 反馈与状态
4. 导航
5. 滚动与浮层
6. 复合控件
7. 物品/网格
8. 实体预览
9. Modal
10. 水平 TabView
11. 垂直 TabView
12. 页面布局模板（Top Nav / Sidebar / Single Page / Columns）
13. 图标网格 8/16/32
14. 3D 模型预览（自由拖拽 / 自动环绕 / 固定正交）
15. P47 交互回调（Toggle / Slider / Keybind 实时回调）
16. 中文标题字体（TITLE 中文回退正文默认字体）
17. 长表单整页滚动（填满父高度 + 滚动后点击）
18. 无绘制分组（`OreLayoutGroup` / `group()`，一个底板内多组无内层边框）

## 从源码运行

```bash
./gradlew :hiore-official-example:runClient
```

开发用属性：

```bash
-PhioreScene=true        # 启动时打开 SceneDemo
-PhioreResizeTest        # 窗口 resize → 关闭 → 重开 smoke
-PhioreDualHost          # 双宿主 smoke
-PhiorePages             # 逐页截图
-PhioreGuiScale=2        # 独立 GUI scale
```

Showcase 与 SceneDemo 都是开发示例，不是稳定的第三方 API；接入请依赖 `hiore-adapter-262` 与公开 components API。