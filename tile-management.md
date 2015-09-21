Tile Management
===============

The below page describes the CSPOV design for managing tile based image layers in CSPOV. This mostly is a transcription of a discussion between Ray Garcia and David Hoese on September 21st, 2015. The sections below are split in to "development stages" to describe the easiest way to implement this design in stages.

General Design
--------------

Due to the large size and large number of images being displayed in CSPOV at one time (or quickly together) GPU memory must be strongly considered in the design of the system. To work around this the best option is to separate images in to smaller tiles and only upload the tiles that are near the current view. As the view is panned and zoomed new tiles will need to be loaded in to the GPU and different resolutions may need to be used to show larger areas of the image while still staying within GPU memory limits. The process of getting new tile data (including new resolutions), distributing it across a various number of tiles, and uploading it to a GPU is known as "re-rendering". During re-rendering an Overview Image (see below) is uploaded to the GPU for a responsive experience for the user.

The primary components used in this re-render process are the Workspace, the Image Layer, and the Tile Manager. The Workspace represents and controls the on-disk data. The Image Layer represents the entire image being shown to the user. The Tile Manager is used by one or more Image Layers to simplify the tile calculations for what data should be requested and what bounding boxes or offsets are involved in getting that data. See below development stage sections for more details about what these components do.

Unless there are performance problems tile sizes will be 512 x 512 texture (image) pixels. When lower resolutions are needed (when more of the world is being shown) the data is strided to fit more geographic area in to the individual tiles while still taking up the same amount of memory. At the highest resolution 1 tile pixel represents 1 pixel in the full input image. Since our initial images are 8192 pixels wide by 4096 pixels high there will be 16 tiles in the X direction and 8 tiles in the Y direction.

Size and location of tiles are determined by...**TODO**

Overview Images
---------------

Overview (or "fast") images are very low resolution representations of the image layer that are used during re-render requests to give the user something to look at until the proper resolution can be uploaded to the GPU and shown. These overview images are usually about the size of 1 normal tile and are kept in CPU memory and owned by the Image Layer object. For early testing with the mercator projection, overview images will be 512 pixels wide by 512 pixels high.

Stage 1
-------

In the first proof of concept stage of development the interconnection between objects and what exactly those objects do is not very defined or concrete.

In stage 1 the Workspace will be represented by a simple method in the image layer to avoid the complications of signals and the specifics of how that communication will work. This method will be provided with 2 slice objects representing the start and end indexes and striding that should be provided to the image layer. The Workspace needs to provide the following information during initialization:

 * Overview Image data
 * Pixel size or cell size in X and Y directions
 * Upper-left origin in X and Y coordinates
 * Data shape for full resolution data

The Tile Manager will be represented as a simple object that is created by and only used by one image layer. The Tile Manager's responsibility will be to provide the slice objects for the Workspace after being provided information about the current world extent and current view box.

The Image Layer will be represented by individual basic Image layers in this first step to reduce the complications of shared texture memory.

Stage 2
-------

Part 1: Move Workspace logic to the actual Workspace object and connect the proper signals to make that work.

Part 2: Remove the individual Image Layer objects from Stage 1's design and combine all of this in to a TextureAtlas like object. This will be a single texture that holds all of the information for the texture space for this image. Depending on difficulty, this may be contained in the Tile Manager object.

Stage 3
-------

Assuming all of the TextureAtlas work done in Stage 2 works as expected, then this stage's primary focus shoudl be moving the Tile Manager outside of the Image Layer and have it act as a singleton for all Image Layers so it represents *all* of the Image Texture space for all layers.