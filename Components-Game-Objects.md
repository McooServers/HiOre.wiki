# 游戏对象

游戏对象控件只持有句柄接口，不把 `ItemStack`、`FluidStack`、`Entity` 泄漏到公开 API。原生对象由 adapter 还原并渲染。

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

- 绑定 `IFluidHandle`；液体 sprite 裁剪 + 左侧边框内侧刻度。
- 直接构造：`setFluid(handle)`、`setLevel(0..1)`。
- 流体纹理由 adapter 提供；不要在业务层直接 blit。

## OreEntityPreview

```java
.entityPreview()
```

- 走 `pictureInPicture`（PIP）渲染状态；禁止自行设置 3D 投影矩阵。
- 直接构造：`setEntity(handle)`、`setView(yaw, pitch)`。
- 支持左键拖拽旋转（阻尼 0.15）；`isDragging()` 可查询状态。

## 句柄类型

| 接口 | adapter 实现 | 原生对象 |
| :--- | :--- | :--- |
| `IItemHandle` | `Fabric26ItemHandle` | `ItemStack` |
| `IFluidHandle` | `Fabric26FluidHandle` | 流体纹理 + tint |
| `IEntityHandle` | `Fabric26EntityHandle` | `Entity` |

`oreui-components` 只面向这些接口；纯 Java 测试/预览可使用 `SceneItems.item(...)` / `SceneItems.fluid()`。

## 渲染约束

- 游戏对象在 GUI 内渲染，必须使用 adapter 的 PIP/pose 规则。
- 物品/实体每帧由 `Fabric26GameObjectRenderer.bind(extractor)` 绑定当前提取器。
- 不要在业务层直接访问 `Minecraft` 的渲染器或设置全局状态。