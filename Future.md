Some ideas for new features that I may add to WrapperLib. 

## Helpers 

- [ ] register commands 
- [ ] block and item colours 

## Version Adapters

name adapter map in case they want to change the name of config files or data files
register(context, oldname, newname, old dir, new dir, transformer)
transformer is a function JsonElement -> JsonElement that maps the old data format to the new data format
system for data_format_version numbers in the json that trigger adapters in the same way
context is like config or PlayerDataWrapper or whatever. make an enum

## EfficientNetworkSerializer

EfficientNetworkSerializer that does reflection magic to just write field values in order because the other side already knows what their names are.

with that i think i'll want a type adapter for bytebuffer, maybe just base64 (can i do base 255 minus whatever unsafe characters?). this will be useful for config/data sync so i can EfficientNetworkSerializer it to a bytebuffer there using the correct gson instance with custom adapters and then when the whole object gets sent over the network it will be delt with elegantly 

## Example Mod

- [ ] quilt version for testing
- [ ] make a version with the same features without using WrapperLib to demonstrate how much time it saves

## Type Adapters

- block states

## Loaders

- implementing config and data on bukkit might be interesting. Even packets would work, just need a client mod to accept them

## Data Packs

- [ ] one line to load a Map ResourceLocation -> Object from a folder of json files in data packs. 
- [ ] handle the reload command
- [ ] optionally sync to client
- [ ] configurable merging, don't just use latest all the time
    - SimpleJsonResourceReloadListener can only give you one object per resource location. 
    - listResourceStacks gives a map rl -> list of resources. thats how tags cope with the replace option. 
    - let them give a merge rule which takes two objects of the same resource location and returns one so they can do their own replacing

## Geckolib Animation Managers

- [ ] use geckolib in common code 1.16/1.18 (fix official mappings fabric)
- [ ] looped animations with conditions for triggering (ie idle, walk, swim, fly)
- [ ] jump animations
- [ ] attack animations
- [ ] death animations

look at how 4.0 does it? i think they have some helpers

## Energy

- uniform api for making items / tile entities consume energy
- let each machine choose what types of energy it accepts
- let each machine choose conversion rates for each type of energy with reasonable defaults
- on forge wrap an RF capability
- botania mana: items absorb from or give to pools, tiles can be selected with living wand
- compat with whatever fabric tech mods have
