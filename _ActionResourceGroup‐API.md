## Action Resource Group Compatibility

The Compatibility Framework contains an API Endpoint to insert Action Resources into Action Resource Groups, allowing more convenience for mods that want to add Action Resources that function similarly to Spell Slots.

## API Usage: Adding/Removing Selectors
***`Api.AddSelectors`***
***`Api.RemoveSelectors`***

```lua
local payload = {
    TargetUUID = "",
    Definitions = {
      "", "", "", ...
    }
}
```