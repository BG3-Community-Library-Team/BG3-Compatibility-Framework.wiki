# Adding Subclass Compatibility

## Getting Started

The Subclass Compatibility Framework(SCF) makes it easy to make your Subclass compatible with other Subclass mods. There are two options:

1. Utilizing the Subclass Compatibility Framework's Exposed API
2. Integrating Support into the Subclass Compatibility Framework

Using the API is by far the easiest approach, and has many benefits:
- No need to make Pull Requests to the SCF
- No need to wait for an update to the SCF Update for compatibility to work
- Many mods and mod requirements are already using the Script Extender, so you don't need to worry about "Yet another requirement"
- SCF support for your mod is entirely under your control - if you make any changes to your Subclass or Mod's UUID, you only need to update them within your mod. 
- The use of SCF is optional - your users don't need to install the SCF, as the Support function won't be triggered unless the Subclass Compatibility Framework is installed

For those that wish not to use the Script Extender in their mod, we'll be keeping Integrated support available, as outlined under [Integrating Support into SCF](#integrating-support-into-scf). As mods switch over to using SCF API, we'll phase out their entries in our codebase's integrated support.

## Utilizing SCF API

To use the SCF's API, be sure you have your mod [set up for the Script Extender](https://github.com/Norbyte/bg3se/blob/1e5009ea8bb619341bf394543bcfdb3c9ffe3a9f/API.md#getting-started), and then simply paste this into your `BootstrapServer.lua` and `BoostrapClient.lua` files:

```lua
if Ext.Mod.IsModLoaded("67fbbd53-7c7d-4cfa-9409-6d737b4d92a9") then
  local subClasses = {
    AuthorSubclass = {
      modGuid = "your-mods-uuid-in-metalsx",
      subClassGuid = "your-subclass-class-description-uuid",
      class = "lowercase parent class name or uuid of the progression where you get the subclass choice",
      subClassName = "English-localized name for your class (Optional)"
    }
  }

  local function OnSessionLoaded()
    Mods.SubclassCompatibilityFramework = Mods.SubclassCompatibilityFramework or {}
    Mods.SubclassCompatibilityFramework.API = Mods.SubclassCompatibilityFramework.Api or {}
    Mods.SubclassCompatibilityFramework.API.InsertSubClasses(subClasses)
  end

  Ext.Events.SessionLoaded:Subscribe(OnSessionLoaded)
end
```

What this does is, it checks if the SCF is installed by your user. If it is, it builds an object containing your Mod's UUID, your Subclass' UUID, the Parent Class, and a localized version of your Classes name. You'll need to make 4 changes here:

***`AuthorSubclass`:*** Replace this with your username and the name of the subclass. Example: `FeriatHexblade`. These can be shortened.

***`modGuid`:*** Change the value to your Mod's `UUID` as defined in `meta.lsx`.

***`subClassGuid`:*** Change the value to your Subclasses `UUID` as defined in `ClassDescriptions.lsx`.

***`class`:*** This can be one of two things:
1. The lower-case name of your classes Parent class. This will typically be one of the following: `barbarian`, `bard`, `cleric`, `druid`, `fighter`, `monk`, `paladin`, `ranger`, `rogue`, `sorcerer`, `warlock`, `wizard`.
2. The UUID of the Progression at which the subclass options for the parent class become available.

***`subClassName `:*** This field is optional. It will be used for a future sorting feature. Change the value to the English-localized name for your subclass.

Now you're all done! Be sure your mod loads earlier than `SubclassCompatibilityFramework`. 

## Integrating Support into SCF

If you'd rather use the integrated support method, you only need to add a small amount of code to the `ClassClassName.lua` file: 

- `SubclassCompatibilityFramework/Mods/SubclassCompatibilityFramework/ScriptExtender/Lua/SubclassSupport/ClassCLASSNAME.lua`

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
  }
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