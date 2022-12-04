- [X] `EntityHelper#attributes`: register an entity's attributes from common code
    - replaces `EntityAttributeCreationEvent` or `FabricDefaultAttributeRegistry#register`
- [ ] replacement for NetworkHooks#getEntitySpawningPacket

Every mod that adds an entity will need either `attributes` (if extends LivingEntity) or `getSpawnPacket` (otherwise). However, the rest of the implementation of simple entities requires no loader specific code. The `EntityHelper` apis are not useful for single loader mods but when developing for multiple loaders at once they will remove the need to write two versions of this boiler plate. This is by far the least impressive of WrapperLib's features but its so easy to implement that there's no point not including it.
