# 自定义绘制

普通业务界面应只组合公开组件。确实需要图表、预览或特殊装饰时，使用受控逃生舱 `OreCustomRender`。

## 入口

`OreSurface.setCustomRender(OreCustomRender)` 会在面板背景之后、前景阶段执行。回调只拿到 `CustomRenderContext`，不能访问 `IRenderContext`。

```java
private final IText caption = new LiteralText("Custom drawing");

OreSurface surface = new OreSurface(context, SurfaceVariant.CARD);
surface.setCustomRender(view -> {
    view.rect(view.bounds(), ColorRole.SURFACE_WELL);
    view.outline(view.bounds(), ColorRole.BORDER_OUTER, Border.HAIRLINE);
    view.text(view.bounds(), caption, TypeRole.BODY, ColorRole.TEXT_PRIMARY);
});
```

`CustomRenderContext` 提供：

- `bounds()`；
- `color(ColorRole)`、`space(Space)`、`size(SizeToken)`、`radius(Radius)`；
- `rect`、`roundedRect`、`outline`；
- `text`、`icon`。

## 约束

- 业务层**不得**直接调用 `IRenderContext` 的图元提交方法。
- 不得复制粘贴内部渲染代码，或新增渲染桥中间层。
- 不要在渲染回调中 `new` 对象、拼字符串、读全局可变状态。
- 所有颜色、尺寸、圆角通过 Token 查找；不要写裸色值。
- 自绘内容不得修改组件/界面状态；状态在 update 或事件回调中推进。
- 自绘仍受控件包围盒/裁剪规则约束；不要用透明全屏容器绕过层级推断。
- 每个自绘入口在开发文档中登记用途与理由；这是项目审计要求。

## 适用场景

- 折线图、柱状图、进度环之外的专用图表；
- 资源包/纹理预览；
- 主题色板展示；
- 特殊装饰线或边框。

不适用：普通按钮、列表、表单、菜单——这些已有官方控件，直接使用即可。