To Insert/Remove Boosts, PassivesAdded, PassivesRemoved, or Requirements to/from a Progression/Feat, you have a few options, JSON or YAML Config file, or directly calling the API

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

Strings live inside a `Progressions` or `Feats` entry, alongside any Selectors or Booleans you may also define.

#### Insert example (Progression)

```yaml
FileVersion: 1

Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Strings:
      - Action: Insert
        Type: Boosts
        Strings:
          - "ProficiencyBonus(SavingThrow,Constitution)"
          - "ActionResource(SpellSlot,1,1)"
      - Action: Insert
        Type: PassivesAdded
        Strings:
          - "MyCustomPassive"
```

#### Remove example

```yaml
Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Strings:
      - Action: Remove
        Type: Boosts
        Strings:
          - "ProficiencyBonus(SavingThrow,Constitution)"
```

#### Feat example

```yaml
Feats:
  - UUID: "feat-uuid-here"
    Strings:
      - Action: Insert
        Type: PassivesAdded
        Strings:
          - "MyFeatPassive"
```

Use `UUIDs` instead of `UUID` at the progression/feat level to apply the
same changes to multiple targets:

```yaml
Progressions:
  - UUIDs:
      - "0d4a6b4b-8162-414b-81ef-1838e36e778a"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Strings:
      - Action: Insert
        Type: Boosts
        Strings:
          - "ProficiencyBonus(SavingThrow,Constitution)"
```

#### Optional mod dependency

Add `modGuid` at the string entry level to make it conditional:

```yaml
Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Strings:
      - Action: Insert
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
        Type: Boosts
        Strings:
          - "ProficiencyBonus(SavingThrow,Constitution)"
```

#### Fields reference

| Field     | Required | Description |
|-----------|----------|-------------|
| `Action`  | Yes      | `Insert` or `Remove` |
| `Type`    | Yes      | `Boosts`, `PassivesAdded`, `PassivesRemoved`, or `Requirements` |
| `Strings` | Yes      | Array of boost/passive/requirement strings |
| `modGuid` | No       | UUID of a required mod; entry is skipped if that mod is not loaded |

> **Note:** The `Strings` section lives inside a `Progressions` or `Feats` entry —
> it is not a top-level config key. You can combine it with `Selectors`, `Subclasses`,
> and `Booleans` in the same entry.

#### YAML Anchors & Aliases

You can reuse a shared set of strings across multiple progressions:

```yaml
_con_save: &con_save
  - Action: Insert
    Type: Boosts
    Strings:
      - "ProficiencyBonus(SavingThrow,Constitution)"

Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Strings: *con_save
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Strings: *con_save
```

Each alias produces an independent deep copy.

## JSON Configuration

```json
{
  "FileVersion": 1,
  "Progressions": [
    {
      "UUID": "class-progression-uuid - use this or UUIDs, but not both",
      "UUIDs": ["first-class-progression-uuid", "second-class-progression-uuid"],
      "Strings": [
        {
          "Action": "Insert or Remove",
          "Type": "Boosts, PassivesAdded, PassivesRemoved, or Requirements",
          "modGuid": "UUID of required mod (Optional)",
          "Strings": ["Name of Passive or Boost/Requirement Function Call", "Another Name of Passive or Boost/Requirement Function Call"]
        }
      ]
    }
  ]
}
```

_Note_: "UUID" is for targeting a single Progression/Feat. "UUIDs" is an array, targeting multiple Progressions/Feats. This is used if you want your insert/removal action to target multiple Progressions/Feats with the same change.

_2nd Note: The target UUID or UUIDs should never point to data that has a MergedInto attribute. Instead, you should point them to the data that they merge into._

## API

The Compatibility Framework contains an API Endpoint to insert Boosts and PassivesAdded/Removed, allowing further compatibility among mods that deal with Progressions and Feats.

### Adding Strings
Behind the scenes, these all work in the same way, so the same API call can be used for all of them, but for ease of use, I've added multiple endpoints that will call the same logic:

- `Api.InsertBoosts`
- `Api.InsertPassives`
- `Api.InsertPassivesForRemoval`

Your object will look like this:
```lua
MyBString = {
  payload = {
    modGuid = "Your Mod's UUID as defined in meta.lsx",
    Target = "The Progression or Feat ID you're aiming for",
    FileType = "either Progression or Feat, defaults to Progression if not included",
    Type = "either Boosts, PassivesAdded, PassivesRemoved, or Requirements",
    Strings = {
      "Boost(1, 2, blah)",
      "OtherBoost(1)",
    }
  }
}
```

### Removing Strings
Behind the scenes, these all work in the same way, so the same API call can be used for all of them, but for ease of use, I've added multiple endpoints that will call the same logic:

- `Api.RemoveBoosts`
- `Api.RemovePassives`
- `Api.RemovePassivesForRemoval`

```lua
MyStringsToRemove = {
  Payload = {
    Target = "Feat or Progression UUID",
    FileType = "Either Progression or Feat, defaulting to Progression.",
    Type = "either Boosts, PassivesAdded, PassivesRemoved, or Requirements",
    Strings = {
      "Boost(1, 2, blah)",
      "OtherBoost(1),
    }
  }
}
```