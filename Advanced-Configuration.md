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

Valid action types are: `ADD_STATUS_MEMBER`, `REMOVE_MONEY`, `REMOVE_ITEMS`, `KILL`, `BREAK_WAGON`, and `SHOW_SCREEN`.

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
    "hasRiver": true,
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
    "hasRiver": true,                  // If a river can be crossed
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
Screen json files allow the addition, deletion, and modification of screens. There are multiple types of screens that can be modified:

### Hunting Game Screen
The hunting game screen json, located at `screens/huntingGameScreens.json`, provides a way to edit the hunting minigame, as well as add more "stages" to the minigame. The format of this json is as follows:
```json
[
  {
    "id": "hunting",
    "animals": [
      {
        "animalId": "buffalo",
        "movementSpeedRange": {
          "min": 3,
          "max": 8
        },
        "drop": {
          "rolls": 1,
          "entries": [
            {
              "returnType": "item",
              "identifier": "item.meat",
              "weight": 1.0,
              "count": {
                "min": 0,
                "max": 4
              }
            },
            {
              "returnType": "item",
              "identifier": "item.moldyMeat",
              "weight": 0.3,
              "count": {
                "min": 0,
                "max": 1
              }
            }
          ]
        },
        "health": 3,
        "score": 500,
        "maxCount": 2,
        "size": 0.12
      },
      {
        "animalId": "deer",
        "movementSpeedRange": {
          "min": 8,
          "max": 16
        },
        "drop": {
          "rolls": 1,
          "entries": [
            {
              "returnType": "item",
              "identifier": "item.meat",
              "weight": 1.0,
              "count": {
                "min": 1,
                "max": 3
              }
            },
            {
              "returnType": "item",
              "identifier": "item.moldyMeat",
              "weight": 0.3,
              "count": {
                "min": 0,
                "max": 1
              }
            }
          ]
        },
        "health": 1,
        "score": 100,
        "maxCount": 5,
        "size": 0.05
      }
    ]
  }, 
   // Add more "stages"
]
```
The `id` is the screen id that will be referenced in other files as well as by the game. It should be unique.
The `animals` are the game that will be hunted by the user.
Each animal has a `health` which is the number of times it has to be shot before dying.
Each animal also has a `size` which is a constant the describes how large the animal is. The actual size varies depending on the window size. 

#### Loot tables
Each animal has a `drop` loot table. Inside of this there are `entries`. These are the items that can drop and their chance of dropping as well as quantity range. `returnType` should be set to `item` and the `identifier` should be set to the item id that will drop. `weight` is the value of the entry compared to others. A higher weight means it is more likely to be chosen. `count` specifies the number of items that can drop, with a range from `min` to `max`.

### Landmark Screen
The landmark screens file, located at `screens/landmarkScreens.json`, provides a list of every landmark and the data associated with that landmark. An example file can look like this:
```json
[
  {
    "id": "fortKearney",
    "imagePath": "fortKearney",
    "translationKey": "basicScreen.fortKearney",
    "learnMoreUrl": "https://www.nps.gov/places/000/fort-kearny-state-historical-park.htm"
  },
  {
    "id": "confluencePoint",
    "imagePath": "confluencePoint",
    "translationKey": "basicScreen.confluencePoint"
  },
   // Add more landmarks
]
```
Each entry has an `id`, which is a unique string that other files and the game uses to identify the screen.
There is also an `imagePath`, which specifies the name of the image file that should be displayed.
Additionally, the `translationKey` provides the translation key that can be found in the translation files. This is the translation for the body of the screen.
Lastly, and optionally, is the `learnMoreUrl`. This points to a website where the user can go to learn more about a landmark in their browser.

### Peril Screen
The peril screens are the most basic screen that show a peril/event that has occurred on the trail. The file is located at `screens/perilScreens.json` and is formatted as such:
```json
[
  {
    "id": "lakotaProvoked",
    "imagePath": "",
    "translationKey": "basicScreen.lakotaProvoked"
  },
  {
    "id": "bear",
    "imagePath": "",
    "translationKey": "basicScreen.bear"
  },
   // Add more
]
```
The `id` provides a unique string that the game and other files use to identify the screen.
The `imagePath` is used to display an image; however is unused in this type of screen, so it should be kept as `""` .
The `translationKey` is the key found in the translation files that should be used to translate the body of the screen.

