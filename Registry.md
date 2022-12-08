- [X] provide an api like Forge's DeferredRegister that can be used from common code
- builder syntax for chaining registration of related objects
    - [X] block items
    - [X] attach entity attributes 
    - [X] attach entity renderer
    - [X] spawn eggs
    - [ ] tile entity  

## Usage

If you've used deferred registers on Forge you already know how to use the RegistryWrapper API, it's a drop in replacement. It's only benefit is being the same for both mod loaders so it can be used from your common project. 

Create a `RegistryWrapper` of a certain vanilla registry. You must give it your mod id to be used as the namespace of your registry names. This example will be for items but the api treats all other registries exactly the same. 

```java
public static RegistryWrapper<Item> ITEMS = RegistryWrapper.create(Registry.ITEM, ModConstants.MOD_ID)
```

Then to register an object simply call the `register` method with a supplier of your item and name to use as the path of its registry name. It will return a supplier for your registered items. This supplier will only resolve after the item has been fully registered (immediately on Fabric or after the `RegisterEvent` on Forge).

```java
public static Supplier<Item> SMILE = ITEMS.register("smiley_face", () -> new Item(new Item.Properties()));
```

Finally you should call the `init` method from your mod's initializer/constructor. This is not technically necessary but since the common pattern is to static init your registry code in a separate class (like ItemInit or whatever), you must make sure that it gets class loaded early in your mod's setup.

```java
ITEMS.init();
```

## Helpers for Registering Related Objects

Using these is optional. 

### Block 

- Create a `BlockItem` 
    - You can also pass a constructor to this method if you want to use a custom block item of your own class. 

```java
BLOCKS.register("example", () -> new Block(BlockBehaviour.Properties.copy(Blocks.DIRT))).withItem();
```

### EntityType 

- Directly register an `EntityType.Builder` without manually calling the `build` method. 
- Create a `SpawnEggItem`
    - You can also pass item properties here if you want to put it in your own creative tab
- Attach your entity's attributes during registration. 
- Attach your entity's renderer during registration. 
    - This will be ignored on the dedicated server without ever invoking the supplier (and trying to class load the renderer).

```java
ENTITIES.register("modded_cat", EntityType.Builder.of(Cat::new, MobCategory.MONSTER))
                .withAttributes(Cat::createAttributes)
                .withRenderer(() -> CatRenderer::new)
                .withSpawnEgg(0xFF0000, 0x0000FF);
```
