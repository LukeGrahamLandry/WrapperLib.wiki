## Config Data Class

You must create a class that has fields for all the data you want to retrieve from your config file. If you aren't developing for 1.16, it can be a `record` which makes it much nicer. Json serialization will be handled automatically. 

Your config data class must have a constructor with no parameters that initializes the default config values. The first time someone plays with your mod, these values will be written to a config file that they can edit for future use. 

### Supported Data Types

Anything that can be serialized by Gson can be used in your config. Nested objects, collections, and maps are all fair game. I provide a few type adapters so some common vanilla classes are handled well: `CompoundTag` & `ItemStack`. You can add your own with `ConfigWrapper#withGson` but in general the defaults should be sufficient. Without a custom serializer, don't try to include registry objects, like Items, Blocks, or Entity Types, in your config. Instead have a `ResourceLocation` and retrieve the corresponding object when you need it. 

## Building a ConfigWrapper

`ConfigWrapper` has three initialization methods depending what side you want to read the config from. Each requires the data class that should be read from the config file. 

- `ConfigWrapper.synced(ConfigData.class)`: Will be read from the `world/serverconfig` directory of the server then synced to all clients. Available on both sides. 
- `ConfigWrapper.server(ConfigData.class)`: Will be read from the `world/serverconfig` directory of the server. Only available from the logical server. 
- `ConfigWrapper.client(ConfigData.class)`: Will be read from the `minecraft/config` directory of the client. Only available from the logical client. 

Each of these options returns a `ConfigWrapper<ConfigData>` that can be stored in a static variable. The methods described below are set up like a Builder so they can be chained.

### File Location

- You must call the `ConfigWrapper#named` method to set the name of the file to read config from. 
- The file name actually used for your config will include the logical side (from when you created the `ConfigWrapper`). 
- You can put your config file in a subdirectory of its normal location by calling `ConfigWrapper#dir`
- If you call `ConfigWrapper#named` with a resource location, instead of a string, the path will be used as the file name and the namespace will be used for the subdirectory. 
- The file extension can be set by calling `ConfigWrapper#ext` (this does not actually change the data format!) but generally leaving it as the default (.json5) is fine. 

The file will be in `[dir]/[name]-[side].[ext]`.

## Config Loading

As long as your `ConfigWrapper` is constructed in time (ie. it is in your mod initializer class or its parent class gets class loaded during your mod initializer), the config values will automatically be loaded at a reasonable time with no extra work from you. 

- `server` or `synced`: `ServerStartingEvent` / `ServerLifecycleEvents.SERVER_STARTING`
- `client`: `FMLClientSetupEvent` / `ClientModInitializer#onInitializeClient`
- When a player joins a server, any `synced` configs will be sent their client. 

You can safely retrieve your config anytime after these events. 

If you try to retrieve your config value before it gets loaded, the effects will vary depending on the type. 

- `server` or `synced`: Since no `MinecraftServer` instance is available it doesn't where to find the world folder. Default values will be returned and an error will be logged.
- `client`: It will just load then, no problem.

When a `server` or `synced` config loads but cannot find its file in `world/serverconfig` it checks in `minecraft/config` before generating the default file. This allows modpacks to ship their own default configs for your mods.

## Reading Config Values

Simply call `ConfigWrapper#get` to retrieve an object of your data class with the values loaded from your config file. 

## Simple Example

This creates an item that will deal a configurable amount of damage (item registration omitted).

```java
// ExampleModMain.java
public static ConfigWrapper<ExampleConfigData> CONFIG = ConfigWrapper.server(ExampleConfigData.class).named(MOD_ID);

// ExampleConfigData.java
public record ExampleConfigData(int needleDamage){
    public ExampleConfigData(){
        this.needleDamage = 5;
    }
}

// NeedleItem.java
@Override
public boolean hurtEnemy(ItemStack stack, LivingEntity target, LivingEntity attacker) {
    if (!target.level.isClientSide()) target.hurt(DamageSource.GENERIC, ExampleModMain.CONFIG.get().needleDamage);
}
```
