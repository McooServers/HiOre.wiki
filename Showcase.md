# 演示 mod

HiOre Official Example 是 HiOre 的示例与展示 mod，覆盖全部 32 个控件和页面模板。

## 安装

从 GitHub Releases 下载：

```text
HiOreOfficialExample+3c3dfdb-26.2.jar
```

放入 `mods/`，并**同时安装独立前置 mod `hiore-26.56.79+26.2.jar`**。展示包本身不内嵌 `hiore-adapter-262` 与 `core/layout/theme/components`，它声明依赖 `hiore`，由前置 mod 提供这些模块。

> 两个包都是必需的：前置 mod 提供库与 adapter，展示包只提供 Showcase 界面。二者不会重复内嵌模块，也不会冲突。

## 打开

- 启动客户端，标题界面会自动打开 Showcase。
- 按 `Esc` 返回标题界面。
- 在标题界面按 `F8` 可重新打开。
- Showcase 中可翻页、切换标签、打开弹窗/右键菜单，操作与真实控件一致。

## 24 页内容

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
19. E1 定位与容器（`OreBox` wrap 折行 / ABSOLUTE 定位）
20. E2 等比自适应（`FitPolicy.CONTAIN`，进入后可 resize / 切换 GUI scale 观察）
21. E3 自定义内容弹窗（内嵌按钮/文本框，遮罩/×/ESC 关闭）
22. E4 物品槽增强（单数显示 / 红绿动态 ARGB / bounds 居中）
23. E5 图标按钮（MENU / CLOSE active / 外部纹理 / 命中扩展）
24. E6 跨模组切换器（注册表 + 左侧抽屉，当前项高亮）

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
-PhiorePage=<0基下标>    # 启动直达指定页（如 18=E1 定位与容器）
```

Showcase 与 SceneDemo 都是开发示例，不是稳定的第三方 API；接入请依赖 `hiore-adapter-262` 与公开 components API。
## 手动验收（源码仓库）

在源码仓库根目录双击 run-hiore-acceptance-scale2.bat 或 run-hiore-acceptance-scale3.bat，两个交互页面会保留到手动退出。回到标题页按 F8 可重开。

第三项收起再展开 General，检查上方文字和边框是否稳定。第四项点击 row 01，再按 PgDn、PgUp。列表右侧的短滑块应变亮并随翻页移动，拖到底部可见 row 12。最右侧的长滑块控制外层页面。

run-hiore-resize-test.bat 自动调整窗口、关闭并重开场景。成功后游戏与脚本自动退出，失败时脚本暂停显示错误。

## 开发版 · 聚合页验收

运行 `./gradlew :hiore-official-example:runClient -PhioreHub=true`。点击官方示例卡片打开 Showcase，Esc 返回聚合页。在标题画面按 F8 可重新进入。仅声明依赖的测试模组可用于验证无入口收藏。
