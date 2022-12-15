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

