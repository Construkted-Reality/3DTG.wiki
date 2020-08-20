This is the project workflow

Steps:
Create a converter with an input of any point cloud format and output to a format we can easily parse for the conversion process.
Create LODs
Break apart each LOD into 3d tiles
Each tile contains mesh data + texture data for the tile. 

For both the mesh and point cloud 3d tile conversion, the big challenge is handling very large models with a low memory footprint and fast processing.
A lot of exploration needs to be done in optimization algorithms for decimation, texture baking,  splitting,  


![3D-Tile_time-workflow-15Aug2020-smaller](https://user-images.githubusercontent.com/13057505/90762588-4867b180-e2b3-11ea-9c65-e363ec09ef81.png)