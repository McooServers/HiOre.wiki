# 安装

## 运行环境

- Minecraft Java Edition **26.2**
- Fabric Loader **0.19.3+**
- Fabric API **0.161.0+26.2**
- Java **25**
- 仅客户端

## 方式 A：独立前置 mod（推荐给整合包与展示）

1. 打开 [GitHub Releases](https://github.com/GeminiAlpha-1/HiOre/releases)，下载 **`hiore-26.52.57+26.2.jar`**。
2. 把 jar 放入 Minecraft 实例的 `mods/` 目录。
3. 安装对应版本的 Fabric API。
4. 启动客户端。

该 jar 是完整的 HiOre 前置 mod：内部已嵌入 `hiore-core`、`hiore-layout`、`hiore-theme`、`hiore-components`，不需要再额外安装这四个模块。

## 方式 B：源码 / Maven

适合需要调试源码、改主题或做二次分发的开发环境。

```bash
git clone https://github.com/GeminiAlpha-1/HiOre.git
cd HiOre
./gradlew publishToMavenLocal
```

在消费方的 `build.gradle` 中：

```groovy
repositories {
    mavenLocal()
    maven { name = 'Fabric'; url = 'https://maven.fabricmc.net/' }
}

dependencies {
    modImplementation "dev.hiore:hiore-adapter-262:26.52.57+26.2"
}
```

`hiore-components` 通过 adapter 的 `api` 依赖传递 `core/layout/theme`。如果你的公开 API 暴露 HiOre 类型，使用 `modApi` 而不是 `modImplementation`。

源码方式也可以把四个纯 Java 模块直接加入你的 Gradle 工程；它们不依赖 Minecraft/Fabric，只有 `hiore-adapter-262` 需要 Loom。

## 演示 mod

Releases 中同时提供：

- **`hiore-26.52.57+26.2.jar`**：独立前置 mod（唯一内嵌 `hiore-adapter-262` 与四个模块的包）。
- **`HiOreOfficialExample+<short-commit>-26.2.jar`**：HiOre Official Example，轻量展示 add-on，本身不内嵌任何模块，**必须与上面的独立前置 mod 一起安装**，打开后可直接浏览 24 页、32 个控件。

演示 mod 只用于展示与验收，不是运行时前置。它通过 `fabric.mod.json` 声明依赖 `hiore`，与前置 mod 配合安装即可；因为展示包不再内嵌模块，两者不会重复类。

详见 [演示 mod](Showcase)。

## 升级

- **独立前置**：替换 `mods/` 中的旧 `hiore-*.jar`，保留一个版本。
- **Maven**：更新 `modImplementation` 的版本号并重新构建。
- 跨 Minecraft 版本时必须使用版本号 `+` 后标注的目标 MC 版本对应的 jar；26.2 的 jar 不能用于 27.x。

## 卸载

删除 `mods/hiore-*.jar` 即可。HiOre 不修改原版配置、不写全局状态，也不会在服务端加载。