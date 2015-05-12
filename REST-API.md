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

**`GET /games/:id/status/`**

Return a JSON object with the current status of the game.

*To be decided*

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
