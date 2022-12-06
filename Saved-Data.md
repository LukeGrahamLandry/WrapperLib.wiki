- [X] store data in a json file instead of nbt for easy editing
- [X] automatically serialize your data class
- [X] sync data to clients
- [X] store data linked to each server or world or player
- [ ] ItemStackDataWrapper since you cant have fields on an item, dont even need the json file stuff, just save to nbt. i think it syncs automatically 
- [ ] store data linked to any entity or tile entity. maybe just go to nbt there as well 
- [ ] version adapters
- [ ] option to sync player data only to its player's client not everyone 

Replaces `WorldSavedData` and Forge capabilities but without the focus on mod interoperability.

### See [Usage](Saved-Data-Usage) for details