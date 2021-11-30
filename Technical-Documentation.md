## ERD Schema
### Character Collection
```jsonc
{
   "id": "...", // tyets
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