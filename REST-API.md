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

**`POST /games/:id/join`**

Join a game with the specified ID. Respond with a 4 digit player ID.

Example:
```
1234
```

**`GET /games/:id/status/`**

Return a JSON object with the current status of the game.

...

**`POST /games/:id/select?id=:cid`**

Select the card to play this round. Return true.

```
true
```

**`POST /games/:id/winner?id=:pid`**

Select the winner of the round. Return true.

```
true
```
