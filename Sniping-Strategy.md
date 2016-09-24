# Automatic Snipe

You can set the bot to snipe rare pokemon that does not exist in your area. The bot will automatically get data from feeder sites like pokeZZ.com, PokeSnipers.com, etc. to snipe it for you.
```
  "SnipeConfig": {
    "UseSnipeLocationServer": true, <--- setting for on/off automatic sniping
    "SnipeLocationServer": "localhost",
    "SnipeLocationServerPort": 16969,
    "GetSniperInfoFromPokezz": true,            -|
    "GetOnlyVerifiedSniperInfoFromPokezz": true, |
    "GetSniperInfoFromPokeSnipers": true,        | < --- feeder sites 
    "GetSniperInfoFromPokeWatchers": true,       |
    "GetSniperInfoFromSkiplagged": true,        -|
    "MinPokeballsToSnipe": 20,
    "MinPokeballsWhileSnipe": 0,
    "MinDelayBetweenSnipes": 60000,
    "SnipingScanOffset": 0.005,
    "SnipeAtPokestops": false,
    "ActivateMSniper": false,
    "SnipeIgnoreUnknownIv": false,
    "UseTransferIvForSnipe": false,
    "SnipePokemonNotInPokedex": false,
    "UseSnipeLimit": true,
    "SnipeRestSeconds": 600,
    "SnipeCountLimit": 39
  },
```

# Manual Snipe

With [MSniper apps](https://msx752.github.io/MSniper/#configuration) you can manual snipe every pokemons that you seen on the feeder sites.

Necrobot2 have 2 official feeder sites:
* [MSniper.com](http://msniper.com/Home)
* [MyPogoSnipers.com](http://www.mypogosnipers.com/#)