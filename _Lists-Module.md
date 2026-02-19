To insert or remove to/from Spell, Skill, Ability, Equipment, or PassiveLists, you have a few options, JSON or YAML Config file, or directly calling the API.

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically insert and remove children fields from `Races.lsx` entries using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

```yaml
FileVersion: 1

Lists:
  - Action: Insert
    UUID: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
    Type: SpellList
    Items:
      - "Target_HoldPerson"
      - "CL_Target_SkeletonFinger"
```

Use `UUIDs` instead of `UUID` to apply the same items to more than one list
in a single entry:

```yaml
Lists:
  - Action: Insert
    UUIDs:
      - "cdea5ca8-e43f-4830-a265-76fec11ab79a"
      - "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Type: SpellList
    Items:
      - "Target_HoldPerson"
      - "CL_Target_SkeletonFinger"
```

#### Remove example

```yaml
Lists:
  - Action: Remove
    UUID: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
    Type: SpellList
    Items:
      - "Target_HoldPerson"
```

#### Optional mod dependency

Add `modGuid` to make an entry conditional on another mod being loaded:

```yaml
Lists:
  - Action: Insert
    UUID: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
    Type: SpellList
    modGuid: "67fbbd53-7c7d-4cfa-9409-6d737b4d92a9"
    Items:
      - "Target_HoldPerson"
```

| Field     | Required | Description |
|-----------|----------|-------------|
| `Action`  | Yes      | `Insert` or `Remove` |
| `UUID`    | Yes*     | UUID of the target list |
| `UUIDs`   | Yes*     | Array of list UUIDs (use instead of `UUID` to target multiple lists) |
| `Type`    | Yes      | `SpellList`, `SkillList`, `AbilityList`, `EquipmentList`, or `PassiveList` |
| `Items`   | Yes      | Array of item names (spell names, passive names, etc.) |
| `modGuid` | No       | UUID of a required mod; entry is skipped if that mod is not loaded |

\* Provide either `UUID` or `UUIDs`, not both.

> **Note:** The target UUID(s) should never point to a list that has a
> `MergedInto` attribute. Instead, point them to the list that they merge into.

#### YAML Anchors & Aliases

You can use YAML anchors to reuse a shared item list across multiple entries:

```yaml
_common_spells: &common_spells
  - "Target_HoldPerson"
  - "CL_Target_SkeletonFinger"

Lists:
  - Action: Insert
    UUID: "cdea5ca8-e43f-4830-a265-76fec11ab79a"
    Type: SpellList
    Items: *common_spells
  - Action: Insert
    UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    Type: SpellList
    Items: *common_spells
```

Each alias produces an independent deep copy.

## JSON Configuration
You may instead use a json configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.json`:

```json
{
  "FileVersion": 1,
  "Lists": [
    {
      "Action": "Insert or Remove",
      "UUID": "UUID of List",
      "UUIDs": ["UUID of List", "Another UUID of a List"],
      "Type": "SpellList, SkillList, AbilityList, EquipmentList, or PassiveList",
      "modGuid": "UUID of required mod (Optional)",
      "Items": ["Name of Spell/Passive/etc", "additional spell/passive/etc name"]
    }
  ]
}
```
_Note: Only include UUID ***OR*** UUIDs_

_2nd Note: The target UUID or UUIDs should never point to a List that has a MergedInto attribute. Instead, you should point them to the list that they merge into._
## API Usage
The Compatibility Framework contains an API Endpoint to insert into or Remove from AbilityLists, SpellLists, PassiveLists, EquipmentLists, and SkillLists, allowing better compatibility among mods that deal with Lists.

***`Api.InsertToList`***
***`Api.RemoveFromList`***

Your object will look like this:
```lua
MyList = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  TargetList = "The UUID of the List you want to insert into",
  ListType = "Either SpellList, SkillList, EquipmentList, AbilityList, or PassiveList",
  ListItems = {
    "Spell Name, Skill Name, or Passive Name here",
    "Another Spell/SKill/Passive Name",
    "etc, etc"
  }
}
```
At this point, it doesn't appear that I can do much with Color Definitions,  but I'll be keeping an eye out for SE support of those resource types.

An example of adding to the Spell Lists:

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local lists = {
    ListAddition = {
      modGuid = "396c5966-09b0-40a1-af3f-93a5e9ce71c0",
      TargetList = "cdea5ca8-e43f-4830-a265-76fec11ab79a",
      ListType = "SpellList",
      ListItems = {
        "Target_HoldPerson",
        "CL_Target_SkeletonFinger",
      }
    },
  }

  local function OnStatsLoaded()
    Mods.SubclassCompatibilityFramework.Api.InsertToList(lists)
  end
  Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
end
```

This example uses the Shadar-Kai Spell List from Community Library, adding Target_HoldPerson and CL_Target_SkeletonFinger to the list.
