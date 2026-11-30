# 快速开始（逐段）

## 1. 选择接入方式

- 只运行、不开发：下载 Releases 的 `oreui-26.43.51+26.2.jar`，放入 `mods/`。
- 开发模组：使用 Maven local 或源码依赖 adapter。

完整步骤见 [安装](Installation)。

## 2. 在 Screen 中挂载

```java
private OreUiHost host;

@Override
protected void init() {
    if (host == null) {
        host = OreUiHost.mount(this, buildScene());
    }
}
```

`init()` 在窗口 resize 后可能再次执行；用 `host == null` 避免重复创建。

## 3. 构建场景

```java
private static SceneModel buildScene() {
    return SceneBuilder.create(SceneSize.LARGE)
            .padding(Space.SM)
            .gap(Space.XS)
            .label("OreUI settings")
            .divider(Orientation.HORIZONTAL)
            .button("Apply", ButtonVariant.PRIMARY, ControlSize.MD, () -> {})
            .button("Reset", ButtonVariant.SECONDARY, ControlSize.MD, () -> {})
            .build();
}
```

## 4. 加一点交互

```java
.toggle(true)
.choiceBox(ChoiceMode.CHECKBOX_MULTI, true)
.slider(SliderMode.CONTINUOUS, 0.4f)
.progressBar(ProgressStyle.CONTINUOUS, 0.6f)
.textField(InputValidation.TEXT, 64, "hello")
.badge("New", BadgeSeverity.INFO)
```

回调在控件事件发生时执行，不需要在 `render()` 中轮询。

## 5. 运行

```bash
./gradlew :oreui-testmod:runClient
```

Showcase 中可逐页查看所有控件；`F8` 从标题界面重新打开。

## 6. 发布前检查

- 仅在客户端使用；
- 运行时安装 Fabric API；
- 使用 Token（`Space` / `SizeToken` / `ColorRole` / `Motion`）而不是裸数值；
- 不要在 `render` 中触发布局或修改组件状态；
- 需要自绘时使用 `OreSurface.setCustomRender`，不要直接访问 `IRenderContext`。