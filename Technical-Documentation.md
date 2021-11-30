## ERD Schema
### Character Collection
```json
{
   "id": "...",
   "name": "...",
   "imagePath": "..."
}
```

### Stat Config Collection
```json
{
   "id": "...",
   "code": "...",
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
   "id": "...",
   "code": "...",
   "color": "...",
   "imagePath": "..."
}
```

### Resource Collection
```json
{
   "id": "...",
   "code": "...",
   "imagePath": "..."
}
```

### Player Collection
```json
{
   "id": "...",
   "character": {
      "id": "...",
      "name": "...",
      "imagePath": "..."
   },
   "playerStatList": [
      {
         "id": "...",
         "code": "...",
         "point": 1,
         "value": 1
      }
   ],
   "workerStatList": [
      {
         "id": "...",
         "code": "...",
         "point": 1,
         "value": 1
      }
   ],
   "workerList": [
      {
         "id": "...",
         "code": "...",
         "color": "...",
         "imagePath": "...",
         "resourceList": [
            {
               "id": "...",
               "code": "...",
               "value": 0,
               "imagePath": "..."
            }
         ]
      }
   ]
}
```






## Default Data Seed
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

### `default-stat` Config
```json
{
    "hp": 4,
    "attack": 1,
    "heal": 1,
    "range": 1,
    "playerMove": 2,
    "luck": 0,
    "workerMove": 1,
    "gather": 1,
    "scavenge": 1
}
```

### `stat-progression` Config
```json
{
    "hp": {
        "minimumPoint": 1,
        "maximumPoint": 25,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 2
            },
            {
                "point": 3,
                "value": 3
            },
            {
                "point": 4,
                "value": 4
            },
            {
                "point": 5,
                "value": 5
            },
            {
                "point": 6,
                "value": 6
            },
            {
                "point": 7,
                "value": 7
            },
            {
                "point": 8,
                "value": 8
            },
            {
                "point": 9,
                "value": 9
            },
            {
                "point": 10,
                "value": 10
            },
            {
                "point": 11,
                "value": 11
            },
            {
                "point": 12,
                "value": 12
            },
            {
                "point": 13,
                "value": 13
            },
            {
                "point": 14,
                "value": 14
            },
            {
                "point": 15,
                "value": 15
            },
            {
                "point": 16,
                "value": 16
            },
            {
                "point": 17,
                "value": 17
            },
            {
                "point": 18,
                "value": 18
            },
            {
                "point": 19,
                "value": 19
            },
            {
                "point": 20,
                "value": 20
            },
            {
                "point": 21,
                "value": 21
            },
            {
                "point": 22,
                "value": 22
            },
            {
                "point": 23,
                "value": 23
            },
            {
                "point": 24,
                "value": 24
            },
            {
                "point": 25,
                "value": 25
            }
        ]
    },
    "attack": {
        "minimumPoint": 1,
        "maximumPoint": 10,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 2
            },
            {
                "point": 3,
                "value": 3
            },
            {
                "point": 4,
                "value": 4
            },
            {
                "point": 5,
                "value": 5
            },
            {
                "point": 6,
                "value": 6
            },
            {
                "point": 7,
                "value": 7
            },
            {
                "point": 8,
                "value": 8
            },
            {
                "point": 9,
                "value": 9
            },
            {
                "point": 10,
                "value": 10
            }
        ]
    },
    "heal": {
        "minimumPoint": 1,
        "maximumPoint": 10,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 2
            },
            {
                "point": 3,
                "value": 3
            },
            {
                "point": 4,
                "value": 4
            },
            {
                "point": 5,
                "value": 5
            },
            {
                "point": 6,
                "value": 6
            },
            {
                "point": 7,
                "value": 7
            },
            {
                "point": 8,
                "value": 8
            },
            {
                "point": 9,
                "value": 9
            },
            {
                "point": 10,
                "value": 10
            }
        ]
    },
    "range": {
        "minimumPoint": 1,
        "maximumPoint": 10,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 1
            },
            {
                "point": 3,
                "value": 2
            },
            {
                "point": 4,
                "value": 2
            },
            {
                "point": 5,
                "value": 3
            },
            {
                "point": 6,
                "value": 3
            },
            {
                "point": 7,
                "value": 4
            },
            {
                "point": 8,
                "value": 4
            },
            {
                "point": 9,
                "value": 4
            },
            {
                "point": 10,
                "value": 5
            }
        ]
    },
    "playerMove": {
        "minimumPoint": 1,
        "maximumPoint": 10,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 1
            },
            {
                "point": 3,
                "value": 2
            },
            {
                "point": 4,
                "value": 2
            },
            {
                "point": 5,
                "value": 3
            },
            {
                "point": 6,
                "value": 3
            },
            {
                "point": 7,
                "value": 4
            },
            {
                "point": 8,
                "value": 4
            },
            {
                "point": 9,
                "value": 4
            },
            {
                "point": 10,
                "value": 5
            }
        ]
    },
    "luck": {
        "minimumPoint": 0,
        "maximumPoint": 10,
        "progression": [{
                "point": 0,
                "value": 0
            },
            {
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 1
            },
            {
                "point": 3,
                "value": 2
            },
            {
                "point": 4,
                "value": 2
            },
            {
                "point": 5,
                "value": 3
            },
            {
                "point": 6,
                "value": 3
            },
            {
                "point": 7,
                "value": 4
            },
            {
                "point": 8,
                "value": 4
            },
            {
                "point": 9,
                "value": 4
            },
            {
                "point": 10,
                "value": 5
            }
        ]
    },
    "workerMove": {
        "minimumPoint": 1,
        "maximumPoint": 5,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 2
            },
            {
                "point": 3,
                "value": 3
            },
            {
                "point": 4,
                "value": 4
            },
            {
                "point": 5,
                "value": 5
            }
        ]
    },
    "gather": {
        "minimumPoint": 1,
        "maximumPoint": 5,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 2
            },
            {
                "point": 3,
                "value": 3
            },
            {
                "point": 4,
                "value": 4
            },
            {
                "point": 5,
                "value": 5
            }
        ]
    },
    "scavenge": {
        "minimumPoint": 1,
        "maximumPoint": 5,
        "progression": [{
                "point": 1,
                "value": 1
            },
            {
                "point": 2,
                "value": 2
            },
            {
                "point": 3,
                "value": 3
            },
            {
                "point": 4,
                "value": 4
            },
            {
                "point": 5,
                "value": 5
            }
        ]
    }
}
```