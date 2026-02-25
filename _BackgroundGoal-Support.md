> Introduced in v2.9.0.0

To modify values for BackgroundGoal entries in a compatible way, you have a few options: JSON or YAML Config file, or directly calling the API.

BackgroundGoals define the inspiration objectives tied to each Background. They support a single subsection:

- **Fields** — set scalar properties such as `InspirationPoints`, `RewardLevel`, `BackgroundUuid`, and `ExperienceReward`

## YAML Configuration (Recommended)

The Compatibility Framework allows you to dynamically modify BackgroundGoal entries using a YAML configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

BackgroundGoals:
  - UUID: "fc8b0dcc-01fc-4d18-818e-457f37a2516b"
    Fields:
      - Key: InspirationPoints
        Value: 2
      - Key: RewardLevel
        Value: 3
```

Use `UUIDs` instead of `UUID` to apply the same modifications to more than one BackgroundGoal:

```yaml
BackgroundGoals:
  - UUIDs:
      - "fc8b0dcc-01fc-4d18-818e-457f37a2516b"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields:
      - Key: InspirationPoints
        Value: 2
```

> **Note:** Both `UUID` (string or array) and `UUIDs` (string or array) are accepted. The framework normalizes them internally.

#### Optional mod dependency

Add `modGuid` at the field entry level to make it conditional on another mod:

```yaml
BackgroundGoals:
  - UUID: "fc8b0dcc-01fc-4d18-818e-457f37a2516b"
    Fields:
      - Key: InspirationPoints
        Value: 3
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
```

#### YAML Anchors & Aliases

You can reuse shared field modifications across multiple BackgroundGoals:

```yaml
_extra_inspiration: &extra_inspiration
  - Key: InspirationPoints
    Value: 3

BackgroundGoals:
  - UUID: "fc8b0dcc-01fc-4d18-818e-457f37a2516b"
    Fields: *extra_inspiration
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields: *extra_inspiration
```

Each alias produces an independent deep copy.

### Fields Reference

| Field | Required | Description |
|---|---|---|
| Key | Yes | The BackgroundGoal field name to set (see list below) |
| Value | Yes | The value to assign |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

Supported field names:

`BackgroundUuid`, `ExperienceReward`, `InspirationPoints`, `RewardLevel`

> **Note:** Field names are validated against a whitelist. If a key is not recognized, a warning will be logged and the entry will be skipped.

## JSON Configuration

You may instead use a JSON configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "BackgroundGoals": [
    {
      "UUID": "backgroundgoal-uuid — use this or UUIDs, but not both",
      "UUIDs": ["first-backgroundgoal-uuid", "second-backgroundgoal-uuid"],
      "Fields": [
        {
          "Key": "FieldName",
          "Value": "Field Value",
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

The Compatibility Framework contains API endpoints to modify BackgroundGoal entries via Lua. BackgroundGoals use the generic Field API parameterized with `FileType = "BackgroundGoal"`.

### Fields

`Api.SetField`

```lua
local fieldPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "BackgroundGoal UUID",
  FileType = "BackgroundGoal",
  Key = "InspirationPoints",
  Value = 3
}
```

### Drop-In Template

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local fields = {
    {
      modGuid = "your-mod-uuid",
      Target = "fc8b0dcc-01fc-4d18-818e-457f37a2516b",
      FileType = "BackgroundGoal",
      Key = "InspirationPoints",
      Value = 3
    },
    {
      modGuid = "your-mod-uuid",
      Target = "fc8b0dcc-01fc-4d18-818e-457f37a2516b",
      FileType = "BackgroundGoal",
      Key = "RewardLevel",
      Value = 5
    }
  }

  local function OnStatsLoaded()
    Mods.SubclassCompatibilityFramework.Api.SetField(fields)
  end
  Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```
