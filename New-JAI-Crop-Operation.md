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

The CropDescriptor defines the functionalities and the input parameters of the Crop operation. Also it provides a _create()_ method which crops an input image. This method takes and groups the input parameters inside a parameterBlock object and passes them to the JAI.create() method. With this last operation the the RenderedImageFactory associated with the crop operation, CropRIF, is called and returns a new instance of the CropOpImage.

The CropSpi class is an utility class that can be used for manually registering the descriptor and the RenderedImageFactory if JAI fails to automatically register them.

A simple pseudo-code for understanding the crop operation:

```
// s[x][y] = pixel value of the source.
// tile = selected tile.
// insideROI = boolean indicating that the tile is inside ROI.
// validData = boolean indicating that the value is not a No Data.
// tileInsideBounds = boolean indicating if the tile is inside the crop bounds.
// hasNoData = boolean indicating that the a input No Data Range is used
// destinationNoData = value indicating destination No Data.
// numTiles,srcHeight,srcWidth = source image tiles number, height, width.

Statistics globalStatObj = StatsFactory.createMeanObject();

for(int t = 0; t<numTiles;t++){
    if(insideROI && tileInsideBounds){
          if(hasNoData){
                 //Mosaic operation
                 for(int y = 0; y<srcHeight;y++){
                     for(int x = 0; x<srcWidth;x++){
                         if(){
                            tile[x][y]=s[x][y];
                         }else{
                            tile[x][y]=destinationNoData;
                         }                         
                     }
                 }
          }
          // The tile is returned.
          return tile;
    }
}
```

For testing the functionalities of the Crop operations these classes are used:
* **CropImageTest.java**
* **ComparisonTest.java**





