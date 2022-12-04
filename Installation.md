Players can download WrapperLib from Curseforge, Modrinth or Github Releases. 

## loom


## forgegradle

Forgegradle seems to have trouble coping with obfuscating artifacts that provide sources from maven repositories, I'm not sure why. I tend to just use architectury-loom instead. 

## Metadata 

Don't forget to add a dependency on WrapperLib to your `mods.toml` or `fabric.mod.json`.

## Shadowing

If you dislike making players download a separate dependency, you can bundle WrapperLib inside your jar. I'd kinda prefer you don't do this as I hope to make a few cents of Curseforge points from your mod. However, its totally fine if you do it anyway, no hard feelings at all! Its allowed by the license as long as you link back to WrapperLib's Source Code Form (this repo) anywhere you distribute it. Shadowing has the advantage that you don't have to worry about any future breaking changes at the cost of some extra setup work. I'm unlikely to provide tech support for this option beyond pointing you to the [shadow gradle plugin docs](https://imperceptiblethoughts.com/shadow/introduction/). You can also look at some of my mods as an example.

- **You must relocate my packages to avoid conflicting with other mods.**
  ```groovy
  shadowJar {
      relocate 'ca.lukegrahamlandry.lib', "${project.group}.shadow.wrapperlib"
  }
  ```
- On Fabric, you must call all my events. See `WrapperLibModInitializer` and `WrapperLibClientInitializer`.
- On Forge, you must exclude `WrapperLibModMain`.
- On Forge, you must call my onInit event. See `WrapperLibModMain`.
- Don't add the dependency to your mod metadata.
- You can safely exclude the packages you don't use (data, config, network, registry, entity).

### Shadowing Alternatives

- On Fabric, you can use an `include` dependency.
- On Forge 1.19+, you can use JarJar.
