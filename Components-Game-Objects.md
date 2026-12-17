# 游戏对象

游戏对象控件只持有句柄接口，不把 `ItemStack`、`FluidStack`、`Entity` 泄漏到公开 API。原生对象由 adapter 还原并渲染。

## 在场景中绑定真实对象（开发版，尚未发布）

在客户端已有玩家时构建场景。以下示例中的 `client` 为 Minecraft 客户端实例，三个 Fabric26 句柄来自 `dev.hiore.adapter262`。

```java
var item = new Fabric26ItemHandle(new ItemStack(Items.DIAMOND, 7));
var water = new Fabric26FluidHandle(Identifier.withDefaultNamespace("block/water_still"), -1);
var scene = SceneBuilder.create(SceneSize.MEDIUM)
        .itemSlot(item)
        .itemGrid(2, List.of(item, new Fabric26ItemHandle(ItemStack.EMPTY)))
        .fluidSlot(water, 0.5f)
        .entityPreview(new Fabric26EntityHandle(client.player))
        .build();
```

- `itemSlot(style, item)` 可指定槽位样式。网格构建时复制列表顺序，保留句柄引用，调用 `item.setStack(...)` 可更新共用该句柄的槽位。
- 纯数量参数只提供计数与耐久。纯液位参数和缺失贴图使用主题填充，零液位不提交贴图。
- 无参 `entityPreview()` 保留空预览框。实体按包围盒适配框内区域。自定义模型仍由接入方实现并注册 PIP 渲染器。

## OreItemSlot

```java
.itemSlot(64, false, 0, 0)
.itemSlot(SlotStyle.STANDARD_18, 1, true, 120, 250)
```

- `SlotStyle`：`STANDARD_18`、`LARGE_26`、`OUTPUT_ONLY`、`GHOST_FILTER`。
- 空槽绘制 `WELL`；数量 >1 显示右下角；耐久条 2px。
- 直接构造：`new OreItemSlot(context, style).setItem(handle)`。

真实物品句柄（adapter）：

```java
OreItemSlot slot = new OreItemSlot(context, SlotStyle.STANDARD_18);
slot.setItem(new Fabric26ItemHandle(new ItemStack(Items.DIAMOND, 16)));
```

## OreItemGrid

```java
.itemGrid(9, 1, 2, 3, 4, 5, 6, 7, 8, 9)
```

- 默认 9 列；按列数分行，行高 `SLOT_STANDARD`。
- `setItems(List<IItemHandle>)` 会重建行并物理移除旧行。
- `SceneBuilder` 的计数参数使用演示句柄；生产环境用 `Fabric26ItemHandle` 列表。

## OreFluidSlot

```java
.fluidSlot(0.6f)
```

- 绑定 `IFluidHandle`；液体 sprite 按液位从底部填充 + 左侧边框内侧刻度。
- 直接构造：`setFluid(handle)`、`setLevel(0..1)`。
- 流体纹理由 adapter 提供；不要在业务层直接 blit。

## OreEntityPreview

```java
.entityPreview()
```

- 走 `pictureInPicture`（PIP）渲染状态；禁止自行设置 3D 投影矩阵。
- 直接构造：`setEntity(handle)`、`setView(yaw, pitch)`。
- 支持左键拖拽旋转（阻尼 0.15）；`isDragging()` 可查询状态。

## OreModelPreview

通用 3D 模型预览。HiOre 不解析 `.bbmodel`、不持有原生模型类型；模型解析、纹理与自定义 PIP 由使用方 adapter 注入。

```java
OreModelPreview preview = new OreModelPreview(context);
preview.setModel(myHandle);                 // 实现 IModelPreviewHandle
preview.setMode(ModelPreviewMode.AUTO_ORBIT);
preview.setView(0f, 25f);
preview.setZoom(1f);
preview.setOrthographic(false);
preview.setChromeVisible(true);             // false = 隐藏边框/背景，只提交模型
preview.setPlaceholderText(new LiteralText("模型加载中"));
```

三种互斥模式：

| 模式 | 交互 | 说明 |
| :--- | :--- | :--- |
| `FREE_ORBIT` | 左键拖拽 + 滚轮 | yaw 自由旋转，pitch 夹在 ±89°；zoom 0.5..2.0；释放后阻尼 |
| `AUTO_ORBIT` | 不消费输入 | 固定斜上俯视 25°，yaw 按 `MODEL_ORBIT_PERIOD`（12s/圈）恒速旋转 |
| `FIXED` | 不消费输入 | 角度/zoom/正交投影由 `setView`/`setZoom`/`setOrthographic` 显式设置 |

- 默认尺寸 `SizeToken.MODEL_PREVIEW`（160×160），可用 `style().width/height` 覆盖。
- `setChromeVisible(false)`：WELL、边框与底色全部隐藏，模型使用完整 `bounds()`；未就绪仅显示可选文字；不改变尺寸、输入或三种模式。
- 未就绪、未注入 renderer 或 renderer 异常时：默认 chrome 显示占位块与可选文字；`chromeVisible=false` 时仅文字；均不中断整帧。
- `WidgetKey`：`OreModelPreview.KEY`，可注册到 `ComponentRegistry`。
- `SceneBuilder`：`modelPreview()`、`modelPreview(handle)`、`modelPreview(handle, chromeVisible)`。

adapter 注入：

```java
public final class MyModelRenderer implements IModelPreviewRenderer {
    @Override
    public void submit(IModelPreviewHandle handle, GuiGraphicsExtractor extractor,
                       Rect2f rect, float yaw, float pitch, float zoom,
                       boolean orthographic, float partialTick) {
        // 解析自己的模型格式、建纹理、提交自定义 PIP
        // OreGuiRenderState.addPictureInPicture(extractor, state) 可复用
    }
}

HiOreHost.mount(screen, scene, new MyModelRenderer());
```

## 句柄类型

| 接口 | adapter 实现 | 原生对象 |
| :--- | :--- | :--- |
| `IItemHandle` | `Fabric26ItemHandle` | `ItemStack` |
| `IFluidHandle` | `Fabric26FluidHandle` | 流体纹理 + tint |
| `IEntityHandle` | `Fabric26EntityHandle` | `Entity` |
| `IModelPreviewHandle` | 使用方实现 | 模型缓存 key + ready 状态 |

`hiore-components` 只面向这些接口；纯 Java 测试/预览可使用 `SceneItems.item(...)` / `SceneItems.fluid()`。

## 渲染约束

- 游戏对象在 GUI 内渲染，必须使用 adapter 的 PIP/pose 规则。
- 物品/实体/模型每帧由 `Fabric26GameObjectRenderer.bind(extractor)` 绑定当前提取器；模型额外经 `IModelPreviewRenderer` 转发 `partialTick`。
- 自定义 PIP 使用 `OreGuiRenderState`；反射访问限制在 adapter 内，业务层不直接读 `GuiGraphicsExtractor` 私有字段。
- 不要在业务层直接访问 `Minecraft` 的渲染器或设置全局状态。