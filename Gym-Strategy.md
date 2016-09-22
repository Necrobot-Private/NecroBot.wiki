# Deploy Pokemon
From ver. 0.9.8.7 and up, the ability to deploy a Pokemon at an open gym was added.<br>
Whenever there is a gym slot available, your Pokemon will be deployed automatically.

**Remember!**<br>
If you run _a brand new account_, and never choose a team, choose your team in the gym config.<br>
The default team color is Yellow.
```
"GymConfig": {
   "Enable": true,
   "MaxDistance": 1500.0,
   "DefaultTeam": "Yellow", <--- choose your team
   "MaxCPToDeploy": 1000,
   "MaxLevelToDeploy": 16,
   "VisitTimeout": 60,
   "UseRandomPokemon": false,
   "NumberOfTopPokemonToBeExcluded": 10
},
```

# Configuration Details

1)`GymConfig` `Enable` option controls whether or not gyms are visited.

Gyms and pokestops are both visited
```
"GymConfig": {
    "Enable": true
}
```

Only pokestops are visited
```
"GymConfig": {
    "Enable": false
}
```

2) `PrioritizeGymOverPokestop` controls whether or not gyms are prioritized over pokestops.  The default value is true.  

Visits all gyms first, then move on to pokestops
```
"GymConfig": {
    "Enable": true,
    "PrioritizeGymOverPokestop": true
}
```

Visits both pokestops and gyms, whichever one is closer
```
"GymConfig": {
    "Enable": true,
    "PrioritizeGymOverPokestop": false
}
```


# Gym Battle
.... in progess (under construction)
