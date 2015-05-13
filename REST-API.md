**`POST /games/create`**

Create a game, then respond with a the 4 digit game id.

Example:
```
7869
```

**`GET /games/`**

Respond with an array of 4 digit game ids.

Example:
```
[
    7869,
    1682,
    8369
]
```

**`POST /games/:id/join?name=:name`**

Join a game with the specified ID, pass a display name for the player in the query parameter `name`.  Respond with a 4 digit player ID.

Example:
```
1234
```

**`GET /games/:id/status?player=:pid`**

Get the current status of the game. Pass your player ID in the `player` query parameter. Return a JSON object with the current status of the game.

```
{
    "players": [
        { "id": 1234, "name": "Will",  "score": 1337, "chooser": true   },
        { "id": 9348, "name": "Brady", "score": 4,    "chooser": false  },
        { "id": 9348, "name": "Marko", "score": 10,   "chooser": false  },
    ],
    "cards": [
        3,
        10,
        4,
        97,
        16,
        34,
        9
    ]    
}
```

**`POST /games/:id/select?id=:cid&player=:pid`**

Select the card to play this round. Pass the card's id in the `id` query parameter, and your player ID in the `player` query parameter. Return true.

```
true
```

**`POST /games/:id/winner?id=:cid`**

Select the winner of the round, pass the winning card's id in the `id` query parameter. Return true.

```
true
```