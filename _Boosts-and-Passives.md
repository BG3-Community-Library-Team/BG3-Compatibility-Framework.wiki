## Boosts, PassivesAdded, and PassivedRemoved Compatibility

The Compatibility Framework contains an API Endpoint to insert Boosts and PassivesAdded/Removed, allowing further compatibility among mods that deal with Progressions.

## API Usage
Behind the scenes, these all work in the same way, so the same API call can be used for all of them, but for ease of use, I've added multiple endpoints that will call the same logic:

- `Api.InsertBoosts`
- `Api.InsertPassives`
- `Api.InsertPassivesForRemoval`

Your object will look like this:
```lua
MyBoostOrPassiveAddRemove = {
  modGuid = "Your Mod's UUID as defined in meta.lsx",
  TargetProgression = "The Progression ID you're aiming for",
  Type = "either Boosts, PassivesAdded, or PassivesRemoved",
  Strings = {
    "Boost(1, 2, blah)",
    "OtherBoost(1),
  }
}
```