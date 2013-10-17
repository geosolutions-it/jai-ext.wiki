This module contains a new implementation of the JAI Crop operation. The main differences between the two operations are 2:
* this new version mantains the hints related to the tile scheduler and the tile cache.
* this new version can handle NoData and ROI.

The Crop operation consists of returning only a a part of the source image. This operation can be simply executed by only taking the tiles inside the destination image bounds and skipping the others.

The classes that compose this module are:
* **CropOpImage.java** : this class executes the crop operation.
* **CropDescriptor.java** : this class describes the functionalities of the Crop operation and the input parameter to set.
* **CropRIF.java** : this class is the RenderedImageFactory associated with the Crop operation
* **CropSpi.java** : this class is a Service provider interface used for manually registering the Crop RenderedImageFactory and descriptor.

The CropOpImage class takes in input the coordinates for cropping the image and creates a new layout for the destination image. Then the crop operation is done by taking each source image tile and returning it only if it lies inside the input bounds, else a null value is returned. If a ROI object is present, it is intersected with the input bounds for finding the active bounds on which the crop operation is accomplished.
If a NoData Range is present, then the crop operation is composed by 2 steps: the first step consist of doing a mosaic operation on the initial image and substituting the NoData values with the optional destinationNoData values, and then cropping the resultant image.

The CropDescriptor....