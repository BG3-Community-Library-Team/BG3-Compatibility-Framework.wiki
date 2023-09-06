# Adding Subclass Compatibility

## Getting Started

The Subclass Compatibility Framework makes it easy to make your Subclass compatible with other Subclass mods. You only need to add a small amount of code to three files: 

1. `SubclassCompatibilityFramework/Public/SubclassCompatibilityFramework/Progressions/Progressions.lsx`
2. `SubclassCompatibilityFrameworkDummies/Public/SubclassCompatibilityFrameworkDummies/ClassDefinitions/ClassDefinitions.lsx`
3. `SubclassCompatibilityFrameworkDummies/Localization/LANGUAGE/SCF_Dummy_Locals.xml`

Before we jump into the guide, here's [a clean example PR](https://github.com/BG3-Community-Library-Team/BG3-Community-Library/pull/39/files) of what these additions will look like.

#### Setting up a branch
- Be sure to set up a branch for this, with a descriptive name:
`git checkout -b "my-subclass-support"`, replacing `my-subclass-support` with the descriptive branch name

Now you're ready to get cooking!

## Progressions
In `Progressions.lsx`, underneath the Integrated Race progressions, you'll find a progression for each class, at the level at which they gain subclasses. All that you need to do here is add your Subclass's Subclass node in your subclass' class progression. At the time of writing, the Monk progression makes for a good example, and looks like this:

```xml
        <node id="Progression">
          <attribute id="Boosts" type="LSString" value="ActionResource(KiPoint,1,0);ActionResource(DeflectMissiles_Charge,1,0)"/>
          <attribute id="Level" type="uint8" value="3"/>
          <attribute id="Name" type="LSString" value="Monk"/>
          <attribute id="PassivesAdded" type="LSString" value="DeflectMissiles"/>
          <attribute id="ProgressionType" type="uint8" value="0"/>
          <attribute id="TableUUID" type="guid" value="fe1319a2-86be-469c-aab5-e3b0bd714e0e"/>
          <attribute id="UUID" type="guid" value="296468cb-3640-4460-9f44-b30ee820a9ed"/>
          <children>
            <node id="SubClasses">
                <children>
                  <node id="SubClass">
                    <attribute id="Object" type="guid" value="22894c32-54cf-49ea-b366-44bfcf01bb2a"/>
                  </node>
                  <node id="SubClass">
                    <attribute id="Object" type="guid" value="2a5e3097-384c-4d29-8d6e-054fdfd26b80"/>
                  </node>
                  <node id="SubClass">
                    <attribute id="Object" type="guid" value="bf46d73f-d406-4cb8-9a1d-e6e758ca02c7"/>
                  </node>
                  <!-- Place Mod-added Subclass Nodes here --> 
                  <node id="SubClass"> <!-- Kensei by YuukaYunna -->
                    <attribute id="Object" type="guid" value="dd9f59af-7b14-4d01-bb7a-cbb372ff0a7a"/>
                  </node>
                  <node id="SubClass"> <!-- Sun Soul by Kingdomyoshi -->
                    <attribute id="Object" type="guid" value="62db00d9-2298-43a3-9fd8-64cdfed3a0df"/>
                  </node>
                </children>
              </node>
          </children>
        </node>
```

Below the Comment declaring to Place mod-added subclass nodes beneath, we have two nodes, one for the Kensei Monk, the other for the Way of the Sun Soul. You'll also notice that commented beside the subclass node is the Class' name and author. These help both for organization and readability, as well as a quick and easy way to know who made which subclass.

#### Testing
Now, you can test this already - package your local branch of the Community Library, no need to do anything with the dummies module just yet. Make sure you have a load order like the following:

```
- ImprovedUI (optional, recommended)
- SubclassCompatibilityFrameworkDummies
- Any Subclass Mods you want to test with
- Your Subclass Mod
- SubclassCompatibilityFramework
- Other mods
``` 

When you load in, go to Character Creation if your subclass selection is at level 1, or play your way (unless you have a handy save ready for level-up) to the level needed to test your class. Once you reach the subclass choice level, you should see your subclass showing up as an option, alongside any other subclasses you test it with.

But that's the happy path. Try this again, but without your mod loaded - after all, most players will only want a few different options. When you reach the UI with the Subclass selection pane, the game will crash without warning. This is because the progression is trying to access a Class' ID that doesn't exist. That's where our SubclassCompatibilityFrameworkDummies module comes in.

