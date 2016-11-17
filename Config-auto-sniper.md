Search for "DataSharingConfig" in the config.json file or DataSharingConfig in excel tab if you run bot with excel config

EnableSyncData = true 
AutoSnipe = true

like this
```
"DataSharingConfig": {
    "EnableSyncData": true,
    "AutoSnipe": true,
    "DataRecieverURL": "ws://necrosocket.herokuapp.com/socket.io/?EIO=3&transport=websocket"
  },
```
you can set autosnipe IV filter at snipeconfig session
```
 "SnipeConfig": {
    "UseSnipeLocationServer": false,
    "SnipeLocationServer": "localhost",
    "SnipeLocationServerPort": 16969,
    "GetSniperInfoFromPokezz": false,
    "GetOnlyVerifiedSniperInfoFromPokezz": false,
    "GetSniperInfoFromPokeSnipers": false,
    "GetSniperInfoFromPokeWatchers": false,
    "GetSniperInfoFromSkiplagged": false,
    "MinPokeballsToSnipe": 20,
    "MinPokeballsWhileSnipe": 0,
    "MinDelayBetweenSnipes": 60000,
    "SnipingScanOffset": 0.005,
    "SnipeAtPokestops": true,
    "SnipeIgnoreUnknownIv": false,
    "UseTransferIvForSnipe": false,
    "SnipePokemonNotInPokedex": false,
    "UseSnipeLimit": true,
    "SnipeRestSeconds": 600,
    "SnipeCountLimit": 39,
    "ActivateMSniper": false,
    "MinIVForAutoSnipe": 97 ===> new config here. don't make it too low because bot will snipe all the time and ball run out fast

  },
```
"MinIVForAutoSnipe": 97

You also able to overwrite this minIV by select per pokemon filter

in excel this will be in SnipePokemonFilter sheet. you can easily navigate from home sheet or from sheet navigator
```
 "SnipePokemonFilter": {
    "Lapras": {
      "EnableSnipe": false,
      "SnipeIV": 0,
      "Moves": []
    },
    "Dragonite": {
      "EnableSnipe": false, dont mind about this flag , added to support excel config
      "SnipeIV": 0,
      "Moves": []
    },
    "Dratini": {
      "EnableSnipe": false,
      "SnipeIV": 0,
      "Moves": []
    },
    "Snorlax": {
      "EnableSnipe": false,
      "SnipeIV": 0,
      "Moves": []
    }
  }
````

By default bot will snipe all pokemon IV>=97% and snolax, dragonite, lapras, dratini. However, auto snipe set to off by default to use it you have to turn it on as above.

Cheers. Happy hunting.
