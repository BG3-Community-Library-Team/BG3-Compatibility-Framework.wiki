In 2.x.x.x, Modifying ShapeshiftRules will supported by Compatibility Framework. ShapeshiftRules are made mostly of structures already supported - primarily strings, booleans, and simple tables. They have a large amount of potential values to be aware of.

The base of your configuration structure should look something like this:

```json
{
  "FileVersion": 1,
  "ShapeshiftRules": [
    {
      "UUID": "rulebook-uuid - use this or UUIDs, but not both",
      "UUID": ["first-rulebook-uuid", "second-rulebook-uuid"],
      "modGuid": "UUID of mod required for this to take effect (optional)"
    }
  ]
}
```
## ShapeshiftRules - Booleans
Within each object in your ShapeshiftRules array, you can place a `Booleans` array of objects. You can see an example of what this [might look like](https://github.com/BG3-Community-Library-Team/BG3-Compatibility-Framework/wiki/_new) in the realm of progressions and feats - it will be largely the same here.

The list of possible boolean keys are as follows:
* ApplySpellsFromTemplate
* ApplyTagsFromTemplate
* ApplyVisual
* ApplyVisualInCC
* BaseACOverride
* BlockLevelUp
* ChangeAi
* ChangeBodyType
* ChangeIcon
* ChangeRace
* DisableEquipmentSlots
* IgnoreCustomLooks
* KillEntityAtZeroHP
* MuteEquipmentSound
* OverrideSpeaker
* RemoveOldTags
* RemovePrevSpells
* RetainCanSeeThrough
* RetainCanShootThrough
* RetainCanWalkThrough
* RetainDisplayName
* UnarmedAbilityFromTemplate
* UseShapeshiftIdentity
* UseTemplateEquipmentSet
* WildShapeHotBar
