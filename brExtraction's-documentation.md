# Introduction

A simple script that lets you create extraction points for FiveM <br>

This script is based on the ESX framework although it doesn't rely on it for much <br>
I might implement QBCore as a supported framework in the future <br>

Dependecies are as follow: 
- ESX
- ox_inventory
- ox_lib
- PolyZone

***

## Understand the configs

- **Config.Locale:** (`string`)
    - _The language of the script translation (you can create other files in locales folder)_

- **Config.timeToTeleport:** (`intager`)
    - _How much time it should takes to actually teleport the player after paying_

- **Config.maxDistanceToTeleport:** (`intager`)
    - _Max distance the player is allowed to get to (during Config.timeToTeleport) before failing the extraction_

- **Config.price:** (`array`)
    - **item:** (`string`)
        - _The id of the item that should be used as a payment_
    - **quantity:** (`intager`)
        - _The number of items that should be used as a payment_

- **Config.ignoreJob:** (`boolean`)
    - _If the script should ignore your job while deciding where to teleport the player_

- **Config.defaultHome:** (`array`) <br>
_Where the script should teleport you if ignoreJob is set to true_
    - **x:** (`number`)
        - _X coordinate for teleporting_
    - **y:** (`number`)
        - _Y coordinate for teleporting_
    - **z:** (`number`)
        - _Z coordinate for teleporting_
    - **heading:** (`number`)
        - _Heading for teleporting_

- **Config.homes:** (`array`) <br>
_Various "homes" for the different jobs that you set up_
    - **(`array`)**
        - **jobname:** (`string`)
            - _Name of the job corrisponding to the coordinates_
        - **x:** (`number`)
            - _X coordinate for teleporting_
        - **y:** (`number`)
            - _Y coordinate for teleporting_
        - **z:** (`number`)
            - _Z coordinate for teleporting_
        - **heading:** (`number`)
            - _Heading for teleporting_

- **Config.MinusOne:** (`boolean`)
    - _If the script should take in consideration that most of the ways to get coordinates while in game output head coords while the script needs feet coordinates to spawn ped_

- **Config.location:** (`array`) <br>
_Location at which peds and interact button should appear (to start the extraction)_
    - (`array`)
        - **name:** (`string`)
            - _Isn't used but needs to be different for each location_
        - **x:** (`number`)
            - _X coordinates to spawn ped and marker_
        - **y:** (`number`)
            - _Y coordinates to spawn ped and marker_
        - **z:** (`number`)
            - _Z coordinates to spawn ped and marker_
        - **heading:** (`number`)
            - _Heading for the ped to spawn_
        - **model:** (`string`)
            - _Ped model_ ([example](https://docs.fivem.net/docs/game-references/ped-models/))
        - **gender:** (`string`)
            - _Gender of the ped you are trying to spawn (male or female)_
        - **animDict:** (`string`)
            - _animDict for the emote you want the ped to use_
        - **animName:** (`string`)
            - _animName for the emote you want the ped to use_
        - **isRendered:** (`boolean`)
            - _If the ped should be visible_
        - **ped:** (`nil`)
            - **DON'T CHANGE IT**

- **Config.blip:** (`array`)
    - **enabled:** (`boolean`)
        - If blips in map should be enabled
    - **sprite:** (`intager`)
        - Which sprite should appear in map ([example](https://docs.fivem.net/docs/game-references/blips/#blips))
    - **colour:** (`intager`)
        - Which colour should the blips have ([example](https://docs.fivem.net/docs/game-references/blips/#blip-colors))
    - **display:** (`intager`)
        - Which display mode the blips should follow ([example](https://docs.fivem.net/natives/?_0x9029B2F3DA924928)) <br>
(shows on both / only minimap / only map / both but isn't clicable etc...)
    - **scale:** (`number`)
        - The dimension of the blip (defaults is 1, minimum is 0.1)

## An example of a working Config

```lua
Config = {}

Config.Locale = "it"

Config.timeToTeleport = 30
Config.maxDistanceToTeleport = 10
Config.price = {
    item = "crediti",
    quantity = 1
}

Config.ignoreJob = true
Config.defaultHome = { x = 1975.47, y = 3820.39, z = 33.44, heading = 138.89 }

Config.homes = {
    { jobname = "rac", x = -1627.51, y = -1035.73, z = 13.13, heading = 48.18 },
    { jobname = "noa", x = 481.63, y = -2962.02, z = 6.04, heading = 175.74 },
}

Config.MinusOne = true
Config.location = {

    { name = "subway", x = -851.94, y = -159.46, z = 19.95, heading = 300.00,
    model = "a_m_m_tramp_01", gender = "male", animDict = "random@drunk_driver_1",
    animName = "drunk_driver_stand_loop_dd1", isRendered = true, ped = nil },

    { name = "storage", x = 1137.52, y = -1337.47, z = 34.65, heading = 320.31,
    model = "a_m_m_tramp_01", gender = "male", animDict = "random@drunk_driver_1",
    animName = "drunk_driver_stand_loop_dd1", isRendered = true, ped = nil }
}

Config.blip = {
    enabled = true,
    sprite = 792,
    colour = 2,
    display = 5,
    scale = 0.7
}
```