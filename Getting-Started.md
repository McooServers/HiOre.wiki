# 快速开始

以下示例假设你已经在开发环境中依赖 `oreui-adapter-262`（见 [安装](Installation)）。

## 最小可用界面

```java
import dev.oreui.adapter262.OreUiHost;
import dev.oreui.api.SceneSize;
import dev.oreui.components.ControlSize;
import dev.oreui.components.scene.SceneBuilder;
import dev.oreui.components.scene.SceneModel;
import dev.oreui.theme.ButtonVariant;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.network.chat.Component;

public final class MyScreen extends Screen {
    private OreUiHost host;

    public MyScreen() {
        super(Component.literal("My OreUI screen"));
    }

    @Override
    protected void init() {
        if (host != null) {
            return;
        }
        host = OreUiHost.mount(this, scene());
    }

    private static SceneModel scene() {
        return SceneBuilder.create(SceneSize.MEDIUM)
                .label("Hello OreUI")
                .button("Save", ButtonVariant.PRIMARY, ControlSize.MD, () -> {
                    // 业务回调
                })
                .toggle(true)
                .slider(0.5f)
                .textField("type here")
                .build();
    }

    @Override
    public boolean isPauseScreen() {
        return false;
    }
}
```

`OreUiHost.mount` 完成以下工作：

- 创建平台实现（渲染、文本、资源、输入、声音、剪贴板、Keybind、时间源）；
- 创建 `SceneInstance` 与 `ComponentTree`；
- 将场景居中到当前视口；
- 注册每帧 layout/update；
- 分发屏幕输入；
- 在屏幕移除时卸载。

## 位置与尺寸

`SceneBuilder.create(SceneSize.MEDIUM)` / `SceneSize.LARGE` 给出默认尺寸。也可以用 Token 指定：

```java
SceneBuilder.create(SizeToken.MODAL_W_MD, SizeToken.MODAL_H_MD)
```

`SceneBuilder` 的 `padding(Space)` / `gap(Space)` 只在根场景与嵌套容器中使用 Token，不要传裸像素。

## 事件

控件的回调直接内联：

```java
.button("Delete", ButtonVariant.DANGER, ControlSize.MD, this::confirmDelete)
.toggle(true)
.slider(0.75f)
.accordion(AccordionMode.SINGLE, "Advanced", SceneBuilder.column()
        .label("More settings")
        .button("Apply", ButtonVariant.SECONDARY, ControlSize.SM, this::apply))
```

## 生命周期

- 每个 Screen 只挂载一次；重复 `mount` 会复用既有 host。
- 窗口 resize 后 tick 与 remove 钩子会自动重绑。
- 需要提前销毁时调用 `host.unmount()`。
- 不要在 `render` 中修改控件状态或触发布局；业务状态应在 tick/事件回调中推进。

## 运行演示

```bash
./gradlew :oreui-testmod:runClient
```

标题界面默认打开 Showcase；`F8` 重新打开，`Esc` 返回标题。也可以安装 Releases 中的自包含 demo jar 直接查看。

下一步：[组件总览](Components) 或 [主题与字体](Theming-Fonts)。