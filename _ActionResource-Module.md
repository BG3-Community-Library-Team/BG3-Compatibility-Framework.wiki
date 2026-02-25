> Introduced in v2.9.0.0

To modify values for ActionResource definitions in a compatible way, you have a few options: JSON or YAML Config file, or directly calling the API.

ActionResources define the resources used by classes and abilities (e.g. spell slots, rage charges, bardic inspiration). They support two subsections:

- **Fields** — set properties such as `Name`, `MaxLevel`, `MaxValue`, `DiceType`, and `ReplenishType`
- **Booleans** — set boolean flags such as `IsHidden`, `IsSpellResource`, `ShowOnActionResourcePanel`, and more

> **Note:** This module is for modifying ActionResource *definitions*. To add or remove resources from an ActionResourceGroup, use the [Action Resource Groups Module](https://github.com/BG3-Community-Library-Team/BG3-Compatibility-Framework/wiki/_ActionResourceGroup%E2%80%90API) instead.

## YAML Configuration (Recommended)

The Compatibility Framework allows you to dynamically modify ActionResource entries using a YAML configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

ActionResources:
  - UUID: "d136c5d9-0ff0-43da-acce-a74a07f8d6bf"
    Fields:
      - Key: MaxLevel
        Value: 9
      - Key: ReplenishType
        Value:
          - Rest
    Booleans:
      - Key: IsSpellResource
        Value: true
      - Key: ShowOnActionResourcePanel
        Value: true
```

You may provide a list of UUIDs rather than just a single UUID:

```yaml
ActionResources:
  - UUIDs:
      - "d136c5d9-0ff0-43da-acce-a74a07f8d6bf"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields:
      - Key: ShowOnActionResourcePanel
        Value: true
```

> **Note:** Both `UUID` and `UUIDs` are accepted. The framework normalizes them internally.

#### Fields-only example

All properties — including booleans — can be set through the `Fields` subsection if preferred:

```yaml
ActionResources:
  - UUID: "d136c5d9-0ff0-43da-acce-a74a07f8d6bf"
    Fields:
      - Key: MaxLevel
        Value: 9
      - Key: IsSpellResource
        Value: true
      - Key: ShowOnActionResourcePanel
        Value: true
```

#### Optional mod dependency

Add `modGuid` at the field or boolean entry level to make it conditional on another mod:

```yaml
ActionResources:
  - UUID: "d136c5d9-0ff0-43da-acce-a74a07f8d6bf"
    Fields:
      - Key: MaxLevel
        Value: 12
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
```

#### YAML Anchors & Aliases

You can reuse shared modifications across multiple ActionResources:

```yaml
_show_on_panel: &show_on_panel
  - Key: ShowOnActionResourcePanel
    Value: true

ActionResources:
  - UUID: "d136c5d9-0ff0-43da-acce-a74a07f8d6bf"
    Booleans: *show_on_panel
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Booleans: *show_on_panel
```

Each alias produces an independent deep copy.

### Subsection Reference

#### Fields

| Field | Required | Description |
|---|---|---|
| Key | Yes | The ActionResource field name to set (see list below) |
| Value | Yes | The value to assign |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

Supported field names:

`DiceType`, `MaxLevel`, `MaxValue`, `Name`, `ReplenishType`

> **Note:** `ReplenishType` expects an array value (e.g. `["Rest"]` in JSON, or a YAML list). Boolean fields can also be set via `Fields`, but using the `Booleans` subsection is recommended for clarity.

#### Booleans

| Field | Required | Description |
|---|---|---|
| Key | Yes | The boolean field name to set (see list below) |
| Value | Yes | `true` or `false` |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

Supported boolean field names:

`IsHidden`, `IsSpellResource`, `PartyActionResource`, `ShowOnActionResourcePanel`, `UpdatesSpellPowerLevel`

## JSON Configuration

You may instead use a JSON configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "ActionResources": [
    {
      "UUID": "actionresource-uuid — use this or UUIDs, but not both",
      "UUIDs": ["first-uuid", "second-uuid"],
      "Fields": [
        {
          "Key": "FieldName",
          "Value": "Field Value",
          "modGuid": "UUID of required mod (Optional)"
        }
      ],
      "Booleans": [
        {
          "Key": "BooleanFieldName",
          "Value": true,
          "modGuid": "UUID of required mod (Optional)"
        }
      ]
    }
  ]
}
```

Note: Only include `UUID` or `UUIDs`, not both.

2nd Note: The target UUID or UUIDs should never point to data that has a `MergedInto` attribute. Instead, you should point them to the data that they merge into.

## API

The Compatibility Framework contains API endpoints to modify ActionResource entries via Lua. ActionResources use the same generic Field and Boolean APIs parameterized with `FileType = "ActionResource"`.

### Fields

`Api.SetField`

```lua
local fieldPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "ActionResource UUID",
  FileType = "ActionResource",
  Key = "MaxLevel",
  Value = 9
}
```

### Booleans

`Api.SetBoolean`

```lua
local booleanPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "ActionResource UUID",
  FileType = "ActionResource",
  Key = "IsSpellResource",
  Value = true
}
```

### Drop-In Template

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local fields = {
    {
      modGuid = "your-mod-uuid",
      Target = "d136c5d9-0ff0-43da-acce-a74a07f8d6bf",
      FileType = "ActionResource",
      Key = "MaxLevel",
      Value = 9
    },
    {
      modGuid = "your-mod-uuid",
      Target = "d136c5d9-0ff0-43da-acce-a74a07f8d6bf",
      FileType = "ActionResource",
      Key = "ReplenishType",
      Value = {"Rest"}
    }
  }

  local booleans = {
    {
      modGuid = "your-mod-uuid",
      Target = "d136c5d9-0ff0-43da-acce-a74a07f8d6bf",
      FileType = "ActionResource",
      Key = "IsSpellResource",
      Value = true
    },
    {
      modGuid = "your-mod-uuid",
      Target = "d136c5d9-0ff0-43da-acce-a74a07f8d6bf",
      FileType = "ActionResource",
      Key = "ShowOnActionResourcePanel",
      Value = true
    }
  }

  local function OnStatsLoaded()
    Mods.SubclassCompatibilityFramework.Api.SetField(fields)
    Mods.SubclassCompatibilityFramework.Api.SetBoolean(booleans)
  end
  Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```
