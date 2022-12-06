- [X] automatically serialize your data class (to json to bytebuffer)
- [X] send options: client -> server, server -> client, server -> all clients
- [X] optional handshake system to check if server and client are running compatible same versions of your mod.
- [X] type adapters for registry objects
- [ ] option to register a short id for your packet class
- [ ] automatic efficient serializer that only writes field values (not names) to buffer
- [ ] support login packets 

Replaces `SimpleImpl` on Forge or `*PlayNetworking` on Fabric.

When you look in the network package of most mods, you'll find a bunch of repetitive code for writing an object's data to a byte buffer to be sent over the network and then reading it back from a byte buffer into an object that the packet handling logic can actually use. I think its a massive waste of time to carefully write out these encode/decode functions every time I want to make a new packet. You end up with a bunch of methods that need to be maintained but don't actually relate to the unique logic of your mod.

WrapperLib addresses this by simply using `Gson` to serialize your data object into a JSON string, writing this to a byte buffer and passing that over the network. Then on the other side it can reconstruct your object and call the appropriate handler code. For more information about supported data types see [Serialization](Serialization).

Currently this JSON serialization strategy is much less efficient than manually written byte buffer serialization. The packets sent will be significantly larger because they include the names of all the fields of the object which is redundant because the other side already knows them, the interesting information to be communicated are the values stored. I plan to eventually implement a more efficient serialization method for this that sorts fields in order and writes sends only the values over the network. However, most of the time this doesn't matter since modern network speeds are just so dang fast. Maybe when minecraft was first released, maximally efficient networking was important but for most mods these days I just don't think it's worth the time. With correctly written code you will rarely find yourself sending many giant packets every tick. In general packets are sent in response to a specific player action with only the data that's changed being synced. I'm fairly confident that if the packet inefficiency has a noticeable performance impact, more thought put into when packets need to be sent will be enough to fix it. Your experience may vary though and you can always go back to manual serializers for performance critical networking.

You don't even have to register your packet type with a specific name/number to attach a handler like you do with most network apis. Your message class can simply implement `ServerSideHandler` or `ClientSideHander` and you can write your handling logic in the same place as your packet data structure. (This feature is optional, you may choose to manually register handlers if you find that organization cleaner). Since the json object sent over the network includes the class name of the outermost object, the receiving side will know how to reconstruct it without an explicit registration step.
