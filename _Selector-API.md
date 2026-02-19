To Insert/Remove Selectors to/from a Progression/Feat, you have a few options, JSON or YAML Config file, or directly calling the API

> **Note:**  The game reads ReplacePassives as SelectPassives - when manipulating a ReplacePassives selector, you may need to make it a SelectPassives selector instead

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

#### Adding a Selector (Progression)

```yaml
FileVersion: 1

Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Selectors:
      - Action: Insert
        Function: SelectSpells
        Overwrite: false
        Params:
          Guid: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
          Amount: "2"
          SelectorId: "BardCantrip"
          CastingAbility: "Charisma"
          ActionResource: ""
          PrepareType: "AlwaysPrepared"
          CooldownType: "Default"
```

#### Adding a Selector (Feat)

```yaml
Feats:
  - UUID: "feat-uuid-here"
    Selectors:
      - Action: Insert
        Function: SelectPassives
        Params:
          Guid: "passive-list-uuid"
          Amount: "1"
          SelectorId: "FeatPassive"
```

#### Removing a Selector

When removing, provide the list `UUID` instead of `Params`:

```yaml
Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Selectors:
      - Action: Remove
        Function: SelectSpells
        UUID: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
```

Use `UUIDs` instead of `UUID` at the progression/feat level to apply the
same selectors to multiple targets:

```yaml
Progressions:
  - UUIDs:
      - "0d4a6b4b-8162-414b-81ef-1838e36e778a"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Selectors:
      - Action: Insert
        Function: SelectSkills
        Params:
          Guid: "skill-list-uuid"
          Amount: "2"
```

#### Optional mod dependency

Add `modGuid` at the selector level to make it conditional:

```yaml
Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Selectors:
      - Action: Insert
        modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
        Function: SelectSpells
        Params:
          Guid: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
          Amount: "1"
```

#### Selector fields reference

| Field       | Required        | Description |
|-------------|-----------------|-------------|
| `Action`    | Yes             | `Insert` or `Remove` |
| `Function`  | Yes             | `SelectSpells`, `AddSpells`, `SelectSkills`, `SelectAbilities`, `SelectAbilityBonus`, `SelectEquipment`, `SelectSkillsExpertise`, or `SelectPassives` |
| `Params`    | Yes (Insert)    | Mapping of selector parameters (see Sample Objects below) |
| `UUID`      | Yes (Remove)    | UUID of the list referenced in the selector's first parameter |
| `Overwrite` | No              | Whether to replace an existing selector (not currently functional) |
| `modGuid`   | No              | UUID of a required mod; entry is skipped if that mod is not loaded |

#### YAML Anchors & Aliases

You can reuse shared selector definitions across multiple progressions:

```yaml
_spell_selector: &spell_selector
  - Action: Insert
    Function: SelectSpells
    Params:
      Guid: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
      Amount: "2"
      CastingAbility: "Charisma"

Progressions:
  - UUID: "0d4a6b4b-8162-414b-81ef-1838e36e778a"
    Selectors: *spell_selector
  - UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Selectors: *spell_selector
```

Each alias produces an independent deep copy.

> **Note:** Selectors live inside `Progressions` or `Feats` entries — they are
> not a top-level config key. The same YAML file can include Selectors alongside
> Subclasses, Strings, and Booleans in the same progression entry.

## JSON Configuration

#### Addition
```json
{
  "FileVersion": 1,
  "Progressions": [
    {
      "UUID": "class-progression-uuid - use this or UUIDs, but not both",
      "UUIDs": ["first-class-progression-uuid", "second-class-progression-uuid"],
      "Selectors": [
        {
          "modGuid": "UUID of Required Mod (Optional)",
          "Action": "Insert",
          "Function": "SelectSpells, AddSpells, SelectSkills, SelectAbilities, SelectAbilityBonus, SelectEquipment, SelectSkillsExpertise, SelectPassives",
          "Params": {
            "Guid": "uuid of list",
            "Amount": "amount to be selectable",
            // (See API section for other parameters)
          }
        }
      ]
    }
  ]
}
```

_Note: The target UUID or UUIDs should never point to data that has a MergedInto attribute. Instead, you should point them to the data that they merge into._

