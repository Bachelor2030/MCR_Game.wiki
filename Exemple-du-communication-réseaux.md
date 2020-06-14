- Server opens and listens for connecting players
- Player1 opens the connexion to the server, server then waits for handshake
- Player1 -> Server: `{"type" : "Hello server", "playername" : "Caillou"}` // can add cards, image paths, etc...
- Server -> Player1: `{"type" : "Waiting for other player"}`
Player2 opens the connexion to the server, server then waits for handshake
- Player2 -> Server: `{"type" : "Hello server", "playername" : "Thanos"}`
- Server -> Player2: ```{
    "type":"init",
    "init":{
        "lines":5,
        "linelength":8,
        "enemyname":"Thanos",
        "turn":"Wait turn",
        "cards":[
            {
                "id":1,
                "name":"Pier",
                "type":"Creature",
                "cost":4,
                "card commands":[
                    "KnockOut"
                ],
                "creature":{
                    "name":"Pier",
                    "img":"link to the image",
                    "life":6,
                    "steps":3,
                    "attack":4
                }
            }
        ]
    }
}```
- Server -> Player1: ```{
  "type":"init",
  "init":{
    "lines":5,
    "linelength":8,
    "enemyname":"Caillou",
    "turn":"Your turn",
    "cards":[
      {
        "id":2,
        "name":"Sebas-chan",
        "type":"Creature",
        "cost":9,
        "card commands":[],
        "creature":{
          "name":"Sebas-chan",
          "img":"link to the image",
          "life":4,
          "steps":2,
          "attack":2
        }
      }
    ]
  }
}```
- Player2 listens for a server message
- Server listens for a Player1 message
- Player2 -> Server : ```{"type" : "play", "cardid" : 1}``` // no answer, how to detect?
- Player1 -> Server : ```{"type" : "play", "cardid" : 2}```
- Server -> Player1 : ```{"type" : "update", ... // to define more}```

## Gus
Communication player -> server:
{
    "type": <type of communication>
}

Communications :
    init game :
    {
        "type": "init",
        "init": [
                    "lines": <nb lines>,
                    "linelength": <length of a line>,
                    "ennemyname": <name of other player>,
                    "turn": <Wait turn/Your turn>,
                    "cards": [
                                "id": <id card>,
                                "name": <card name>,
                                "type": <card type>,
                                "cost": <card cost>,
                                "card commands": [<array of commands>]
                                "creature":[
                                                "name": <creature name>,
                                                "img": <creature picture>,
                                                "life": <health points>,
                                                "steps": <creature possible steps>,
                                                "attack": <attack points>
                                           ]
                             ]
                ]
    }

    update game :
    {
        "type": "update",
        "moves": [
                    "create": ["line": <line x>, "pos": <pos y>, "creature":[
                                                                                "name": <creature name>,
                                                                                "img": <creature picture>,
                                                                                "life": <health points>,
                                                                                "steps": <creature possible steps>,
                                                                                "attack": <attack points>
                                                                            ]],
                    "move": ["line": <line x>, "pos": <pos y>],
                    
                 ]
    }


## Commandes
Pour passer les commandes executées (ou a excecuter) nous les passerons sous la forme suivante :
``` 
{
  "type" : "Command",
  "name" : "<command name>"
  "player" : "<player name>",
  "position" : "<position (from/to)>"
}
```

Exemple : 
- Tuer une creature
``` 
{
  "type" : "Command",
  "name" : "Kill"
  "player" : "Caillou",
  "position" : {
    "line" : 1,
    "spot" : 3
  }
}
```
- Avancer une creature
``` 
{
  "type" : "Command",
  "name" : "Advance_creature"
  "player" : "Caillou",
  "positionFrom" : {
    "line" : 3,
    "spot" : 1
  },
  "positionTo" : {
    "line" : 3,
    "spot" : 3
  }
}
```
### Dans un fichier
Si plusieurs commandes sont passées dans un fichier, ce dernier aura la forme suivante :
```
{
  "content": [
    {
      "type": "Command",
      "name": "Advance_creature",
      "player": "Clarusso",
      "positionTo": {
        "line": 1,
        "spot": 1
      },
      "positionFrom": {
        "line": 1,
        "spot": 1
      }
    },
    {
      "type": "Command",
      "name": "Advance_creature",
      "player": "Clarusso",
      "positionTo": {
        "line": 1,
        "spot": 1
      },
      "positionFrom": {
        "line": 1,
        "spot": 1
      }
    },
    {
      "type": "Command",
      "name": "Knock_Out",
      "player": "Clarusso",
      "position": {
        "line": 1,
        "spot": 1
      }
    },
    {
      "type": "Command",
      "name": "Knock_Out",
      "player": "Clarusso",
      "position": {
        "line": 2,
        "spot": 2
      }
    },
    {
      "type": "Command",
      "name": "Create_creature",
      "player": "Clarusso",
      "cardID": 1,
      "position": {
        "line": 1,
        "spot": 1
      }
    },
    {
      "type": "Command",
      "name": "Create_creature",
      "player": "Clarusso",
      "cardID": 2,
      "position": {
        "line": 2,
        "spot": 2
      }
    }
  ]
}
```

### Exemple d'init pour deux joueurs 
```
{
  "init": {
    "enemyname": "Guillaume",
    "cards": [
      {
        "cost": 3,
        "name": "Spell Furnace",
        "id": 5,
        "type": "Spell",
        "commands": {
          "commands": [
            {
              "receptors": [ ],
              "name": "Hit",
              "attackpoints": 0,
              "type": "play"
            }
          ]
        }
      },
      {
        "cost": 9,
        "name": "Creature Sebas-chan",
        "id": 2,
        "type": "Creature",
        "commands": {
          "commands": [
            {
              "receptors": [
                {
                  "owner": "Guillaume",
                  "image": "src/main/resources/design/images/creatures/empty.jpg",
                  "cardid": 2,
                  "name": "Sebas-chan",
                  "lifepoints": 4,
                  "attackpoints": 2,
                  "type": "Creature",
                  "steps": 2
                }
              ],
              "name": "Create_creature",
              "type": "play"
            }
          ]
        }
      },
      {
        "cost": 9,
        "name": "Creature Sebas-chan",
        "id": 2,
        "type": "Creature",
        "commands": {
          "commands": [
            {
              "receptors": [
                {
                  "owner": "Guillaume",
                  "image": "src/main/resources/design/images/creatures/empty.jpg",
                  "cardid": 2,
                  "name": "Sebas-chan",
                  "lifepoints": 4,
                  "attackpoints": 2,
                  "type": "Creature",
                  "steps": 2
                }
              ],
              "name": "Create_creature",
              "type": "play"
            }
          ]
        }
      }
    ],
    "linelength": 10,
    "turn": "Your turn",
    "lines": 5
  },
  "type": "init"
}

```