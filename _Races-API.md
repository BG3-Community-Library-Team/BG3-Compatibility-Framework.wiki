## Races API
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using the following Endpoints:

### Api.InsertRaceChildData and Api.RemoveRaceChildData

`InsertRaceChildData` provides Compatibility Framework support for inserting children fields into Races.lsx entries at runtime. `RemoveRaceChildData` allows you to remove said fields. Both take the same payload:

```lua
  local raceChildData = {
    Author_ModDescriptor = {
      modGuid = "UUID defined in meta.lsx",
      subClassGuid = "UUID for Race to be affected",
      children = {
        entry = {
          Type = "Node ID - so ExcludeGods, EyeColors, Tags, etc.",
          Value = "UUID"
        },
        entryB = {
          Type = "Node ID - so ExcludeGods, EyeColors, Tags, etc.",
          Value = "UUID"
        }
      }
    }
  }
```
