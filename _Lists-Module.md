To insert or remove to/from Spell, Skill, Ability, Equipment, or PassiveLists, you have a few options, JSON or YAML Config file, or directly calling the API.

## YAML Configuration (Recommended - v2.8.0.0)
The Compatibility Framework allows you to dynamically Modify List data using a yaml configuration file, `Mods/ModName/ScriptExtender/CompatibilityFrameworkConfig.yaml`:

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

| Field | Required | Description |
|---|---|---|
| Action | Yes | `Insert` or `Remove` |
| UUID | Yes* | UUID or array of of the target list (may also use UUIDs) |
| Type | Yes | `SpellList`, `SkillList`, `AbilityList`, `EquipmentList`, or `PassiveList` |
| Items | Yes** | Array of item names (spell names, passive names, etc.) |
| Inherit | No** | UUID or array of UUIDs of source lists to inherit all items from (always treated as Insert) |
| Exclude | No** | UUID or array of UUIDs of source lists whose items should be removed (always treated as Remove) |
| modGuid | No | UUID of a required mod; entry is skipped if that mod is not loaded |

\*\* At least one of `Items`, `Inherit`, or `Exclude` must be provided.

> **Note:** The target UUID(s) should never point to a list that has a `MergedInto` attribute. Instead, point them to the list that they merge into.

#### Inherit from another list

Use `Inherit` to pull all items from one or more source lists into your target list. This is always treated as an **Insert** operation regardless of the entry's `Action` field.

`Inherit` accepts a single UUID string or an array of UUID strings.

```yaml
Lists:
  - Action: Insert
    UUID: "target-list-uuid"
    Type: SpellList
    Inherit: "source-list-uuid"
```

Inherit from multiple source lists:

```yaml
Lists:
  - Action: Insert
    UUID: "target-list-uuid"
    Type: SpellList
    Inherit:
      - "source-list-A"
      - "source-list-B"
```

> **Note:** Inheritance is **transitive** — if Source List A itself inherits from Source List C, your target list will also receive Source List C's items. Circular inheritance is detected and safely ignored.

#### Exclude items from another list

Use `Exclude` to remove all items belonging to one or more source lists from your target list. This is always treated as a **Remove** operation regardless of the entry's `Action` field.

`Exclude` accepts a single UUID string or an array of UUID strings.

```yaml
Lists:
  - Action: Remove
    UUID: "target-list-uuid"
    Type: SpellList
    Exclude: "unwanted-list-uuid"
```

Exclude from multiple source lists:

```yaml
Lists:
  - Action: Remove
    UUID: "target-list-uuid"
    Type: SpellList
    Exclude:
      - "unwanted-list-uuid-1"
      - "unwanted-list-uuid-2"
```

> **Note:** Exclusion is **not transitive** — only items directly in the specified source list are removed. Items that the source list itself inherits from elsewhere are not affected.

#### Combining Items, Inherit, and Exclude

You can use `Items`, `Inherit`, and `Exclude` together in a single entry. Each field is processed independently:

- `Items` follows the entry's `Action` (Insert or Remove)
- `Inherit` always inserts items from the source list(s)
- `Exclude` always removes items from the source list(s)

```yaml
Lists:
  - Action: Insert
    UUID: "target-list-uuid"
    Type: SpellList
    Items:
      - "Target_HoldPerson"
    Inherit: "source-list-uuid"
    Exclude: "unwanted-list-uuid"
```

In this example:
1. Items from `source-list-uuid` are inherited into the target list
2. `Target_HoldPerson` is explicitly added
3. Any items found in `unwanted-list-uuid` are removed from the final result

