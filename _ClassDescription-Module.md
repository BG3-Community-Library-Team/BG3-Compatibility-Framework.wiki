> Expanded in v2.9.0.0 (Blacklist support introduced v2.6.5.8)

To modify values for ClassDescription entries in a compatible way, you have a few options: JSON or YAML Config file, or directly calling the API.

ClassDescriptions define class-level properties like base HP, spellcasting ability, and various flags. They support four subsections:

- **Fields** — set properties such as `BaseHp`, `HpPerLevel`, `SpellCastingAbility`, `ClassEquipment`, and more
- **Booleans** — set boolean flags such as `CanLearnSpells`, `MustPrepareSpells`, `HasGod`
- **Tags** — add or remove Tags
- **Blacklist** — prevent subclass sorting for a class (existing feature)

## YAML Configuration (Recommended)

The Compatibility Framework allows you to dynamically modify ClassDescription entries using a YAML configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

ClassDescriptions:
  - UUID: "d8cadb42-a74f-428c-8a44-7f09c3d6e26f"
    Fields:
      - Key: BaseHp
        Value: 10
      - Key: HpPerLevel
        Value: 6
      - Key: SpellCastingAbility
        Value: "Charisma"
    Booleans:
      - Key: CanLearnSpells
        Value: true
      - Key: MustPrepareSpells
        Value: false
    Tags:
      - UUIDs:
          - "tag-uuid-a"
          - "tag-uuid-b"
        Action: Insert
        Type: Tags
```

You may supply a list of UUIDs instead of a single UUID:

```yaml
ClassDescriptions:
  - UUIDs:
      - "d8cadb42-a74f-428c-8a44-7f09c3d6e26f"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields:
      - Key: HpPerLevel
        Value: 6
```

> **Note:** Both `UUID` and `UUIDs` are accepted. The framework normalizes them internally.

#### Blacklist example

Prevent the framework from handling subclasses for a specific class:

```yaml
ClassDescriptions:
  - UUID: "d8cadb42-a74f-428c-8a44-7f09c3d6e26f"
    Blacklist: true
```

#### Tag removal example

```yaml
ClassDescriptions:
  - UUID: "d8cadb42-a74f-428c-8a44-7f09c3d6e26f"
    Tags:
      - UUIDs:
          - "tag-to-remove-uuid"
        Action: Remove
        Type: Tags
```

#### Optional mod dependency

Add `modGuid` at the subsection entry level to make it conditional on another mod:

```yaml
ClassDescriptions:
  - UUID: "d8cadb42-a74f-428c-8a44-7f09c3d6e26f"
    Fields:
      - Key: BaseHp
        Value: 12
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
    Booleans:
      - Key: CanLearnSpells
        Value: true
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
```

#### YAML Anchors & Aliases

You can reuse shared modifications across multiple ClassDescriptions:

```yaml
_hp_changes: &hp_changes
  - Key: BaseHp
    Value: 10
  - Key: HpPerLevel
    Value: 6

