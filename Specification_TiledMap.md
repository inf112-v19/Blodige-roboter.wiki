## Layers

| name| type|purpose|
|:---:|:---:|:---:| 
| board | TiledMapTileLayer | Displays all tiles on the board |
| entities | TiledMapTileLayer | Displays all entites above, for now lazers and Robots |

## Properties

|property|type|default|purpose|
| :---:     | :---: | :---: | :---:|
| zoomsensitivity | float | 1 |How fast the map will zoom
| maxzoom | float | 10 | How far out the map zooms, must be greater than or equal to`minzoom`
| minzoom | float | 1 | How far in the map zoom, must be less than or equal to `maxzoom` and greater than `0`