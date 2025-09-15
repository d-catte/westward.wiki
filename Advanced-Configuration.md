# This is a guide for modifying Westward's config files
Westward is almost completely data-driven, meaning that many aspects of the game can be tweaked using only text files; no programming experience required! All changes will be applied when restarting the game.
As of right now, the following can be modified using data files:
- Assets (Replace textures)
- Events
- Items
- Landmarks
- Roles
- Screen Data
- Sound Effects / Music (Replace audio)
- Statuses
- Translations (Edit, Add, and Remove)

## Locating Data Files
Data files are located in the `gameData` folder that will be created once the game is ran for the first time in the working directory. Inside this folder there will be all of the data files.

## Assets and Audio
To replace an already existing asset or audio file, simply remove the original file and place in your new file, then rename the new file to the original file's name. Assets are located in the `asset` folder and audio is located in the `audio` and `sfx` folders.

**Note**: Ensure that replaced assets have the same resolution, aspect ratio, and file format as the original. This will prevent image stretching.

## Events
Events can be added, removed, or editing using the `events.json` file. The file should look like this:
```json
[
  {
    "name": "Scurvy",
    "screenId": "scurvy",
    "chance": 0.05,
    "action": {
      "amount": {
        "min": 2,
        "max": 2,
        "normal": false
      },
      "type": "sickness",
      "action": "ADD_STATUS_MEMBER"
    }
  },
  {
    "name": "Dysentery",
    "screenId": "dysentery",
    "chance": 0.05,
    "action": {
      "amount": {
        "min": 4,
        "max": 4,
        "normal": false
      },
      "type": "sickness",
      "action": "ADD_STATUS_MEMBER"
    }
  }
]
```
To add an event, add a new entry to the json file at the end of the file:
```json
[
  {
    "name": "Scurvy",
    "screenId": "scurvy",
    "chance": 0.05,
    "action": {
      "amount": {
        "min": 2,
        "max": 2,
        "normal": false
      },
      "type": "sickness",
      "action": "ADD_STATUS_MEMBER"
    }
  },
  {
    "name": "Dysentery",
    "screenId": "dysentery",
    "chance": 0.05,
    "action": {
      "amount": {
        "min": 4,
        "max": 4,
        "normal": false
      },
      "type": "sickness",
      "action": "ADD_STATUS_MEMBER"
    }
  },                                 // Add this comma
  {
    "name": "New",                   // Set the name of the event
    "screenId": "new",               // Set the id of the screen that should appear
    "chance": 0.1,                   // The chance of the event occuring
    "action": {                      // The action to invoke when the event occurs
      "amount": {                    // Creates a randomizer
        "min": 1,
        "max": 5,
        "normal": false              // If the randomness should follow a normal distribution
      },
      "type": "injury",              // The type of event. Event types shown below
      "action": "KILL"               // The action type. Action types shown below
    }
  }
]
```

