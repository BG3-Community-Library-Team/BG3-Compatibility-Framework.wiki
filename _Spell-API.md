## Config
```json
{
  "FileVersion": 1,
  "Spells": [
    {
      "ID": "Container Spell ID",
      "Action": "Insert",
      "ContainerSpells": [
        "Spell to add",
        "Another Spell to Add"
      ]
    },
    {
      "ID": "Shout_DisguiseSelf",
      "Action": "Remove",
      "ContainerSpells": [
        "Spell to Remove",
        "Another Spell to Remove",
        "etc"
      ]
    }
  ],
}
```

## API

The Compatibility Framework contains an API Endpoint to insert and remove Spells into containers.

### Adding/Removing Strings
`Api.InsertSpellStrings`
`Api.RemoveSpellStrings`


Your object will look like this:
```lua
MyBString = {
  payload = {
    modGuid = "Your Mod's UUID as defined in meta.lsx",
    Target = "The Spell ID you wish to insert into",
    Type = "ContainerSpells",
    SubSpells= {
      "A Spell ID",
      "Another Spell ID",
    }
  }
}
```