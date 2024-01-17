To Insert/Remove Subclasses to/from a Progression, you have two options: The Config Method or directly calling the API

## Config

```json
{
  "FileVersion": 1,
  "Progressions": [
    {
      "UUID": "class-progression-uuid - use this or UUIDs, but not both",
      "UUIDs": ["first-class-progression-uuid", "second-class-progression-uuid"],
      "Subclasses": [
        {
          "UUID": "your-subclasses-class-description-uuid - use this or UUIDs, but not both",
          "UUIDs": ["first-subclass-class-description-uuid", "second-subclass-class-description-uuid"],
          "modGuid": "UUID Of Mod required for Insertion (Optional - defaults to the one that provides the config)"
        }
      ]
    }
  ]
}
```

## API
### Api.InsertSubClasses

`InsertSubClasses` provides Compatibility Framework support for individual subclasses. It takes in a table of objects, each containing 3-4 values: `modGuid`, `subClassGuid`, `class`, and `subClassName`. You will also want to change the `AuthorSubclass` variable name.

```lua
  local subClasses = {
    AuthorSubclass = {
      modGuid = "your-mods-uuid-in-metalsx",
      subClassGuid = "your-subclass-class-description-uuid",
      class = "lowercase parent class name",
      subClassName = "English-localized name for your class (Optional)"
    }
  }
```

***`AuthorSubclass`:*** Replace this with your username and the name of the subclass. Example: `FeriatHexblade`. These can be shortened.

***`modGuid`:*** Change the value to your Mod's `UUID` as defined in `meta.lsx`.

***`subClassGuid`:*** Change the value to your Subclasses `UUID` as defined in `ClassDescriptions.lsx`.

***`class`:*** This can be one of two things:
1. The lower-case name of your classes Parent class. This will typically be one of the following: `barbarian`, `bard`, `cleric`, `druid`, `fighter`, `monk`, `paladin`, `ranger`, `rogue`, `sorcerer`, `warlock`, `wizard`.
2. The UUID of the Progression at which the subclass options for the parent class become available.

***`subClassName `:*** This field is optional. It will be used for a future sorting feature. Change the value to the English-localized name for your subclass.

### Api.InsertClass

`InsertClass` allows a custom class to be supported by `InsertSubClasses`' `class` value. This is not needed for the base game classes, however if you want to support custom subclasses for your custom class, you would use this. It takes in two values: `className` and `classGuid`.

```lua
Api.InsertClass("druid", "95322dde-349a-4101-964f-9aa46abd890b")
```

***`className`:*** This can be one of two things:

1. An all-lower-case string representation of your class. Ex. `artificer`. This value will be referenced in the `class` field for `InsertSubClasses`.
2. The UUID of the Progression at which the subclass options for the parent class become available.

***`classGuid`:*** The `UUID` defined for the subclass-level Progression in `Progressions.lsx` for your Class.

### Api.InsertLevelOneProgression

`InsertLevelOneProgression` works identically to the above, but inserts the data into a bucket specific to the Multiclass variation progression that exists for classes at which you choose your subclass at level 1. Be sure to call this using the same `className` field you used for your `InsertClass` call.