Valid event types are: `sickness`, `injury`, `pregnancy`, or it can be left blank (don't type the line).

Valid action types are: `ADD_STATUS_MEMBER`, `REMOVE_MONEY`, `REMOVE_ITEMS`, `KILL`, and `SHOW_SCREEN`.

### Amounts
Amounts create a loot pool that the game selects a value from. They consist of the following parts:
1. Min: The minimum value (inclusive) that can be selected
2. Max: The maximum value (inclusive) that can be selected
3. Normal: If the randomizer should follow a normal distribution
4. Mean (if Normal): The mean of the normal distribution
5. Standard Deviation (if Normal): The standard deviation of the normal distribution

### Constraints
Constraints exist of the following parts:
1. Argument: The type of object that is going to be compared
2. Compare Operator: The compare operation that is going to occur between the member's value and the given value
3. Values: Can either be a `stringValue` or an `intValue`

Valid constraint arguments are: `money`, `itemCount`, `clothesCount`, `status`, `gender`, `temp`, `currentDay`, `currentMile`, `role`, `memberCount`, and `foodCount`.

Valid constraint compare operators are: `!:` (not), `==` (equals), `>`, and `<`.

To remove an event, remove its entry from the json file. If it is the last event, ensure the preceding event's end comma is removed.

To modify an event's data, modify the value(s) that you wish to change then save the file. 

## Items
Items can be added, removed, or modified by editing the `items.json` file. The file should look similar to this:
```json
[
  {
    "id": "item.moldyMeat",
    "count": 0,
    "type": "food",
    "barterValue": 1.0,
    "statusApplied": "sickness"
  },
  {
    "id": "item.meat",
    "count": 0,
    "type": "food",
    "barterValue": 1.0
  }
]
```

To add and item, simply add another entry into the json file like the following:
```json
[
  {
    "id": "item.moldyMeat",
    "count": 0,
    "type": "food",
    "barterValue": 1.0,
    "statusApplied": "sickness"
  },
  {
    "id": "item.meat",
    "count": 0,
    "type": "food",
    "barterValue": 1.0
  },                            // Add this comma
  {
    "id": "item.new",           // Set a unique id starting with "item."
    "count": 0,                 // Leave count to 0
    "type": "food",             // Set the type of item. Types are listed below
    "barterValue": 1.0,         // Add the barter value when trading
    "statusApplied": "sickness" // Add optional attributes
  }
]
```
Valid item types are: `food`, `medicine`, `wagonParts`, `supplies`, `foodIngredient`, `weapon`, `ammo`, and `tool`

To remove an item, remove its entry from the json file. Be sure to remove the ending comma of the previous entry if removing the last entry of the json file.

To modify an existing item, edit the values inside of its entry and save the file.

## Landmarks
Landmarks can be added, removed, and editing in the `landmarks.json` file. The file should be structed in the following format:
```json
[
  {
    "name": "Fort Kearney",
    "screenId": "fortKearney",
    "spritePath": "fortLaramieSprite",
    "shopScreenId": "fortKearneyShop",
    "mile": 0
  },
  {
    "name": "Confluence Point",
    "screenId": "confluencePoint",
    "spritePath": "confluenceSprite",
    "mile": 94
  }
]
```
To add a landmark, add a new entry to the bottom of the json file:
```json
[
  {
    "name": "Fort Kearney",
    "screenId": "fortKearney",
    "spritePath": "fortLaramieSprite",
    "shopScreenId": "fortKearneyShop",
    "mile": 0
  },
  {
    "name": "Confluence Point",
    "screenId": "confluencePoint",
    "spritePath": "confluenceSprite",
    "mile": 94
  },                                   // Add comma
  {
    "name": "New Landmark",            // Landmark name
    "screenId": "new",                 // Landmark screen id
    "spritePath": "new",               // The asset name
    "mile": 104                        // Mile marker
  }
]
```
To remove a landmark, remove its entry in the json file. If it is the last entry in the file, remember to remove the ending comma in the preceding entry.

To modify a landmark's data, modify the value(s) and save the file.

## Roles
Roles can be added, removed, and editing in the `roles.json` file. It should be similarly formatted as such:
```json
[
  {
    "id": "role.guide"
  },
  {
    "id": "role.banker",
    "preferredGender": "MALE",
    "bonusMoney": 100
  }
]
```
To add a role, append your new role at the end of the file:
```json
[
  {
    "id": "role.guide"
  },
  {
    "id": "role.banker",
    "preferredGender": "MALE",
    "bonusMoney": 100
  },                           // Add the comma
  {
    "id": "role.banker",       // Id starting with 'role.'
    "preferredGender": "MALE", // (Optional) Exclusive to a gender
    "bonusMoney": 100          // Additional attributes. Listed below
  }
]
```
Valid additional attributes are: `bonusMoney` (int), bonusHealth` (int), `bonusPoints` (int), and `canHealPlayers` (bool). Attributes can be stacked.

To remove a role, remove its entry in the json file. If it is the last entry in the file, remember to remove the ending comma in the preceding entry.

To edit a role's data, modify the value(s) and save the file.

## Screens and Screen Data
**Screen and Screen Data documentation coming soon**

## Statuses
**Status documentation coming soon**

## Translations
Translations provide an easy way to have the game appear in different languages. English, Spanish (ES), and French are supported by default, but more can be added by adding a new file in the `lang` folder. Simple name the file the abbreviated language name (Ex: English -> en) and make it a json file. The file structure should be as follows:
```json
{
  "translation.1": "Translation 1",
  "translation.2": "Translation 2"
}
```
A complete list of all translations can be found in the `lang/en.json` file. Simply just copy the entire json into your new language file and translation each line. Do **NOT** change the keys (the first text on each line). If you have created 100% complete translation and would like to donate your work to this project, please create an issue and upload your lang.json file. 

Existing translations can also be changed. Just edit the line that has the key you want to change. Restart the game to see the changes occur.