### Shop Screen
Shop screens create shops and their associated screens. The shop data file can be found at `screens/shopScreens.json`. The file is formatted like this:
```json
[
  {
    "id": "ashHollowShop",
    "items": [
      {
        "itemId": "item.curedMeat",
        "itemType": "food",
        "price": 0.07
      },
      {
        "itemId": "item.wagonWheel",
        "itemType": "wagonParts",
        "price": 0.50
      },
       // Add more items
    ]
  },
   // Add more shops
]
```
The `id` is a unique string that the game and other files use to identify the shop.
Every shop has `items`, which are a list of all items that the shop sells.

#### Shop Items
Every shop item has an `itemId` which is the unique id that represents the item being sold. It can be found in `items.json`.
The item also has an `itemType` which is the category that the item falls in. This can also be found in `items.json`.
Lastly, the `price` describes how much one of the item should cost at the store.

### Trading Screen
The two types of trading screens are only modifiable. They determine which items are allowed to be traded for. The file is located at `screens/tradingScreens.json`. It is formatted as such:
```json
[
  {
    "id": "nativeAmericanTradingScreen",
    "translationKey": "tradingScreen.nativeAmerican",
    "imagePath": "nativeAmericanTrading",
    "possibleItems": [
      {
        "id": "item.bread",
        "chance": 0.3,
        "barterValue": 0.2
      },
      {
        "id": "item.corn",
        "chance": 0.3,
        "barterValue": 0.1
      },
      {
        "id": "item.axe",
        "chance": 0.4,
        "barterValue": 10
      }
    ]
  },
  {
    "id": "pioneerTradingScreen",
    "translationKey": "tradingScreen.pioneer",
    "imagePath": "pioneerTrading",
    "possibleItems": [
      {
        "id": "item.oldKentuckyRifle",
        "chance": 1.0,
        "barterValue": 20
      }
    ]
  }
]
```
The `id` should not be modified.
The `translationKey`'s value can be modified in the translation files and shouldn't be touched here.
The `imagePath` can be changed to a different image name.
The `possibleItems` declares what items the trader is offering to trade for.

#### Trading Items
Each trading item has an `id`, which is the unique string that describes the item. They can be found in `items.json`.
Each item has a `chance`, which is the chance of a successful trade, given the `barterValue` is met.
Lastly, each item has a `barterValue` for which the sum of the bartered items should be equal to or greater than this value for better odds of a successful trade. 

## Statuses
This file contains the generic types of statuses: `sickness`, `injury`, `pregnancy`, and `exhaustion`. Generally this file, located at `statuses.json` shouldn't be modified; however, certain variables can be modified carefully. The file is laid out like this:
```json
[
  {
    "name": "sickness",
    "obtainedTranslationKey": "status.sickness.obtained",
    "healable": true,
    "level": 0,
    "maxLevel": 5,
    "baseChance": 0.1
  },
  {
    "name": "injury",
    "obtainedTranslationKey": "status.injury.obtained",
    "healable": true,
    "level": 1,
    "maxLevel": 5,
    "baseChance": 0.1
  },
  {
    "name": "pregnancy",
    "obtainedTranslationKey": "status.pregnancy.obtained",
    "healable": false,
    "level": 1,
    "maxLevel": 9,
    "baseChance": 0.1
  },
  {
    "name": "exhaustion",
    "obtainedTranslationKey": "status.exhaustion.obtained",
    "healable": false,
    "level": 1,
    "maxLevel": 5,
    "baseChance": 0.1
  }
]
```
The `name`, `level` and `obtainedTranslationKey` should not be modified. If you want to change the translation, then do so in the translation file.
`healable` allows the status to be removed when resting 
`maxLevel` is the maximum value a status can be until the member who has the status dies.
`baseChance` is the chance that the status is incremented/obtained when an event fires.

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