# Subclass Addition
Adding subclasses is now automatic as of 2.6.5.8, and requires no action on a mod author's part. All you need is a valid ClassDescription entry with a ParentGuid value pointing to the ClassDescription node for its parent class, and CF will do the rest.

# Subclass Removal
To Remove Subclasses from a Progression (Implemented in 2.7.0.0), you have two options: The Config Method or directly calling the API. You may do this with a `CompatibilityFrameworkConfig.json` or `CompatibilityFrameworkConfig.yaml` file placed in your `Mods/ModName/ScriptExtender/` folder.

## YAML Config (Recommended - v2.8.0.0)
```yaml
FileVersion: 1

Progressions:
  - UUID: "UUID for the Main Class' Progression at the level at which subclasses are available  - use this or UUIDs, but not both"
    Subclasses:
      - Action: Remove
        UUID: "uuid-for-subclass-class-description"
        SubClassName: Subclass Name
        Class: class name

```

## JSON Config
```json
{
  "FileVersion": 1,
  "Progressions": [
    {
      "UUID": "class-progression-uuid - use this or UUIDs, but not both",
      "UUIDs": ["first-class-progression-uuid", "second-class-progression-uuid"],
      "Subclasses": [
        {
          "Action": "Remove",
          "UUID": "your-subclasses-class-description-uuid - use this or UUIDs, but not both",
          "UUIDs": ["first-subclass-class-description-uuid", "second-subclass-class-description-uuid"],
          "modGuid": "UUID Of Mod required for Removal (Optional - defaults to the one that provides the config)"
        }
      ]
    }
  ]
}
```

_Note: The target UUID or UUIDs should never point to data that has a MergedInto attribute. Instead, you should point them to the data that they merge into._

## API
### Api.RemoveSubClasses

`RemoveSubClasses` provides Compatibility Framework support for removing subclasses. It takes in a table of objects, each containing 3 values: `modGuid`, `subClassGuid`, and `class`. You will also want to change the `AuthorSubclass` variable name.

```lua
  local subClasses = {
    AuthorSubclass = {
      modGuid = "your-mods-uuid-in-metalsx",
      subClassGuid = "your-subclass-class-description-uuid",
      class = "lowercase parent class name"
    }
  }
```

***`AuthorSubclass`:*** Replace this with your username and the name of the subclass. Example: `FeriatHexblade`. These can be shortened.

***`modGuid`:*** Change the value to your Mod's `UUID` as defined in `meta.lsx`.

***`subClassGuid`:*** Change the value to your Subclasses `UUID` as defined in `ClassDescriptions.lsx`.

***`class`:*** This can be one of two things:
1. The lower-case name of your classes Parent class. This will typically be one of the following: `barbarian`, `bard`, `cleric`, `druid`, `fighter`, `monk`, `paladin`, `ranger`, `rogue`, `sorcerer`, `warlock`, `wizard`.
2. The UUID of the Progression at which the subclass options for the parent class become available.