This JAI scale implementation supports ROI and no data values in the source image. 

WORKFLOW:

* re-organization of the roiaware project by adding maven scale submodule. This first operation is important for having a better comprehension of the ROI-aware project structure. The submodule division provides a more logical organization of all the files, grouping them by the operation type(Scale,Affine,...).
* creation of new interpolators of type Nearest-Neighbor, Bilinear and Bicubic supporting ROI and no data values. This interpolator simplifies the interpolation used in the scale operation by calling the interpolate() method. ROI and no data support are added for handling these special cases. 
* creation of various JUnit test-file for checking all the functionality of the JAI scale operation modified using the new interpolator. This test-file tries all the interpolation type for an image and then check if the operation has been done in the correct way.
* development of a new JAI scale OpImage class to test with the previous test-file, the related Descriptor and RenderedImageFactory. This classes substitute the various JAI scale classes with different interpolation types with only one class that can use all of them by simply changing the interpolator used.


The class used by the new scale operations are:

* **ScaleNoDataOpImage.java** : this class extends the ScaleOpImage.java class; ScaleNoDataOpImage overrides the computeRect() method of the ScaleOpImage class and performs the scale operation.
* **ScaleNoDataDescriptor.java** : this class describes the parameters used by the ScaleNoDataOpImage. Also it gives the possibility to validate the input parameters and to extends the ROI data with the same scale with the same scale parameters used on the image(with the getProperty() method).
* **ScaleNoDataCRIF.java** : this class is the RenderedImageFactory used by JAI for executing the scale operation   when the method _JAI.create("ScaleNoData")_ is called.

The first class is the most important between them because it executes the scale operation. When the computeRect() method is called, it takes the Raster source data and the WritableRaster destination data and put them inside the related RasterAccessor; if ROI is used, even its RasterAccessor is created. After this step, the destination image pixel positions are calculated from the source positions; these values could be fractional if the destination image pixels are not coincident with the old image ones. This values and the RasterAccessor are all used as parameters for the computeLoop() method, in which the interpolation is performed. The computeLoop() method extracts the image data as arrays of pixel data for every band and then starts a loop on all the destination image positions. For every positions the interpolate() method(or interpolateBinary for binary images) of one interpolator between the 3 described before is called, and returns a destination pixel element. The interpolator() method takes as input the destination pixel position and calculates the value of that pixel by considering only the nearest pixel value or a kernel of the surrounding image pixels. This interpolation operation takes into account the possible presence of a ROI and/or a Range of No-Data; in such case a weight is assigned to every pixel involved in calculation. The weight can be set to 0 if the related pixel is a No Data or falls outside the ROI, otherwise it is set to 1. If all the kernel pixels are have 0 weight, the related destination pixel value is set to the special value Destination No Data, choosen by the user at the interpolation creation time. For binary image interpolation there is no need of no data(pixels can be only 0 or 1), so only the ROI is used but the behavior is equal.

The other 2 classes are only used at the ScaleNoDataOpImage instantiation time: the descriptor is used for packing all the input parameters inside a parameterBlock and calling the _JAI.create("ScaleNoData")_ method.  When this method is called, the JAI api searches for the RenderedImageFactory associated with the "ScaleNoData" operation and then finds the ScaleNoDataCRIF class, which sequentially calls the ScaleNoDataOpImage and then the scale operation could be done.

For translation operations on a interval and without ROI, the ScaleCRIF class calls the **TranslateOpImage.java** class that performs this operation in a faster way by simply calling the tile.createTranslatedChild(tileXindex,tileYindex).

A simple code for better understanding the scale operation:

```
// destNumBand = destination image band number
// minYpositionIndex, minXpositionIndex = destination image minimum index values on the source array 
// destHeight, destWidth = destination image dimensions
// sourceDataArray, destinationDataArray = source and destination image data array
// ROI = possible roi object
// noDataRange = possible range of source no data

for(int k = 0; k < destNumBand; k++){
    for(int j = minYpositionIndex; j < destHeight; j++){
        for(int i = minXpositionIndex; i < destWidth; i++){            
            int sourceValue = sourceDataArray[k][i + j];
            int destinationValue = interpolate(i,j,k,sourceValue, ROI, noDataRange);
            destinationDataArray[k][i + j] = destinationValue;
        } 
    }
}
``` 



The tests that checks the functionality of the described classes are this:

* **NearestTest.java**
* **BilinearTest.java**
* **BicubicTest.java**
* **ImageRGBTest.java**
* **CoverageClassTest.java**

The first 3 tests perform the scale operation with the 3 different kind of interpolation on 3 band images of all types, with and without ROI, with and without No Data. The 4th class performs a scale operation with all of the interpolation type on a RGB real image with ROI but without No Data check. The 5th test class is used for testing the functionality of the already described TranslatorOpImage class and CopyOpImage class and of the ScaleNoDataDescriptor getProperty() method. These 5 classes are extension of the class **TestScale.java** (which is in turn an extension of  the abstract class **TestBase.java** ), in which are defined the test methods and image creations methods that are called by the related subclasses.    