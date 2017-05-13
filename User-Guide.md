# User Guide

## Quick Start

1. Once you have the plugin installed, you can add a vector tile layer in the menu **Layer > Add Layer > Add Vector Tiles Layer...**
2. Connect to the predefined **OpenMapTiles** server by clicking on **Connect** or create an own connection
3. As soon as the connection has been established, the available layers are shown in the list and the **Add** button is enabled. Click it. If you wish to only load specific layers, select them by clicking on it (CTRL+Click for multi selection). To clear the selection, click into the white area in the layer-list.
4. The tiles matching your current canvas extent will be loaded*. Due to the default settings, a maximum number of 20 tiles will be loaded.

* If the source is a mbtiles file and none of its tiles are inside the bounds, the tiles will be loaded anyway. However, the tile limit is still respected.

## Options
### Tile Limit
If enabled, this is the maximum number of tiles, that will be loaded from the source. If this limit is hit, i.e. if there are more tiles that could be loaded, a notification will be shown in QGIS.

### Cartographic Layer Ordering
If enabled, the layers will be created in a predefined ordering, that is shown below.

1. place
2. housenumber
3. water_name
4. transportation_name
5. poi
6. boundary
7. transportation
8. building
9. aeroway
10. park
11. water
12. waterway
13. landcover
14. landuse