To insert or remove to/from Race child entries, you have a few options, JSON or YAML Config file, or directly calling the API

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

Races:
  - UUID: "9c61a74a-20df-4119-89c5-d996956b6c66"
    Children:
      - Type: EyeColors
        Values:
          - "bdf9b779-002c-4077-b377-8ea7c1faa795"
          - "3e4d5829-7bfd-446a-9e7d-ac8d0948c1e4"
        Action: Insert
      - Type: LipsMakeupColors
        Values:
          - "bdf9b779-002c-4077-b377-8ea7c1faa795"
        Action: Remove
```

| Field    | Required | Description |
|----------|----------|-------------|
| `UUID`   | Yes      | The Race's UUID from `Races.lsx` |
| `Type`   | Yes      | The `node id=""` value (e.g. `EyeColors`, `LipsMakeupColors`, `Tags`) |
| `Values` | Yes      | Array of UUIDs to insert or remove |
| `Action` | Yes      | `Insert` or `Remove` |
| `modGuid`| No       | UUID of a required mod; entry is skipped if that mod is not loaded |

> **Note:** Both JSON and YAML configs are processed by the same handler.
> You only need one config file per mod, not both.

#### YAML Anchors & Aliases

YAML supports anchors (`&name`) and aliases (`*name`) for reusing repeated
blocks. This is useful when multiple races share the same children:

```yaml
_shared_eye_colors: &eye_colors
  - Type: EyeColors
    Values: ["bdf9b779-002c-4077-b377-8ea7c1faa795"]
    Action: Insert
  - Type: EyeColors
    Values: ["aabb0011-2233-4455-6677-8899aabbccdd"]
    Action: Insert

Races:
  - UUID: "9c61a74a-20df-4119-89c5-d996956b6c66"
    Children: *eye_colors
  - UUID: "0ab83885-cdb6-44e2-8b56-91a387287e5d"
    Children: *eye_colors
```

Each alias produces an independent deep copy, so modifications to one
reference do not affect others.

## JSON Configuration
You may instead use a json configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "Races": [
    {
      "UUID": "Race's UUID",
      "Children": [
        {
          "Type": "EyeColors",
          "modGuid": "UUID of required mod (Optional)",
          "Values": ["bdf9b779-002c-4077-b377-8ea7c1faa795", "3e4d5829-7bfd-446a-9e7d-ac8d0948c1e4"],
          "Action": "Insert"
        },
        {
          "Type": "LipsMakeupColors",
          "modGuid": "UUID of required mod (Optional)",
          "Values": ["bdf9b779-002c-4077-b377-8ea7c1faa795"],
          "Action": "Remove"
        }
      ]
    }
  ]
}
```

The `Type` field corresponds to the `node id=""` value of a given element. You can add and remove multiple entries by providing additional objects wrapped in curly braces.

_Note: The target UUID or UUIDs should never point to data that has a MergedInto attribute. Instead, you should point them to the data that they merge into._

## API
The Compatibility Framework also allows you to dynamically insert and remove children fields from `Races.lsx` entries in LUA using the following Endpoints, if you feel more comfortable making the changes in lua:

### Api.InsertRaceChildData and Api.RemoveRaceChildData

`InsertRaceChildData` provides Compatibility Framework support for inserting children fields into Races.lsx entries at runtime. `RemoveRaceChildData` allows you to remove said fields. Both take the same payload:

```lua
  local raceChildData = {
    Author_ModDescriptor = {
      modGuid = "UUID defined in meta.lsx",
      raceGuid= "UUID for Race to be affected",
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
