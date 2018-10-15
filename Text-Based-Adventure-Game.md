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
### Status Reports
[Status Report 1](https://docs.google.com/spreadsheets/d/17Ho2KzeoiDbTIbAfbFkEc--Mb7Qy5LHNpnHYD7mOvY8/edit?usp=sharing)

[Status Report 2](https://docs.google.com/spreadsheets/d/1CCZZ6Lieid4vBXNRZ65lYpLr7MSMkWF66VOsEPLse7c/edit?usp=sharing)

[Status Report 3](https://docs.google.com/spreadsheets/d/15tJn4LUkT45PbKAMalQPoJytFy2DhOCQQrmSAwhOMH0/edit?usp=sharing)

## Architecture

```
Map.json

{
  "start": "candle_room",
  "end": "dusty_cave",
  "connections": [
    {
      "areaId": "candle_room",
      "connects": [
        {
          "toAreaId": "lonely_hideout",
          "traversableName": "Wooden Door",
          "description": "An old wooden door",
          "requiredItemIds": []
        }
      ]
    },
    {
      "areaId": "lonely_hideout",
      "connects": [
        {
          "toAreaId": "candle_room",
          "traversableName": "Metal Door",
          "description": "A shiny metal door",
          "requiredItemIds": []
        },
        {
          "toAreaId": "dusty_cave",
          "traversableName": "Ladder",
          "description": "A wooden ladder",
          "requiredItemIds": ["hidden_key"]
        }
      ]
    },
    {
      "areaId": "dusty_cave",
      "connects": [
        {
          "toAreaId": "lonely_hideout",
          "traversableName": "Hatch",
          "description": "A hatch in the ground",
          "requiredItemIds": ["hidden_key"]
        }
      ]
    }
  ]
}
```
