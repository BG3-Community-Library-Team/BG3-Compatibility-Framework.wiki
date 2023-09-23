## Lists Compatibility

The Compatibility Framework contains an API Endpoint to insert into SpellLists, PassiveLists, and SkillLists, allowing better compatibility among mods that deal with Lists.

## API Usage
***`Api.InsertToList`***


Your object will look like this:
```lua
MyList = {
  modGuid = "Your mod's UUID as defined in meta.lsx",
  TargetList = "The UUID of the List you want to insert into",
  ListType = "Either SpellList, SkillList, or PassiveList",
  ListItems = {
    "Spell Name, Skill Name, or Passive Name here",
    "Another Spell/SKill/Passive Name",
    "etc, etc"
  }
}
```
At this point, it doesn't appear that I can do much with Equipment Lists, Ability Lists, Color Definitions, or CampChestTemplates(all also types of Lists), but I'll be keeping an eye out for SE support of those resource types.