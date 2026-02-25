> Introduced in v2.9.0.0

To modify values for Backgrounds in a compatible way, you have a few options: JSON or YAML Config file, or directly calling the API.

Backgrounds support three subsections:

- **Tags** — add or remove Tags
- **Strings** — insert or remove `Passives`
- **Booleans** — set boolean properties such as `Hidden`

## YAML Configuration (Recommended)

The Compatibility Framework allows you to dynamically modify Background entries using a YAML configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

Backgrounds:
  - UUID: "633aa4be-365f-4358-ba56-e2b85f9a88ec"
    Tags:
      - UUIDs:
          - "tag-uuid-a"
          - "tag-uuid-b"
        Action: Insert
    Strings:
      - Action: Insert
        Type: Passives
        Strings:
          - "MyCustomPassive"
          - "AnotherPassive"
    Booleans:
      - Key: Hidden
        Value: false
```

You may provide a group of UUIDs, rather than just a single UUID:

```yaml
Backgrounds:
  - UUIDs:
      - "633aa4be-365f-4358-ba56-e2b85f9a88ec"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Strings:
      - Action: Insert
        Type: Passives
        Strings:
          - "SharedPassive"
```

> **Note:** Both `UUID` and `UUIDs` are accepted. The framework normalizes them internally.

#### Tag removal example

```yaml
Backgrounds:
  - UUID: "633aa4be-365f-4358-ba56-e2b85f9a88ec"
    Tags:
      - UUIDs:
          - "tag-to-remove-uuid"
        Action: Remove
```

#### Passive removal example

```yaml
Backgrounds:
  - UUID: "633aa4be-365f-4358-ba56-e2b85f9a88ec"
    Strings:
      - Action: Remove
        Type: Passives
        Strings:
          - "PassiveToRemove"
```

#### Hide a background from character creation

```yaml
Backgrounds:
  - UUID: "633aa4be-365f-4358-ba56-e2b85f9a88ec"
    Booleans:
      - Key: Hidden
        Value: true
```

#### Optional mod dependency

Add `modGuid` at the subsection entry level to make it conditional on another mod:

```yaml
Backgrounds:
  - UUID: "633aa4be-365f-4358-ba56-e2b85f9a88ec"
    Strings:
      - Action: Insert
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
        Type: Passives
        Strings:
          - "MyCustomPassive"
    Tags:
      - UUIDs:
          - "tag-uuid-a"
        Action: Insert
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
```

#### YAML Anchors & Aliases

You can reuse shared modifications across multiple Backgrounds:

```yaml
_shared_passives: &shared_passives
  - Action: Insert
    Type: Passives
    Strings:
      - "MyCustomPassive"

Backgrounds:
  - UUID: "633aa4be-365f-4358-ba56-e2b85f9a88ec"
    Strings: *shared_passives
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Strings: *shared_passives
```

Each alias produces an independent deep copy.

### Subsection Reference

#### Tags

| Field | Required | Description |
|---|---|---|
| UUIDs | Yes | Array of Tag UUIDs to insert or remove |
| Action | Yes | `Insert` or `Remove` |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

#### Strings

| Field | Required | Description |
|---|---|---|
| Action | Yes | `Insert` or `Remove` |
| Type | Yes | `Passives` |
| Strings | Yes | Array of passive names to insert or remove |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

> **Note:** For Backgrounds, the Strings subsection targets the `Passives` field. Set `Type` to `Passives`.

#### Booleans

| Field | Required | Description |
|---|---|---|
| Key | Yes | The boolean field name to set (see list below) |
| Value | Yes | `true` or `false` |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

Supported boolean field names:

`Hidden`

## JSON Configuration

You may instead use a JSON configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "Backgrounds": [
    {
      "UUID": "background-uuid — use this or UUIDs, but not both",
      "UUIDs": ["first-background-uuid", "second-background-uuid"],
      "Tags": [
        {
          "UUIDs": ["tag-uuidA", "tag-uuidB"],
          "Action": "Insert or Remove",
          "modGuid": "UUID of required mod (Optional)"
        }
      ],
      "Strings": [
        {
          "Action": "Insert or Remove",
          "Type": "Passives",
          "modGuid": "UUID of required mod (Optional)",
          "Strings": ["PassiveA", "PassiveB"]
        }
      ],
      "Booleans": [
        {
          "Key": "Hidden",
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

The Compatibility Framework contains API endpoints to modify Background entries via Lua. Backgrounds use the same generic Tag, String, and Boolean APIs parameterized with `FileType = "Background"`.

### Tags

`Api.InsertTags`   `Api.RemoveTags`

```lua
local tagPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  TargetUUID = "Background UUID",
  FileType = "Background",
  TagList = {
    "tag-uuid-a",
    "tag-uuid-b"
  }
}
```

### Strings

`Api.InsertStrings`   `Api.RemoveStrings`

```lua
local stringPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "Background UUID",
  FileType = "Background",
  Type = "Passives",
  Strings = {
    "MyCustomPassive",
    "AnotherPassive"
  }
}
```

### Booleans

`Api.SetBoolean`

```lua
local booleanPayload = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  Target = "Background UUID",
  FileType = "Background",
  Key = "Hidden",
  Value = false
}
```

### Drop-In Template

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local tags = {
    {
      modGuid = "your-mod-uuid",
      TargetUUID = "background-uuid",
      FileType = "Background",
      TagList = { "tag-uuid-a" }
    }
  }

  local strings = {
    {
      modGuid = "your-mod-uuid",
      Target = "background-uuid",
      FileType = "Background",
      Type = "Passives",
      Strings = { "MyCustomPassive" }
    }
  }

  local booleans = {
    {
      modGuid = "your-mod-uuid",
      Target = "background-uuid",
      FileType = "Background",
      Key = "Hidden",
      Value = false
    }
  }

  local function OnStatsLoaded()
    Mods.SubclassCompatibilityFramework.Api.InsertTags(tags)
    Mods.SubclassCompatibilityFramework.Api.InsertStrings(strings)
    Mods.SubclassCompatibilityFramework.Api.SetBoolean(booleans)
  end
  Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```