## ClassDefinitions
In SubclassCompatibilityFrameworkDummies, we need a few things: A dummied version `ClassDefinition` Entry to load when the actual progression doesn't exist, and Localization strings for it. First, let's take a look at `ClassDefinitions`. The very first entry will do nicely for an example:
```xml
                <!-- Fighter Dummies - Default to Champion -->
                <node id="ClassDescription"> <!-- Marksman by afftor -->
                    <attribute id="CharacterCreationPose" type="guid" value="0f07ec6e-4ef0-434e-9a51-1353260ccff8"/>
                    <attribute id="Description" type="TranslatedString" handle="hb16578b7ge970g45degb107g46f8f4488855" version="1"/>
                    <attribute id="DisplayName" type="TranslatedString" handle="h80c43d10gdad0g4b1eg98fegbf98531745a8" version="1"/>
                    <attribute id="LearningStrategy" type="uint8" value="1"/>
                    <attribute id="Name" type="FixedString" value="Marksman"/>
                    <attribute id="ParentGuid" type="guid" value="721dfac3-92d4-41f5-b773-b7072a86232f"/>
                    <attribute id="PrimaryAbility" type="uint8" value="1"/>
                    <attribute id="ProgressionTableUUID" type="guid" value="9b2ff703-7924-4a66-b119-ae4d716a4522"/>
                    <attribute id="SoundClassType" type="FixedString" value="Fighter"/>
                    <attribute id="SpellCastingAbility" type="uint8" value="0"/>
                    <attribute id="UUID" type="guid" value="a9d9450b-52e3-4412-8559-322b6f5f7d7d"/>
                </node>
```
Here we have a pretty simple object, annotated once again with a comment identifying the Subclass and Mod Author, and above that, a comment identifying the main class, and what subclass's progressions to default to if the modded subclass isn't installed. 

#### Adding a new Entry
For a new subclass, if an entry already exists for the parent class, just copy and paste an existing entry. If not, find an entry in the unpacked `Shared` or `SharedDev` `ClassDefinitions` file for a subclass of the parent class you're aiming for. There's only a few things we need to do next:

1. Change the UUID of your new `ClassDefinition` entry to the UUID of your mod's `ClassDefinition` entry. 
2. Change the Name of your new `ClassDefinition` entry to the Name of your mod's `ClassDefinition` entry.
3. Generate a new localization handle for the DisplayName field, and optionally the Description field. (Important! Using the localization handle of the mod's `ClassDefinition` entry will cause isssues)

Now we're ready to move on to Localization! We're almost done.

## Localization
Now we're at the last stage, unless you count generating the pak files. We're going to want to stay in `SubclassCompatibilityFrameworkDummies`, entering the `Localization/LANGUAGE/` folder, and opening `CL_Dummy_Locales.xml`.

Here, we'll take that new handle you generated and add a new entry. Here's an example of one:
```xml
<content contentuid="h0a60522cg4df1g47e3gaf11g0f209b12b678" version="1">(Not Installed) Shadow Sorcery</content>
```

The convention we want here is to use the Modded Subclass' name, prefixed with "(Not Installed) ". The reasoning for this is that currently, there's no known way to hide the uninstalled Modded Subclasses. Having (Not Installed) will prevent players from becoming confused, and thinking there's a Subclass they can play with even though it isn't present.

After making your entry, take a closer look at the first entry in the file. This is the Description entry. You can copy this handle over to your dummy `ClassDefinition` entry's description field, or you can add a more verbose one, perhaps pointing to the Mod's name and Nexus link.

Now, we'll use LSLib to convert our `CLSCF_Dummy_Locales.xml` to a `.loca` file, and pack both SubclassCompatibilityFramework and SubclassCompatibilityFrameworkDummies, then import them into your load order.

The load order should look something like this:
```
- ImprovedUI (Optional, Recommended)
- SubclassCompatibilityFrameworkDummies
- Subclass Mods you wish to test with
- Your Subclass Mod (Except when testing without to ensure the game doesn't crash)
- SubclassCompatibilityFramework
- Other Mods
```

If all goes well, you should be ready to push your branch and make a Pull Request, where it'll be reviewed and approved