#### Removal
```json
{
  "FileVersion": 1,
  "Progressions": [
    {
      "UUID": "class-progression-uuid - use this or UUIDs, but not both",
      "UUIDs": ["first-class-progression-uuid", "second-class-progression-uuid"],
      "Selectors": [
        {
          "modGuid": "UUID of Required Mod (Optional)",
          "Action": "Remove",
          "Function": "SelectSpells, AddSpells, SelectSkills, SelectAbilities, SelectAbilityBonus, SelectEquipment, SelectSkillsExpertise, SelectPassives",
          "UUID": "uuid of list referenced in selectors first parameter",
        }
      ]
    }
  ]
}
```

## API

The Compatibility Framework contains an API Endpoint to insert Selectors, allowing further compatibility among mods that deal with Feats and Progressions.

### Removing Selectors
***`Api.RemoveSelectors`***


```lua
local payload = {
  TargetUUID = "feat or progression UUID",
  FileType = "Either Feat or Progression",
  Function = "Type of Selector",
  ListUUID = "List UUID referenced in selector's first parameter"
}
```

### Adding Selectors
***`Api.InsertSelectors`***

This will require a specific object, which will contain information on your ***Mod's UUID***, the ***Target Progression's UUID***, The type of ***Function*** you want to use, whether you want to ***Overwrite*** the existing selector (not currently functional), and the ***Parameters*** needed for your Selector.

This is a template for what the object _can_ contain (it will not contain every value present):
```lua
SelectorTemplate = {
  modGuid = "",                     -- UUID of provider mod
  Target = "",           -- UUID of Feat/progression
  FileType = "",                    -- Either "Feat" or "Progression", defaulting to "Progression"
  Function = "",                    -- SelectSpells, AddSpells, SelectSkills, SelectAbilities, SelectAbilityBonus, SelectEquipment, SelectSkillsExpertise, SelectPassives"
  Params = {
    Guid = "",                      -- Used in All
    Amount = "",                    -- Used in All but AddSpells (?)
    Arg3 = "",                      -- Used in SelectSpells and AddSpells for amount Prepared/Swappable
    Arg4 = "",                      -- Used in SelectSkillsExpertise, but not actually used anywhere, likely SelectorId
    SelectorId = "BardCantrip",     -- Reference to entry in Defaultvalues/ProgressionDescriptions to populate default selections or the name of the selector in CC/Level-up
    CastingAbility = "",            -- Used in Select Spells, AddSpells
    ActionResource = "",            -- UUID representation, used in Select Spells, AddSpells
    PrepareType = "AlwaysPrepared", -- Used in SelectSpells, AddSpells. Values: Default, AlwaysPrepared
    CooldownType = "UntilRest",     -- Used in SelectSpells, AddSpells. Values: Default, UntilRest
    BonusType = "AbilityBonus",     -- Used in SelectAbilityBonus
    LimitToProficiency = "false"    -- Used in SelectSkillsExpertise to limit options to those you're proficient in. Optional, defaults to `true`.
    Amounts = {
      2, 1                          -- Used in SelectAbilityBonus, maps to the amounts you get to add to each option
    }
  }
}
``` 

## Drop-In Template
To use this, you would do the following:
```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
    local selectors = {
        {
            modGuid = "meta.lsx UUID value",
            Target = "UUID OF FEAT/PROGRESSION",
            FileType = "Feat or Progression",
            FileType = "Progression",
            Params = {
                UUID = "Equipment Set UUID",
                Amount = "Number of selections available from set",
                SelectorId = "SelectorId Value from your DefaultValues/Equipment.lsx"
            }
        },
    }

    local function OnStatsLoaded()
        Mods.SubclassCompatibilityFramework.Api.InsertSelectors(selectors)
    end
    Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```

This example is for `SelectEquipment`. Just replace the selector with your own based on the below example objects. 

Here's a breakdown of what it's doing:

1. Checks if CF is loaded, and if so, defines Selectors object.
2. Creates a function `OnSessionLoaded()`, which calls the CF's `InsertSelector()` API Endpoint and passes through the Selectors object.
3. Calls `OnSessionLoaded()` once a game has begun.

## Sample Objects
There are a few different types of selectors. These sample objects will help you build out your Selector.

### SelectSpells
To insert SelectSpells(), you would create this object:

```lua
Selectors = {
  DescriptiveSelectorName = {
    modGuid = "UUID OF YOUR MOD",
    Target = "UUID OF FEAT/PROGRESSION",
    FileType = "Feat or Progression",
    Function = "SelectSpells",
    Params = {
      Guid = "SpellList Entry UUID",
      Amount = "Number of selections available, defaults to 1",
      SwapAmount = "Number of spells that can be swapped, defaults to 0",
      SelectorId = "(Optional), SelectorId value of `DefaultValue/Spells.lsx`",
      CastingAbility = "(Optional), Name of Attribute you'll use to cast with",
      ActionResource = "(Optional), UUID of Action Resource you'll use to cast the spells",
      PrepareType = "(Optional), AlwaysPrepared or Default (defaults to Default)",
      CooldownType = "(Optional), UntilRest or Default (defaults to Default)"
    }
  }
}
```

### AddSpells
To insert AddSpells(), you would create this object:

```lua
Selectors = {
  DescriptiveSelectorName = {
    modGuid = "UUID OF YOUR MOD",
    Target = "UUID OF FEAT/PROGRESSION",
    FileType = "Feat or Progression",
    Function = "AddSpells",
    Params = {
      Guid = "SpellList Entry UUID",
      SelectorId = "(Optional), SelectorId value of `DefaultValue/Spells.lsx`",
      CastingAbility = "(Optional), Name of Attribute you'll use to cast with",
      ActionResource = "(Optional), UUID of Action Resource you'll use to cast the spells",
      PrepareType = "(Optional), AlwaysPrepared or Default (defaults to Default)",
      CooldownType = "(Optional), UntilRest or Default (defaults to Default)"
    }
  }
}
```

### SelectPassives/SelectEquipment
To insert SelectPassives() or SelectEquipment(), you would create this object:

```lua
Selectors = {
  DescriptiveSelectorName = {
    modGuid = "UUID OF YOUR MOD",
    Target = "UUID OF FEAT/PROGRESSION",
    FileType = "Feat or Progression",
    Function = "SelectPassives or SelectEquipment",
    Params = {
      Guid = "PassiveList/EquipmentList Entry UUID",
      Amount = "Number of selections available",
      SelectorId = "(Optional), SelectorId value of DefaultValue/Equipment.lsx or DefaultValue/Passives.lsx"
    }
  }
}
```

### SelectAbilityBonus
To insert SelectAbilityBonus(), you would create this object:

```lua
Selectors = {
  DescriptiveSelectorName = {
    modGuid = "UUID OF YOUR MOD",
    Target = "UUID OF FEAT/PROGRESSION",
    FileType = "Feat or Progression",
    Function = "SelectAbilityBonus",
    Params = {
      Guid = "AbilityList Entry UUID",
      Amount = "Number of selections available, defaults to 0",
      BonusType= "AbilityBonus",
      Amounts= {
        "Number of first selection, defaults to 2", "Number of second selection, defaults to 1", ...
      }
    }
  }
}
```

### SelectSkills
To insert SelectSkills(), you would create this object:

```lua
Selectors = {
  DescriptiveSelectorName = {
    modGuid = "UUID OF YOUR MOD",
    Target = "UUID OF FEAT/PROGRESSION",
    FileType = "Feat or Progression",
    Function = "SelectSkills",
    Params = {
      Guid = "SkillList Entry UUID",
      Amount = "Number of selections available, default to 0",
      SelectorId= "(Optional) SelectorId value of DefaultValue/Skills.lsx",
    }
  }
}
```

### SelectSkillsExpertise
To insert SelectSkillsExpertise(), you would create this object:

```lua
Selectors = {
  DescriptiveSelectorName = {
    modGuid = "UUID OF YOUR MOD",
    Target = "UUID OF FEAT/PROGRESSION",
    FileType = "Feat or Progression",
    Function = "SelectSkillsExpertise",
    Params = {
      Guid = "SkillList Entry UUID",
      Amount = "Number of selections available, default to 0",
      LimitToProficiency = "(Optional) Defaults to true. Limits selectable options to those you have proficiency in.",
      SelectorId = "(Optional) SelectorId value of DefaultValue/Skills.lsx"
    }
  }
}
```