ClassDescriptions:
  - UUID: "d8cadb42-a74f-428c-8a44-7f09c3d6e26f"
    Fields: *hp_changes
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Fields: *hp_changes
```

Each alias produces an independent deep copy.

### Subsection Reference

#### Fields

| Field | Required | Description |
|---|---|---|
| Key | Yes | The ClassDescription field name to set (see list below) |
| Value | Yes | The value to assign |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

Supported field names:

`AnimationSetPriority`, `BaseHp`, `CharacterCreationPose`, `ClassEquipment`, `ClassHotbarColumns`, `CommonHotbarColumns`, `HpPerLevel`, `ItemsHotbarColumns`, `LearningStrategy`, `MulticlassSpellcasterModifier`, `Name`, `ParentGuid`, `PrimaryAbility`, `ProgressionTableUUID`, `SoundClassType`, `SpellCastingAbility`, `SpellList`, `SubclassTitle`

> **Note:** Field names are validated against a whitelist. If a key is not recognized, a warning will be logged and the entry will be skipped. Fields such as `DisplayName`, `Description`, and `ResourceUUID` are intentionally excluded.

#### Booleans

| Field | Required | Description |
|---|---|---|
| Key | Yes | The boolean field name to set (see list below) |
| Value | Yes | `true` or `false` |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

Supported boolean field names:

`CanLearnSpells`, `HasGod`, `IsDefaultForUseSpellAction`, `MustPrepareSpells`

#### Tags

| Field | Required | Description |
|---|---|---|
| UUIDs | Yes | Array of Tag UUIDs to insert or remove |
| Action | Yes | `Insert` or `Remove` |
| Type | Yes | `Tags` |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

#### Blacklist

| Field | Required | Description |
|---|---|---|
| Blacklist | Yes | `true` to prevent subclass sorting; `false` or omit to allow |

## JSON Configuration

You may instead use a JSON configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "ClassDescriptions": [
    {
      "UUID": "classdescription-uuid — use this or UUIDs, but not both",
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
      ],
      "Tags": [
        {
          "UUIDs": ["tag-uuidA", "tag-uuidB"],
          "Action": "Insert or Remove",
          "Type": "Tags",
          "modGuid": "UUID of required mod (Optional)"
        }
      ],
      "Blacklist": true
    }
  ]
}
```

Note: Only include `UUID` or `UUIDs`, not both.

2nd Note: The target UUID or UUIDs should never point to data that has a `MergedInto` attribute. Instead, you should point them to the data that they merge into.

## API

The Compatibility Framework contains API endpoints to modify ClassDescription entries via Lua. ClassDescriptions use the same generic Field, Boolean, and Tag APIs parameterized with `FileType = "ClassDescription"`.

### Fields

`Api.SetField`

```lua
local fieldPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "ClassDescription UUID",
  FileType = "ClassDescription",
  Key = "BaseHp",
  Value = 10
}
```

### Booleans

`Api.SetBoolean`

```lua
local booleanPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "ClassDescription UUID",
  FileType = "ClassDescription",
  Key = "CanLearnSpells",
  Value = true
}
```

### Tags

`Api.InsertTags`   `Api.RemoveTags`

```lua
local tagPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  TargetUUID = "ClassDescription UUID",
  FileType = "ClassDescription",
  TagType = "Tags",
  TagList = {
    "tag-uuid-a",
    "tag-uuid-b"
  }
}
```

### Blacklist

`Api.ClassBlacklist`

```lua
local blacklistPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "ClassDescription UUID"
}
```

### Drop-In Template

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local fields = {
    {
      modGuid = "your-mod-uuid",
      Target = "d8cadb42-a74f-428c-8a44-7f09c3d6e26f",
      FileType = "ClassDescription",
      Key = "BaseHp",
      Value = 10
    },
    {
      modGuid = "your-mod-uuid",
      Target = "d8cadb42-a74f-428c-8a44-7f09c3d6e26f",
      FileType = "ClassDescription",
      Key = "HpPerLevel",
      Value = 6
    }
  }

  local booleans = {
    {
      modGuid = "your-mod-uuid",
      Target = "d8cadb42-a74f-428c-8a44-7f09c3d6e26f",
      FileType = "ClassDescription",
      Key = "CanLearnSpells",
      Value = true
    }
  }

  local tags = {
    {
      modGuid = "your-mod-uuid",
      TargetUUID = "d8cadb42-a74f-428c-8a44-7f09c3d6e26f",
      FileType = "ClassDescription",
      TagType = "Tags",
      TagList = { "tag-uuid-a" }
    }
  }

  local function OnStatsLoaded()
    Mods.SubclassCompatibilityFramework.Api.SetField(fields)
    Mods.SubclassCompatibilityFramework.Api.SetBoolean(booleans)
    Mods.SubclassCompatibilityFramework.Api.InsertTags(tags)
  end
  Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```
