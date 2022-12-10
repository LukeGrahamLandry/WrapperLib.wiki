Players can download WrapperLib from [Curseforge](https://www.curseforge.com/minecraft/mc-mods/wrapperlib), [Modrinth](https://modrinth.com/mod/wrapperlib), or [Github Releases](https://github.com/LukeGrahamLandry/WrapperLib/releases).  

## build.gradle

Mod developers must add a gradle dependency.

```groovy
repositories {
    maven { url = "https://maven.lukegrahamlandry.ca" }
}
```

### loom

```groovy
dependencies {
    modImplementation(group: 'ca.lukegrahamlandry.lib', name: 'WrapperLib-1.19-Fabric', version: '1.1.0') { transitive false }
}
```

> There is also a `WrapperLib-1.19-Common` artifact that can be used in the cross platform subproject of multi-loader mods with architectury-loom. This references obfuscated names so it must be added as a `modImplementation` as well. 

### forgegradle

```groovy
dependencies {
    implementation fg.deobf(group: 'ca.lukegrahamlandry.lib', name: 'WrapperLib-1.19-Forge', version: '1.1.0') { transitive false }
}
```

## Metadata 

**mods.toml**

```toml
# ...
[[dependencies.modid]]
  modId="wrapperlib"
  mandatory=true
  versionRange="[1.1,2.0)"
  ordering="AFTER"
  side="BOTH"
```

**fabric.mod.json**

```json5
// ...
"depends": {
  // ...
  "wrapperlib": ">=1.1.0"
}
```

## Shadowing

If you dislike making players download a separate dependency, you can bundle WrapperLib inside your jar. I'd kinda prefer you don't do this as I hope to make a few cents of ad money. However, its totally fine if you do it anyway, no hard feelings at all! It's allowed by the license as long as you **link back to WrapperLib's Source Code Form (this repo) anywhere you distribute it**. Shadowing has the advantage that you don't have to worry about any future breaking changes at the cost of some extra setup work. See the [example mod](https://github.com/LukeGrahamLandry/WrapperLib/tree/1.19/example) and the [shadow gradle plugin docs](https://imperceptiblethoughts.com/shadow/introduction/). 

- **You must relocate my packages to avoid conflicting with other mods.**
  ```groovy
  shadowJar {
      relocate 'ca.lukegrahamlandry.lib', "${project.group}.shadow.wrapperlib"
  }
  ```
- On Fabric, you must call all my events. See `WrapperLibModInitializer` and `WrapperLibClientInitializer`.
- On Forge, you must exclude `WrapperLibModMain`.
- On Forge, you must call my init event. See `WrapperLibModMain`.
- Don't add the dependency to your mod metadata (since it won't get loaded as a mod, the code will just be part of yours).
- You can safely exclude the packages you don't use to keep your jar small (data, config, network, registry, helper, keybind).
  - be aware that some depend on each other. ex. if you call `synced` you need the network package. 

### Shadowing Alternatives

- On Fabric, you can use an `include` dependency.
- On Forge 1.19+, you can use JarJar.
