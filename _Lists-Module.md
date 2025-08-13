To insert or remove to/from Spell, Skill, Ability, Equipment, or PassiveLists, you have two options, the Config method or directly calling the API

## Config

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
