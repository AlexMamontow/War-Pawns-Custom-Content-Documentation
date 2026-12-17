# Allied AI and 2 vs 2 scenarios

A custom singleplayer mission can include multiple AI players. Assign allies the same teamId but different playerId values. In this example the local USA player and a British AI fight two German AI players. This is still a singleplayer scenario, not an online multiplayer lobby. The current Ardennes map has four matching team start markers.

Replace the corresponding scenario root fields in the template (copy the fields below, not the enclosing object as a new scenario). Keep the map and graph. Adjust triggers, selectors and defeat conditions for the new teams. The officer for player 0 is the first initial unit; all other players receive their own officer. Recruitment is controlled per player.

```json
{
  "localPlayerId": 0,
  "playerOfficerUnitId": 0,
  "players": [
    {
      "playerId": 0,
      "teamId": 0,
      "nationId": "nation_usa",
      "controlType": "Human",
      "aiMode": "Regular",
      "officerUnitDataId": "unit_usa_officer",
      "officer": {
        "rank": "Captain"
      },
      "startingResources": 20,
      "startTile": {
        "x": -1,
        "y": -2,
        "z": 3
      },
      "unitsSpawnArea": [
        {
          "x": 0,
          "y": -3,
          "z": 3
        }
      ]
    },
    {
      "playerId": 1,
      "teamId": 0,
      "nationId": "nation_britain",
      "controlType": "AI",
      "aiMode": "Regular",
      "officerUnitDataId": "unit_uk_officer",
      "officer": {
        "rank": "Captain"
      },
      "startingResources": 20,
      "startTile": {
        "x": -4,
        "y": -6,
        "z": 10
      },
      "unitsSpawnArea": [
        {
          "x": -4,
          "y": -7,
          "z": 11
        }
      ]
    },
    {
      "playerId": 2,
      "teamId": 1,
      "nationId": "nation_germany",
      "controlType": "AI",
      "aiMode": "Regular",
      "officerUnitDataId": "unit_ger_officer",
      "officer": {
        "rank": "Captain"
      },
      "startingResources": 20,
      "startTile": {
        "x": 10,
        "y": -14,
        "z": 4
      },
      "unitsSpawnArea": [
        {
          "x": 9,
          "y": -13,
          "z": 4
        }
      ]
    },
    {
      "playerId": 3,
      "teamId": 1,
      "nationId": "nation_germany",
      "controlType": "AI",
      "aiMode": "Regular",
      "officerUnitDataId": "unit_ger_officer",
      "officer": {
        "rank": "Captain"
      },
      "startingResources": 20,
      "startTile": {
        "x": 7,
        "y": -18,
        "z": 11
      },
      "unitsSpawnArea": [
        {
          "x": 7,
          "y": -17,
          "z": 10
        }
      ]
    }
  ],
  "initialUnits": [
    {
      "ownerPlayerId": 0,
      "unitDataId": "unit_usa_officer",
      "position": {
        "x": -1,
        "y": -2,
        "z": 3
      },
      "experience": 0,
      "personnel": 1
    },
    {
      "ownerPlayerId": 1,
      "unitDataId": "unit_uk_officer",
      "position": {
        "x": -4,
        "y": -6,
        "z": 10
      },
      "experience": 0,
      "personnel": 1
    },
    {
      "ownerPlayerId": 2,
      "unitDataId": "unit_ger_officer",
      "position": {
        "x": 10,
        "y": -14,
        "z": 4
      },
      "experience": 0,
      "personnel": 1
    },
    {
      "ownerPlayerId": 3,
      "unitDataId": "unit_ger_officer",
      "position": {
        "x": 7,
        "y": -18,
        "z": 11
      },
      "experience": 0,
      "personnel": 1
    }
  ],
  "initialZones": [
    {
      "ownerTeamId": 0,
      "position": {
        "x": -1,
        "y": -2,
        "z": 3
      }
    },
    {
      "ownerTeamId": 0,
      "position": {
        "x": 0,
        "y": -3,
        "z": 3
      }
    },
    {
      "ownerTeamId": 0,
      "position": {
        "x": -4,
        "y": -6,
        "z": 10
      }
    },
    {
      "ownerTeamId": 0,
      "position": {
        "x": -4,
        "y": -7,
        "z": 11
      }
    },
    {
      "ownerTeamId": 1,
      "position": {
        "x": 10,
        "y": -14,
        "z": 4
      }
    },
    {
      "ownerTeamId": 1,
      "position": {
        "x": 9,
        "y": -13,
        "z": 4
      }
    },
    {
      "ownerTeamId": 1,
      "position": {
        "x": 7,
        "y": -18,
        "z": 11
      }
    },
    {
      "ownerTeamId": 1,
      "position": {
        "x": 7,
        "y": -17,
        "z": 10
      }
    }
  ],
  "initialRecruitableUnitsOverride": [
    {
      "playerId": 0,
      "allowAll": false,
      "availableUnitDataIds": [
        "unit_usa_riflemen",
        "unit_usa_m4_sherman"
      ]
    },
    {
      "playerId": 1,
      "allowAll": false,
      "availableUnitDataIds": [
        "unit_uk_infantry",
        "unit_uk_crusader"
      ]
    },
    {
      "playerId": 2,
      "allowAll": false,
      "availableUnitDataIds": [
        "unit_ger_riflemen",
        "unit_ger_panzer_3"
      ]
    },
    {
      "playerId": 3,
      "allowAll": false,
      "availableUnitDataIds": [
        "unit_ger_riflemen",
        "unit_ger_panzer_3"
      ]
    }
  ]
}
```

For enemy defeat use NoUnitsMatch with teamIds [1]; to defeat one specific opponent use ownerPlayerIds. Use TurnStarted + CurrentPlayerIs to time a reinforcement to the AI owner’s own turn, and update_players to change its AI mode.