**Resolution order at commit time:**
1. Base game items in the target list
2. Inherited items (from `Inherit` sources)
3. Explicit additions (from `Items` with `Action: Insert`)
4. Excluded items removed (from `Exclude` sources)
5. Explicit removals (from `Items` with `Action: Remove`)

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
      "UUID": "UUID of List" OR ["UUID of List", "Another UUID of a List"],
      "Type": "SpellList, SkillList, AbilityList, EquipmentList, or PassiveList",
      "modGuid": "UUID of required mod (Optional)",
      "Items": ["Name of Spell/Passive/etc", "additional spell/passive/etc name"],
      "Inherit": "Source List UUID or Array of Source List UUIDs (Optional)",
      "Exclude": "Source List UUID or Array of Source List UUIDs (Optional)"
    }
  ]
}
```

_Note: The target UUID or UUIDs should never point to a List that has a MergedInto attribute. Instead, you should point them to the list that they merge into._

## API Usage
The Compatibility Framework contains an API Endpoint to insert into or Remove from AbilityLists, SpellLists, PassiveLists, EquipmentLists, and SkillLists, allowing better compatibility among mods that deal with Lists.

| Method | Purpose |
|---|---|
| `Api.InsertToList` | Add explicit items to a list |
| `Api.RemoveFromList` | Remove explicit items from a list |
| `Api.InheritList` | Inherit items from source list(s) into a target list |
| `Api.ExcludeFromList` | Exclude items belonging to source list(s) from a target list |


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

#### Payload Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `modGuid` | `string` | Yes | UUID of the calling mod (as defined in `meta.lsx`) |
| `TargetList` | `string` | Yes | UUID of the target list to modify |
| `ListType` | `string` | Yes | `SpellList`, `SkillList`, `EquipmentList`, `AbilityList`, or `PassiveList` |
| `ListItems` | `table` | No* | Explicit items to add/remove |
| `InheritFrom` | `string[]` | No* | UUIDs of lists to inherit all items from |
| `ExcludeFrom` | `string[]` | No* | UUIDs of lists whose items should be excluded |

\* At least one of `ListItems`, `InheritFrom`, or `ExcludeFrom` must be present.

> **Note:** In the API, inheritance source UUIDs use the field name `InheritFrom` (not `Inherit`), and exclusion source UUIDs use `ExcludeFrom` (not `Exclude`). The config files use the shorter `Inherit`/`Exclude` names, which are automatically translated.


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

#### Inheriting from a source list (API)

Use `Api.InheritList` to pull all items from one or more source lists into a target list:

```lua
local inheritPayload = {
  {
    modGuid = "your-mod-guid",
    TargetList = "target-list-uuid",
    ListType = "SpellList",
    InheritFrom = { "source-list-uuid-A", "source-list-uuid-B" }
  }
}

local function OnStatsLoaded()
  Mods.SubclassCompatibilityFramework.Api.InheritList(inheritPayload)
end
Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
```

#### Excluding items from a source list (API)

Use `Api.ExcludeFromList` to remove all items belonging to a source list from a target list:

```lua
local excludePayload = {
  {
    modGuid = "your-mod-guid",
    TargetList = "target-list-uuid",
    ListType = "SpellList",
    ExcludeFrom = { "unwanted-list-uuid" }
  }
}

local function OnStatsLoaded()
  Mods.SubclassCompatibilityFramework.Api.ExcludeFromList(excludePayload)
end
Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
```

#### Combining Items with Inherit/Exclude (API)

You can include `InheritFrom` and/or `ExcludeFrom` alongside `ListItems` in a single payload passed to `Api.InsertToList`:

```lua
local combinedPayload = {
  {
    modGuid = "your-mod-guid",
    TargetList = "target-list-uuid",
    ListType = "SpellList",
    ListItems = { "Target_HoldPerson" },
    InheritFrom = { "source-list-uuid" }
  }
}

local function OnStatsLoaded()
  Mods.SubclassCompatibilityFramework.Api.InsertToList(combinedPayload)
end
Ext.Events.StatsLoaded:Subscribe(OnStatsLoaded)
```

> **Important:** `InheritFrom` is only processed on Add/Insert actions and `ExcludeFrom` is only processed on Remove actions. If you pair a field with the wrong action type (e.g. `ExcludeFrom` on `Api.InsertToList`), a warning will be logged identifying your mod and the mismatched field will be skipped.
