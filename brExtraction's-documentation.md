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
    - The language of the script translation (you can create other files in locales folder)

- **Config.timeToTeleport:** (`integer`)
    - How much time it should takes to actually teleport the player after paying

- **Config.maxDistanceToTeleport:** (`integer`)
    - Max distance the player is allowed to get to (during Config.timeToTeleport) before failing the extraction

- **Config.price:** (`array`)
    - **item:** (`string`)
        - The id of the item that should be used as a payment
    - **quantity:** (`integer`)
        - The number of items that should be used as a payment

- **Config.ignoreJob:** (`boolean`)
    - If the script should ignore your job while deciding where to teleport the player

- **Config.defaultHome:** (`array`) <br>
Where the script should teleport you if ignoreJob is set to true
    - **x:** (`float`)
        - X coordinate for teleporting
    - **y:** (`float`)
        - Y coordinate for teleporting
    - **z:** (`float`)
        - Z coordinate for teleporting
    - **heading:** (`float`)
        - Heading for teleporting

- **Config.homes:** (`array`) <br>
Various "homes" for the different jobs that you set up
    - **(`array`)**
        - **jobname:** (`string`)
            - Name of the job corrisponding to the coordinates
        - **x:** (`float`)
            - X coordinate for teleporting
        - **y:** (`float`)
            - Y coordinate for teleporting
        - **z:** (`float`)
            - Z coordinate for teleporting
        - **heading:** (`float`)
            - Heading for teleporting

- **Config.MinusOne:** (`boolean`)
    - If the script should take in consideration that most of the ways to get coordinates while in game output head coords while the script needs feet coordinates to spawn ped

- **Config.location:** (`array`) <br>
Location at which peds and interact button should appear (to start the extraction)
    - (`array`)
        - **name:** (`string`)
            - Isn't used but needs to be different for each location
        - **x:** (`float`)
            - X coordinates to spawn ped and marker
        - **y:** (`float`)
            - Y coordinates to spawn ped and marker
        - **z:** (`float`)
            - Z coordinates to spawn ped and marker
        - **heading:** (`float`)
            - Heading for the ped to spawn
        - **model:** (`string`)
            - Ped model ([example](https://docs.fivem.net/docs/game-references/ped-models/))
        - **gender:** (`string`)
            - Gender of the ped you are trying to spawn (male or female)
        - **animDict:** (`string`)
            - animDict for the emote you want the ped to use
        - **animName:** (`string`)
            - animName for the emote you want the ped to use
        - **isRendered:** (`boolean`)
            - If the ped should be visible
        - **ped:** (`nil`)
            - **DON'T CHANGE IT**

- **Config.blip:** (`array`)
    - **enabled:** (`boolean`)
        - If blips in map should be enabled
    - **sprite:** (`integer`)
        - Which sprite should appear in map ([example](https://docs.fivem.net/docs/game-references/blips/#blips))
    - **colour:** (`integer`)
        - Which colour should the blips have ([example](https://docs.fivem.net/docs/game-references/blips/#blip-colors))
    - **display:** (`integer`)
        - Which display mode the blips should follow ([example](https://docs.fivem.net/natives/?_0x9029B2F3DA924928)) <br>
(shows on both / only minimap / only map / both but isn't clicable etc...)
    - **scale:** (`float`)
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
    { jobname = "police", x = 451.34, y = -923.19, z = 28.46, heading = 179.38 },
    { jobname = "ems", x = 212.06, y = 564.632, z = 43.87, heading = 255.58 },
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