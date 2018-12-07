If you've ever played Zork or similar games, I'd like to recreate that style of game, but on a slightly larger scale.  Most likely single player, but multi-player is not out of the realm of possibility.

Features:
* Unique and interesting guilds/classes
* Skills and spells
* Combat
* Quests
* Exploration
* Massive map made possible by dynamically generated "wilderness" area
* Open world

## Final Team Members

1. Connor Hewitt
2. Jared Haviland
3. Isaak Sampson
4. Robert Hanna
5. Kwan Ko
6. Tyler Brady

[Org Chart](https://drive.google.com/file/d/1lda1EmXGbF36pMEBxntLuk0UTXZYWEha/view?usp=sharing)

[Requirements](https://docs.google.com/document/d/1FOJWcHsz4n524v52sJhF0wTRvPJwIF_gAUpEgS_n5o4/edit?usp=sharing)

[PERT Chart](https://drive.google.com/file/d/1ABXm24bkfqXz2AJxWk0_hhOQHfxNoXj0/view?usp=sharing)

[Gantt Chart](https://docs.google.com/spreadsheets/d/1_4hbsbpHOz0A3jXsBzUNZYKFzhLNUKvOwBHZfEHR-bI/edit?usp=sharing)

[Test Plan](https://docs.google.com/document/d/1Ugw99vt6Jj-VCSytBzUi-RG6bFcVOYppvrrNbsMP2TY/edit?usp=sharing)

### Status Reports
[Status Report 1](https://docs.google.com/spreadsheets/d/17Ho2KzeoiDbTIbAfbFkEc--Mb7Qy5LHNpnHYD7mOvY8/edit?usp=sharing)

[Status Report 2](https://docs.google.com/spreadsheets/d/1CCZZ6Lieid4vBXNRZ65lYpLr7MSMkWF66VOsEPLse7c/edit?usp=sharing)

[Status Report 3](https://docs.google.com/spreadsheets/d/15tJn4LUkT45PbKAMalQPoJytFy2DhOCQQrmSAwhOMH0/edit?usp=sharing)

[Status Report 4](https://docs.google.com/spreadsheets/d/1O6pRQ5mZtKWzVirz7cyYx17FJV7ZEoJ2jpKbjeZWbnA/edit?usp=sharing)

[Status Report 5](https://docs.google.com/spreadsheets/d/1yJWigc8hC04iM6ULO9d79KtCnpwisSpl81HeNFYnY9Q/edit?usp=sharing)

[Status Report 6](https://docs.google.com/spreadsheets/d/1g5Crx9k7jOH4XFJpl0KvToLDQGgdXp6s8Two9a7h3VY/edit?usp=sharing)

[Status Report 7](https://docs.google.com/spreadsheets/d/1kUhGZPObyqe0t83QVL7nJs4aEfjcUmx5jqzWAgAOOPY/edit?usp=sharing)

[Status Report 8](https://docs.google.com/spreadsheets/d/1qvlXyRYAs9OOh3zvebQR6RfAvQP00tV-Mh1yHDEMq5U/edit?usp=sharing)

[Status Report 9](https://docs.google.com/spreadsheets/d/1SOWrDzMJJZRbYPkiLR5Yat-Y329F5JwmUuFaHoQ9_V4/edit?usp=sharing)

[Status Report 10](https://docs.google.com/spreadsheets/d/1MKcXM_xS6tvIxoU-APiBMu5fyAGt8U1MTEkfNO2r1Pk/edit?usp=sharing)
## Architecture

[Project Architecture Document](https://docs.google.com/document/d/1ZVFXtLmg0xzgGk5aOTbLhapYF-uWJQfu32XsnI015iQ/edit?usp=sharing)

```
Example Map.json

{
  "startAreaId": "candle_room",
  "endAreaId": "dusty_cave",
  "connectionList": [
    {
      "areaId": "candle_room",
      "traversables": [
        {
          "toAreaId": "lonely_hideout",
          "traversableName": "Wooden Door",
          "description": "An old wooden door",
          "traversableActionString": "You open the door and go through.",
          "inRoomDescription": "You can see a Wooden Door.",
          "requiredItemIds": []
        }
      ]
    },
    {
      "areaId": "lonely_hideout",
      "traversables": [
        {
          "toAreaId": "candle_room",
          "traversableName": "Wooden Door",
          "description": "A shiny metal door",
          "traversableActionString": "The handle of the door is ice cold. You pull it open and go through.",
          "inRoomDescription": "You see a Wooden Door leading to a room with a candle.",
          "requiredItemIds": []
        },
        {
          "toAreaId": "dusty_cave",
          "traversableName": "Ladder",
          "description": "A wooden ladder",
          "traversableActionString": "The ladder creaks as you begin to ascend. You pull yourself up and come through a Hatch.",
          "inRoomDescription": "There is an old wooden Ladder that seems to go up forever.",
          "requiredItemIds": ["hidden_key"]
        }
      ]
    },
    {
      "areaId": "dusty_cave",
      "traversables": [
        {
          "toAreaId": "lonely_hideout",
          "traversableName": "Hatch",
          "description": "A hatch in the ground",
          "traversableActionString": "You pull the hatch open and jump down.",
          "inRoomDescription": "There is a Hatch on the ground with a wooden Ladder leading down to The Lonely Hideout.",
          "requiredItemIds": ["hidden_key"]
        }
      ]
    }
  ]
}
```

```
Example Areas.json

{
  "areas":
  [
    {
    "id": "candle_room",
    "name": "The Candle Room",
    "description": "The room is very plain and mostly empty.",
    "itemIds": [
      "candle_stick"
    ]
    },
    {
    "id": "lonely_hideout",
    "name": "The Lonely Hideout",
    "description": "The room smells like popcorn, but you only see a table without a microwave.. How concerning.",
    "itemIds": [
      "bedroll",
      "hidden_key"
    ]
    },
    {
    "id": "dusty_cave",
    "name": "The Dusty Cave",
    "description": "The cave is dark, wet, and cold. You smell trees and fresh air just around the corner...",
    "itemIds": []
    }
  ]
}
```

```
Example Items.json

{
  "items": [
    {
      "id": "candle_stick",
      "name": "Candle",
      "description": "just an ordinary candle stick",
      "pickupable": true,
      "inRoomDescription": "There is a candle stick lying on the ground. It seems to have a slight glow although it is not lit.",
      "actionTriggers": [
        "candle"
      ]
    },
    {
      "id": "bedroll",
      "name": "Bedroll",
      "description": "You look inside the bed and find a mysterious key...",
      "pickupable": false,
      "inRoomDescription": "Although covered in dirt, you notice an empty bedroll at your feet.",
      "actionTriggers": [
        "bed",
        "bedroll"
      ]
    },
    {
      "id": "hidden_key",
      "name": "Strange Key",
      "description": "The key is in the shape of a pumpkin ...",
      "pickupable": true,
      "inRoomDescription": "On the table you see an odd looking key.",
      "actionTriggers": [
        "key"
      ]
    }
  ]
}
```