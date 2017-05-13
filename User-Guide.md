# User Guide

## Quick Start

1. Once you have the plugin installed, you can add a vector tile layer in the menu **Layer > Add Layer > Add Vector Tiles Layer...**
2. Connect to the predefined **OpenMapTiles** server by clicking on **Connect** or create an own connection
3. As soon as the connection has been established, the available layers are shown in the list and the **Add** button is enabled. Click it.
4. The tiles matching your current canvas extent will be loaded*. Due to the default settings, a maximum number of 20 tiles will be loaded.

* If the source is a mbtiles file and none of its tiles are inside the bounds, the tiles will be loaded anyway. However, the tile limit is still respected.