Players can download WrapperLib from Curseforge, Modrinth or Github Releases.  

## build.gradle

Mod developers must add a gradle dependency. The optimal way to do this depends on which modding gradle plugin you're using. 

### **fabric loom**


### **forgegradle**

Forgegradle seems to have trouble coping with obfuscating artifacts that provide sources from maven repositories, I'm not sure why. I tend to just use architectury-loom instead. 

### **architectury loom**

## Metadata 

**mods.toml**

```toml
# ...
[[dependencies.modid]]
  modId="wrapperlib"
  mandatory=true
  versionRange="[1.0,2.0)"
  ordering="AFTER"
  side="BOTH"
```

**fabric.mod.json**

```json
// ...
"depends": {
  // ...
  "wrapperlib": "1.x.x"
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
- You can safely exclude the packages you don't use to keep your jar small (data, config, network, registry, helper).

### Shadowing Alternatives

- On Fabric, you can use an `include` dependency.
- On Forge 1.19+, you can use JarJar.
