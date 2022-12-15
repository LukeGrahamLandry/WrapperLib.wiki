These apis are not useful for single loader mods but when developing for multiple loaders at once they will remove the need to write two versions of some boiler plate. This is by far the least impressive of WrapperLib's features but its so easy to implement that there's no point not including it.

## EntityHelper

### attributes

- Replaces `EntityAttributeCreationEvent` or `FabricDefaultAttributeRegistry#register`

### renderer

- Replaces `EntityRenderersEvent$RegisterRenderers` or `EntityRendererRegistry#register`

## PlatformHelper

### isDevelopmentEnvironment

- Replaces `!FMLLoader#isProduction` or `FabricLoader#isDevelopmentEnvironment`

### isDedicatedServer

- Replaces `FMLLoader#getDist` or `FabricLoader#getEnvironmentType`

### isModLoaded

- Replaces `ModList#isLoaded` or `FabricLoader#isModLoaded`
