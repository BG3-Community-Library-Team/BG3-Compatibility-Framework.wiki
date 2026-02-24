> Introduced in 2.8.0.0

To modify values for Origins in a compatible way, you have a few options, JSON or YAML Config file, or directly calling the API

Origins support three subsections:
- **Tags** — add or remove `ReallyTags` and `AppearanceTags`
- **Fields** — set scalar properties such as `ClassUUID`, `LockClass`, `BodyShape`, etc.
- **Strings** — insert or remove `Passives`

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically modify Origin entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

Origins:
  - UUID: "b60618d1-c262-42b5-9fdd-2c0f7aa5e5af"
    Tags:
      - UUIDs:
          - "tag-uuid-a"
          - "tag-uuid-b"
        Action: Insert
        Type: Really
    Fields:
      - Key: LockClass
        Value: false
      - Key: ClassUUID
        Value: "new-class-uuid"
    Strings:
      - Action: Insert
        Type: Passives 
        Strings:
          - "MyCustomPassive"
          - "AnotherPassive"
```

Use `UUIDs` instead of `UUID` to apply the same modifications to more than one Origin:

```yaml
Origins:
  - UUIDs:
      - "b60618d1-c262-42b5-9fdd-2c0f7aa5e5af"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields:
      - Key: LockClass
        Value: false
```

#### Tag removal example

```yaml
Origins:
  - UUID: "b60618d1-c262-42b5-9fdd-2c0f7aa5e5af"
    Tags:
      - UUIDs:
          - "tag-to-remove-uuid"
        Action: Remove
        Type: Really
```

#### Optional mod dependency

Add `modGuid` at the subsection entry level to make it conditional on another mod:

```yaml
Origins:
  - UUID: "b60618d1-c262-42b5-9fdd-2c0f7aa5e5af"
    Fields:
      - Key: ClassUUID
        Value: "new-class-uuid"
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
    Strings:
      - Action: Insert
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
        Strings:
          - "MyCustomPassive"
```

#### YAML Anchors & Aliases

You can reuse shared modifications across multiple Origins:

```yaml
_unlock_class: &unlock_class
  - Key: LockClass
    Value: false

Origins:
  - UUID: "b60618d1-c262-42b5-9fdd-2c0f7aa5e5af"
    Fields: *unlock_class
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields: *unlock_class
```

Each alias produces an independent deep copy.

### Subsection Reference

#### Tags

| Field    | Required | Description |
|----------|----------|-------------|
| `UUIDs`  | Yes      | Array of Tag UUIDs to insert or remove |
| `Action` | Yes      | `Insert` or `Remove` |
| `Type`   | Yes      | `Really` (for ReallyTags) or `Appearance` (for AppearanceTags) |

#### Fields

| Field     | Required | Description |
|-----------|----------|-------------|
| `Key`     | Yes      | The Origin field name to set (see list below) |
| `Value`   | Yes      | The value to assign |
| `modGuid` | No       | UUID of a required mod; entry is skipped if that mod is not loaded |

**Supported field names:**

`AvailableInCharacterCreation`, `BackgroundUUID`, `BodyShape`, `BodyType`,
`ClassEquipmentOverride`, `ClassUUID`, `CloseUpA`, `CloseUpB`,
`DefaultsTemplate`, `ExcludesOriginUUID`, `GlobalTemplate`, `GodUUID`,
`Identity`, `IntroDialogUUID`, `IsHenchman`, `LockBody`, `LockClass`,
`LockRace`, `RaceUUID`, `SubRaceUUID`, `VoiceTableUUID`

> **Note:** Field names are validated against a whitelist. If a key is not
> recognized, a warning will be logged and the entry will be skipped.

#### Strings

| Field     | Required | Description |
|-----------|----------|-------------|
| `Action`  | Yes      | `Insert` or `Remove` |
| `Strings` | Yes      | Array of passive names to insert or remove |
| `modGuid` | No       | UUID of a required mod; entry is skipped if that mod is not loaded |

> **Note:** For Origins, the Strings subsection always targets the `Passives` field.
> No `Type` key is needed (unlike Progression/Feat Strings which require
> specifying `Boosts`, `PassivesAdded`, etc.).


## JSON Configuration File
You may instead use a json configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "Origins": [
    {
      "UUID": "origin-uuid — use this or UUIDs, but not both",
      "UUIDs": ["first-origin-uuid", "second-origin-uuid"],
      "Tags": [
        {
          "UUIDs": ["tag-uuidA", "tag-uuidB"],
          "Action": "Insert or Remove",
          "Type": "Really or Appearance"
        }
      ],
      "Fields": [
        {
          "Key": "FieldName",
          "Value": "Field Value",
          "modGuid": "UUID of required mod (Optional)"
        }
      ],
      "Strings": [
        {
          "Action": "Insert or Remove",
          "modGuid": "UUID of required mod (Optional)",
          "Strings": ["PassiveA", "PassiveB"]
        }
      ]
    }
  ]
}
```

Note: Only include `UUID` *or* `UUIDs`, not both.

2nd Note: The target UUID or UUIDs should never point to data that has a MergedInto
attribute. Instead, you should point them to the data that they merge into.

## API

The Compatibility Framework contains API endpoints to modify Origin entries via Lua. Origins use the same generic Tag, Field, and String APIs parameterized with `FileType = "Origin"`.

### Tags

`Api.InsertTags` &ensp; `Api.RemoveTags`

```lua
local tagPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  TargetUUID = "Origin UUID",
  FileType = "Origin",
  TagType = "Really or Appearance",
  TagList = {
    "tag-uuid-a",
    "tag-uuid-b"
  }
}
```

### Fields

`Api.SetField`

```lua
local fieldPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "Origin UUID",
  FileType = "Origin",
  Key = "LockClass",
  Value = false
}
```

### Strings

`Api.InsertStrings` &ensp; `Api.RemoveStrings`

```lua
local stringPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "Origin UUID",
  FileType = "Origin",
  Type = "Passives",
  Strings = {
    "MyCustomPassive",
    "AnotherPassive"
  }
}
```

### Drop-In Template

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local tags = {
    {
      modGuid = "your-mod-uuid",
      TargetUUID = "origin-uuid",
      FileType = "Origin",
      TagType = "Really",
      TagList = { "tag-uuid-a" }
    }
  }

  local fields = {
    {
      modGuid = "your-mod-uuid",
      Target = "origin-uuid",
      FileType = "Origin",
      Key = "LockClass",
      Value = false
    }
  }

  local strings = {
    {
      modGuid = "your-mod-uuid",
      Target = "origin-uuid",
      FileType = "Origin",
      Type = "Passives",
      Strings = { "MyCustomPassive" }
    }
  }

  local function OnStatsLoaded()
    Mods.SubclassCompatibilityFramework.Api.InsertTags(tags)
    Mods.SubclassCompatibilityFramework.Api.SetField(fields)
    Mods.SubclassCompatibilityFramework.Api.InsertStrings(strings)
  end
  Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```