To insert or remove to/from an Action Resource Group, you have a few options, JSON or YAML Config file, or directly calling the API

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

ActionResourceGroups:
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Definitions:
      - "11111111-2222-3333-4444-555555555555"
      - "66666666-7777-8888-9999-aaaaaaaaaaaa"
    Action: Insert
```

#### Remove example

```yaml
ActionResourceGroups:
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Definitions:
      - "11111111-2222-3333-4444-555555555555"
    Action: Remove
```

#### Optional mod dependency

Add `modGuid` to make an entry conditional on another mod being loaded:

```yaml
ActionResourceGroups:
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
    Definitions:
      - "11111111-2222-3333-4444-555555555555"
    Action: Insert
```

| Field         | Required | Description |
|---------------|----------|-------------|
| `UUID`        | Yes      | UUID of the Action Resource Group Definition entry |
| `Definitions` | Yes      | Array of Action Resource UUIDs to insert or remove |
| `Action`      | Yes      | `Insert` or `Remove` |
| `modGuid`     | No       | UUID of a required mod; entry is skipped if that mod is not loaded |

> **Note:** The target UUID should never point to data that has a `MergedInto`
> attribute. Instead, point it to the data that they merge into.

#### YAML Anchors & Aliases

You can reuse a shared set of definitions across multiple entries:

```yaml
_common_defs: &common_defs
  - "11111111-2222-3333-4444-555555555555"
  - "66666666-7777-8888-9999-aaaaaaaaaaaa"

ActionResourceGroups:
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Definitions: *common_defs
    Action: Insert
  - UUID: "b2c3d4e5-f6a7-8901-bcde-f12345678901"
    Definitions: *common_defs
    Action: Insert
```

Each alias produces an independent deep copy.

## JSON Configuration
You may instead use a json configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "ActionResourceGroups": [
    {
      "UUID": "UUID of Action Resource Group Definition Entry",
      "Definitions": ["UUID of Action Resource", "UUID of Action Resource", "UUID of Action Resource"],
      "modGuid": "UUID of required mod (Optional)",
      "Action": "Insert or Remove"
    }
  ]
}
```

_Note: The target UUID or UUIDs should never point to data that has a MergedInto attribute. Instead, you should point them to the data that they merge into._

## API
The Compatibility Framework contains an API Endpoint to insert Action Resources into Action Resource Groups, allowing more convenience for mods that want to add Action Resources that function similarly to Spell Slots, or add new Groups.

### Adding/Removing Selectors
***`Api.AddSelectors`***

***`Api.RemoveSelectors`***

Both of these API calls take the same basic object - a Target UUID and a list of UUIDs that correlate to Action Resource Definitions.

```lua
local payload = {
    modGuid = "",
    TargetUUID = "",
    Definitions = {
      "", "", "", ...
    }
}
```