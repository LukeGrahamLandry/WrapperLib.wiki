- [X] support configs on both client and server sides
- [X] sync server side configs to the client
- [X] define default values in code
- [X] generate default config file with comments
- [X] json format for good support of nested map data structures
- [X] server checks global folder so modpacks can ship defaults
- [X] no boilerplate: just write a data class
- [X] support for top level lists
- [X] option to put your file in a subdirectory of the config folder
- [X] reload server configs with reload command
- [ ] automatic integration with config screen apis
- [ ] generate english lang file for screens based on comment annotations
- [ ] min and max values for numbers with annotations
- [ ] validator annotation 
- [ ] reload configs on file change
- [ ] comment translations
- [ ] array or map of registry objects that removes missing ones
- [ ] could be wrapped in data.RegistryObjectGroup or data.RegistryObjectMap that can accept tags as well?
- [ ] nice error message for unrecognized fields 
- [ ] version adapters

Replaces Forge's included config system.

### See [Usage](Config-Usage) for details