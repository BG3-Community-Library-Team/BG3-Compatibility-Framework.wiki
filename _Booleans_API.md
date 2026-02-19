To change a boolean value on a Progression/Feat, you have a few options, JSON or YAML Config file, or directly calling the API

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

#### Progression example

```yaml
FileVersion: 1

Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Booleans:
      - Key: AllowImprovement
        Value: true
```

#### Feat example

```yaml
Feats:
  - UUID: "feat-uuid-here"
    Booleans:
      - Key: CanBeTakenMultipleTimes
        Value: false
```

#### Multiple targets (UUIDs)

Use `UUIDs` instead of `UUID` at the progression/feat level to apply the
same boolean change to multiple targets:

```yaml
Progressions:
  - UUIDs:
      - "0d4a6b4b-8162-414b-81ef-1838e36e778a"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Booleans:
      - Key: AllowImprovement
        Value: true
```

#### Fields reference

| Field   | Required | Description |
|---------|----------|-------------|
| `Key`   | Yes      | `AllowImprovement`, `IsMulticlass`, or `CanBeTakenMultipleTimes` |
| `Value` | Yes      | `true` or `false` |

> **Note:** The `Booleans` section lives inside a `Progressions` or `Feats` entry —
> it is not a top-level config key. You can combine it with `Selectors`, `Subclasses`,
> and `Strings` in the same entry.

#### YAML Anchors & Aliases

You can reuse a shared boolean across multiple progressions:

```yaml
_allow_improvement: &allow_improvement
  - Key: AllowImprovement
    Value: true

Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Booleans: *allow_improvement
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Booleans: *allow_improvement
```

Each alias produces an independent deep copy.

## Config

```json
{
  "FileVersion": 1,
  "Progressions": [
    {
      "UUID": "class-progression-uuid - use this or UUIDs, but not both",
      "UUIDs": ["first-class-progression-uuid", "second-class-progression-uuid"],
      "Booleans": [
        {
          "Key": "AllowImprovement, IsMulticlass, or CanBeTakenMultipleTimes"
          "Value": true/false
        }
      ]
   }
}
```

_Note: The target UUID or UUIDs should never point to data that has a MergedInto attribute. Instead, you should point them to the data that they merge into._

## API

The Compatibility Framework contains an API Endpoint to set Boolean values in Progressions or Feats

### Setting Booleans
Behind the scenes, these all work in the same way, so the same API call can be used for all of them, but for ease of use, I've added multiple endpoints that will call the same logic:

- `Api.SetBoolean`

Your object will look like this:
```lua
MyBoolean = {
  payload = {
    modGuid = "Your Mod's UUID as defined in meta.lsx",
    Target = "The Progression or Feat ID you're aiming for",
    FileType = "either Progression or Feat, defaults to Progression if not included",
    Key = "AllowImprovement, IsMulticlass, or CanBeTakenMultipleTimes",
    Value = True or False
  }
}
```