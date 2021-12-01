# Services
## Session Service
- resetSession(): void
- getCurrentSession(): SessionModel

## Player Service
- getAll(): PlayerModel[]
- getById(id: string): PlayerModel
- createPlayer(model: CreatePlayerModel): PlayerModel
- updatePlayer(id: string, model: PlayerModel): PlayerModel
- updatePlayerStat(id: string, statCode: StatCodeEnum, statPoint: int): PlayerModel
- updateWorkerStat(id: string, statCode: StatCodeEnum, statPoint: int): PlayerModel

## Resource Service
- getAll(): ResourceModel[]
- getById(id: string): ResourceModel
- getByCode(code: string): ResourceModel
- getByWorkerId(workerId: string): ResourceModel[]

## Worker Service:
- getAll(): WorkerModel[]
- getById(id: string): WorkerModel
- getByCode(code: WorkerCodeEnum): WorkerModel
- getByColor(color: WorkerColorEnum): WorkerModel[]

## Character Service
- getAll(): CharacterModel[]
- getById(id: string): CharacterModel



# ERD Schema
### Character Collection
```json
{
   "id": "1",
   "name": "Character Name",
   "imagePath": "/path/to/image.png"
}
```

### Stat Config Collection (`TBD`)
```json
{
   "id": "1",
   "code": "stat-code",
   "minimumPoint": 1,
   "maximumPoint": 10,
   "progression": [
      {
         "point": 1,
         "value": 1
      }
   ]
}
```

### Worker Collection
```json
{
   "id": "1",
   "code": "green-1",
   "color": "green",
   "imagePath": "/path/to/icon.png"
}
```

### Resource Collection
```json
{
   "id": "1",
   "code": "wood",
   "name": "Wood",
   "imagePath": "/path/to/icon.png"
}
```

### Session Collection
```json
[
    {
        "oldBarn": [
            {
                "id": "1",
                "code": "wood",
                "name": "Wood",
                "imagePath": "/path/to/icon.png",
                "value": 0
            }
        ],
        "playerList": [
            {
                "id": "1",
                "character": {
                    "id": "1",
                    "name": "Character Name",
                    "imagePath": "/path/to/image.png"
                },
                "playerStatList": [
                    {
                        "id": "1",
                        "code": "stat-code",
                        "point": 1,
                        "value": 1
                    }
                ],
                "workerStatList": [
                    {
                        "id": "1",
                        "code": "stat-code",
                        "point": 1,
                        "value": 1
                    }
                ],
                "workerList": [
                    {
                        "id": "1",
                        "code": "green-1",
                        "color": "green",
                        "imagePath": "/path/to/icon.png",
                        "resourceList": [
                            {
                                "id": "1",
                                "code": "wood",
                                "value": 0,
                                "imagePath": "/path/to/icon.png"
                            }
                        ]
                    }
                ]
            }
        ]
    }
]
```



# Default Data Seed
### Session collection
```json
[
    {
        "oldBarn": [],
        "playerList": []
    }
]
```

### Character collection
```json
[
    {
        "id": "1",
        "name": "Brutius the Broken",
        "imagePath": "asset/image/character/brutius-the-broken.png"
    },
    {
        "id": "2",
        "name": "Calamis Earthshaker",
        "imagePath": "asset/image/character/calamis-earthshaker.png"
    },
    {
        "id": "3",
        "name": "Sesharra",
        "imagePath": "asset/image/character/sesharra.png"
    },
    {
        "id": "4",
        "name": "Thralir Hillfeet",
        "imagePath": "asset/image/character/thralir-hillfeet.png"
    },
    {
        "id": "5",
        "name": "T'lorra The Blessed",
        "imagePath": "asset/image/character/tlorra-the-blessed.png"
    },
    {
        "id": "6",
        "name": "Viliria Ellion",
        "imagePath": "asset/image/character/vyliria-ellion.png"
    }
]
```

### Worker Collection
```json
[
    {
        "id": "1",
        "code": "green-1",
        "color": "green",
        "imagePath": "asset/icon/worker/green-1.png"
    },
    {
        "id": "2",
        "code": "green-2",
        "color": "green",
        "imagePath": "asset/icon/worker/green-2.png"
    },
    {
        "id": "3",
        "code": "purple-1",
        "color": "purple",
        "imagePath": "asset/icon/worker/purple-1.png"
    },
    {
        "id": "4",
        "code": "purple-1",
        "color": "purple",
        "imagePath": "asset/icon/worker/purple-2.png"
    },
    {
        "id": "5",
        "code": "grey-1",
        "color": "grey",
        "imagePath": "asset/icon/worker/grey-1.png"
    },
    {
        "id": "6",
        "code": "grey-1",
        "color": "grey",
        "imagePath": "asset/icon/worker/grey-2.png"
    },
    {
        "id": "7",
        "code": "yellow-1",
        "color": "yellow",
        "imagePath": "asset/icon/worker/yellow-1.png"
    },
    {
        "id": "8",
        "code": "yellow-1",
        "color": "yellow",
        "imagePath": "asset/icon/worker/yellow-2.png"
    }
]
```

### Resource Collection
```json
[
    {
        "id": "1",
        "code": "wood",
        "name": "Wood",
        "imagePath": "asset/icon/resource/wood.png"
    },
    {
        "id": "2",
        "code": "ore",
        "name": "Ore",
        "imagePath": "asset/icon/resource/ore.png"
    },
    {
        "id": "3",
        "code": "fish",
        "name": "Fish",
        "imagePath": "asset/icon/resource/fish.png"
    },
    {
        "id": "4",
        "code": "linen",
        "name": "Linen",
        "imagePath": "asset/icon/resource/linen.png"
    },
    {
        "id": "5",
        "code": "part",
        "name": "Item Part",
        "imagePath": "asset/icon/resource/part.png"
    }
]
```