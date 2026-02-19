To insert or remove to/from Stat Data(Passives, Spells, etc), you have a few options, JSON or YAML Config file, or directly calling the API

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

Spells:
  - ID: "Shout_DisguiseSelf"
    Action: Insert
    ContainerSpells:
      - "Target_DisguiseSelf_Tiefling"
      - "Target_DisguiseSelf_HalfElf"
```

#### Remove example

```yaml
Spells:
  - ID: "Shout_DisguiseSelf"
    Action: Remove
    ContainerSpells:
      - "Target_DisguiseSelf_Tiefling"
```

#### Arbitrary stat fields

Despite the section name, the `Spells` config can modify **any** stat data
from `Stats/Generated/Data/*.txt` — including Passives, Statuses, Armor,
Weapons, etc. Any key that isn't reserved (`ID`, `Action`, `modGuid`,
`UUID`, `Comment`) is treated as a stat field name, and its values are
passed as strings to insert or remove.

```yaml
Spells:
  - ID: "SomePassive"
    Action: Insert
    Conditions:
      - "HasStatus('YOURMOD_STATUS',context.Source)"
  - ID: "SomeWeapon"
    Action: Insert
    Damage:
      - "1d8+3"
```

#### Optional mod dependency

Add `modGuid` to make an entry conditional on another mod being loaded:

```yaml
Spells:
  - ID: "Shout_DisguiseSelf"
    Action: Insert
    modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
    ContainerSpells:
      - "Target_DisguiseSelf_Tiefling"
```

| Field            | Required | Description |
|------------------|----------|-------------|
| `ID`             | Yes      | The stat entry ID to modify (Spell name, Passive name, etc.) |
| `Action`         | Yes      | `Insert` or `Remove` |
| `modGuid`        | No       | UUID of a required mod; entry is skipped if that mod is not loaded |
| *`<FieldName>`*  | Yes      | One or more stat field names (e.g. `ContainerSpells`, `Conditions`). Each is an array of string values to insert or remove. |

> **Note:** Any key not in the reserved set (`ID`, `Action`, `modGuid`, `UUID`, `Comment`)
> is treated as a stat field to modify. This means the config is not limited to
> `ContainerSpells` — you can target any field Script Extender can understand
> (excluding Functors).

#### YAML Anchors & Aliases

You can reuse shared spell lists across multiple container entries:

```yaml
_disguise_spells: &disguise_spells
  - "Target_DisguiseSelf_Tiefling"
  - "Target_DisguiseSelf_HalfElf"

Spells:
  - ID: "Shout_DisguiseSelf"
    Action: Insert
    ContainerSpells: *disguise_spells
  - ID: "Shout_DisguiseSelf_Druid"
    Action: Insert
    ContainerSpells: *disguise_spells
```

Each alias produces an independent deep copy.

## JSON Configuration
The Compatibility Framework allows you to modify Stats Data - that is, Spells, Passives, Statuses, Armor, Weapons, etc. A big use case for this would be dynamic insertion of data into a Container Spell, as in the below example, but any field that Script Extender is capable of understanding can be changed - as long as you're not trying to edit a Functor, basically.

Even though this is marked as the Spells Module, and the below  it encompasses Actions, Passives, Statuses, Armor, Weapons, etc. Any `Stats/Generated/Data/` .txt's data can be modified, and it would all be under the "Spells" section of your JSON config.

```json
{
  "FileVersion": 1,
  "Spells": [
    {
      "ID": "Spell to edit",
      "Action": "Insert",
      "ContainerSpells": [
        "Spell to add",
        "Another Spell to Add"
      ]
    },
    {
      "ID": "Shout_DisguiseSelf",
      "Action": "Remove",
      "ContainerSpells": [
        "Spell to Remove",
        "Another Spell to Remove",
        "etc"
      ]
    }
  ],
}
```

## API

The Compatibility Framework contains an API Endpoint to insert and remove Spells into containers.

### Adding/Removing Strings
`Api.InsertSpellStrings`
`Api.RemoveSpellStrings`


Your object will look like this:
```lua
MyBString = {
  payload = {
    modGuid = "Your Mod's UUID as defined in meta.lsx",
    Target = "The Spell ID you wish to insert into",
    Type = "ContainerSpells",
    SubSpells= {
      "A Spell ID",
      "Another Spell ID",
    }
  }
}
```