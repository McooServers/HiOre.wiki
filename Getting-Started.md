# 快速开始

以下示例假设你已经在开发环境中依赖 `hiore-adapter-262`（见 [安装](Installation)）。

## 最小可用界面

```java
import dev.hiore.adapter262.HiOreHost;
import dev.hiore.api.SceneSize;
import dev.hiore.components.ControlSize;
import dev.hiore.components.scene.SceneBuilder;
import dev.hiore.components.scene.SceneModel;
import dev.hiore.theme.ButtonVariant;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.network.chat.Component;

public final class MyScreen extends Screen {
    private HiOreHost host;

    public MyScreen() {
        super(Component.literal("My HiOre screen"));
    }

    @Override
    protected void init() {
        if (host != null) {
            return;
        }
        host = HiOreHost.mount(this, scene());
    }

    private static SceneModel scene() {
        return SceneBuilder.create(SceneSize.MEDIUM)
                .label("Hello HiOre")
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

`HiOreHost.mount` 完成以下工作：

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

开发版新增 `fitMargin(Space.SM)` 和 `box(SizeToken, SizeToken, content)`。场景尺寸优先选用 `SceneSize` 或 `SizeToken`。原有浮点画布尺寸、自动布局和数值状态入口保持兼容。图标按钮的主题配置见 [基础组件](Components-Basic)。

## 单界面 GUI 缩放

复杂固定画布（例如 800×450）可以只为当前界面锁定 GUI scale，避免在原版 GUI Scale 3/4 下被迫等比缩到非整数倍：

```java
return SceneBuilder.create(800f, 450f)
        .preferredGuiScale(2) // 0 = 跟随原版/全局 override
        .label("Fixed canvas")
        .button("OK", ButtonVariant.PRIMARY, ControlSize.MD, () -> {})
        .build();
```

`HiOreHost` 只在该界面的布局、渲染、命中与 PIP 路径应用这个 scale，不影响其他 Mod 的界面。多宿主场景不要用进程级 `OreGuiScale.setOverride` 固定单个界面。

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

## HUD 与宿主输入（开发版，尚未发布）

需要世界内常驻信息时，在客户端线程挂载一次，保存返回的句柄。在退出世界或关闭功能时调用 `unmount()`。

```java
HiOreHost hud = HiOreHost.mountHud(SceneBuilder.create(SceneSize.MEDIUM)
        .label("Status").build());
// 功能关闭时
hud.unmount();
```

HUD 在聊天层前绘制，不接管键鼠或输入法。每次挂载都会创建独立实例。交互表单请使用 `HiOreHost.mount(screen, scene)`，同一 Screen 重复挂载会复用实例。场景初始不抢焦点。点击控件或按 Tab 可进入场景，未消费的事件会继续交给 Screen。场景消费按下后，同一按钮的拖动与释放也由场景处理。

## 运行演示

```bash
./gradlew :hiore-official-example:runClient
```

标题界面默认打开 Showcase；`F8` 重新打开，`Esc` 返回标题。也可以从 Releases 额外安装展示 add-on（`HiOreOfficialExample+<short-commit>-26.2.jar`，需与独立前置 mod 一起安装）直接查看。

下一步：[组件总览](Components) 或 [主题与字体](Theming-Fonts)。