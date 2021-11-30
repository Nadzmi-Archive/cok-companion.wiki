## ERD Schema
### Character Collection
```json
{
   "id": "1",
   "name": "Character Name",
   "imagePath": "/path/to/image.png"
}
```

### Stat Config Collection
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
   "imagePath": "/path/to/icon.png"
}
```

### Player Collection
```json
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