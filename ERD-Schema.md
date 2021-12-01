# Character Collection
```json
{
   "id": "1",
   "name": "Character Name",
   "imagePath": "/path/to/image.png"
}
```

# Worker Collection
```json
{
   "id": "1",
   "code": "green-1",
   "color": "green",
   "imagePath": "/path/to/icon.png"
}
```

# Resource Collection
```json
{
   "id": "1",
   "code": "wood",
   "name": "Wood",
   "imagePath": "/path/to/icon.png"
}
```

# Session Collection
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

# Stat Config Collection (`TBD`)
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
