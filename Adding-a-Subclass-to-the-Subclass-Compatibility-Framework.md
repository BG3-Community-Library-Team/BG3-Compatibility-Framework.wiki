# Adding Subclass Compatibility

## Getting Started

The Subclass Compatibility Framework makes it easy to make your Subclass compatible with other Subclass mods. You only need to add a small amount of code to the `ClassClassName.lua` file: 

1. `SubclassCompatibilityFramework/Mods/SubclassCompatibilityFramework/ScriptExtender/Lua/SubclassSupport/ClassCLASSNAME.lua`

#### Setting up a branch
- Be sure to set up a branch for this, with a descriptive name:
`git checkout -b "my-subclass-support"`, replacing `my-subclass-support` with the descriptive branch name

Now you're ready to get cooking!

#### Adding a new Entry
The latest update to the Subclass Compatibility Framework to use the Script Extender has simplified the process significantly. Let's take a look at `ClassBard.lua` to see what we need to do:

```lua
Ext.Require("SubclassSupport/_SCF_Globals.lua")

-- Subclass Definitions
local subClasses = {
  BonebreakerGlamour = { -- College of Glamour by Bonebreaker687
    modGuid = "50b1fe7-4733-40bd-9506-5f5dd2bad616",
    subClassGuid = "3450a3cb-1831-4387-9214-70a9267b5a4b",
    class = "bard",
    subClassName = "College of Glamour"
  },
  DrozZhatPlayers = { -- College of Players by DroZzhat
    modGuid = "1be07b69-db2d-4df4-9f3f-1b00fd07e2cb",
    subClassGuid = "5c6d6be7-f302-4dfa-9545-3dc719f1abbd",
    class = "bard",
    subClassName = "College of Players"
  },
--[[
  MySubclass = {
    modGuid = "GUID from your meta.lsx file",
    suibClassGuid = "UUID from your CLassDescription",
    class ="bard",
    subClassName = "Localized Name of Subclass for sorting"
  }
]] --
}

if subClasses ~= nil then
  for _, subClass in pairs(subClasses) do
    table.insert(SCF_SupportedSubClasses, subClass)
  end
end

SCF_SupportedClassDict['bard'] = ""

```

There's a lot going on here, but we only need to care about one section: The `subClasses`  variable. In this section, there's a series of objects defining each Subclass, specifically four pieces of information. Let's take a look at one of these objects in the Bard file.

```lua
BonebreakerGlamour = { -- College of Glamour by Bonebreaker687
    modGuid = "50b1fe7-4733-40bd-9506-5f5dd2bad616",
    subClassGuid = "3450a3cb-1831-4387-9214-70a9267b5a4b",
    class = "bard",
    subClassName = "College of Glamour"
}
```

***modGuid:*** This is the UUID defined in your mod's `meta.lsx` file. Providing this allows the Framework to detect if your mod is installed, and make it playable if it is.

***subClassGuid:*** This is the UUID defined in your mod's `ClassDefinitions.lsx` file, in the entry for your Subclass. 

***class:*** This must always be a lowercase name of the main class you're working with. Valid values are: `barbarian`, `bard`, `cleric`, `druid`, `fighter`, `monk`, `paladin`, `ranger`, `rogue`, `sorcerer`, `warlock`, `wizard`.

***subClassName:*** This should be a localized name for your subclass. This will be used in a future update to sort the list of Subclasses, ensuring they all display in alphabetical order.

Once you've inserted your Subclass Object with the relevant data, it's time to test your changes, and then submit. Save the file, and package the mod using the Modder's Multitool. When you load it, you'll want to slot it in at the **bottom** of your load order.

If all goes well, you should be ready to push your branch and make a Pull Request, where it'll be reviewed and approved