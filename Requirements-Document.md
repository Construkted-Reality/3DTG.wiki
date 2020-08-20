The 3D tile format consists of many small volumes of textured 3d mesh or points (from point cloud) 

**3d Mesh**
The 3d tile format consists of many LOD levels for a given input mesh, and then each LOD is subdivided into small 5000-15000 polygon regions (tiles). 
Each tile contains mesh data + texture data for the respective tile.
All the individual tiles are then referenced in a json file which stores the tiles’ 3d location, file path and some extra metadata.

**Point Clouds**
The 3d tile consists of many LOD levels for a given input point cloud with tiles consisting of 500-2000 points.
All the individual tiles are then referenced in a json file which stores the tiles’ 3d location, file path and some extra metadata.