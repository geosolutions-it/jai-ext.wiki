This new version of the JAI Affine Operation is provided for supporting ROI and No Data values when an Affine operation is performed. Below are described the various step for achieving this goal.

WORKFLOW

* Creation of the affine-ops module inside the roi-aware-ops project.
* Creation of a JUnit test-class for checking if the results from this new operators are correct.
* Extension of the JAI AffineOpImage class called AffineNoDataOpImage for adding the ROI and No Data support.
* Creation of a RenderedImageFactory and a Descriptor for registering the new Operator and describing its functionalities.
* Testing of the 3 class created and updating the documentation.  


This new version of the Affine operation uses 3 classes:

* **AffineNoDataOpImage.java** : this class is an extension of the AffineOpImage class and performs a user-defined affine transformation with the supplied interpolation type. 
* **AffineNoDataDescriptor.java** : this class describes the parameters used for executing an affine operation on the selected image and provides an efficient method for calling the AffineNoDataOpImage on it.
* **AffineNoDataCRIF.java** : this class is a ContextualRenderedImageFactory used by the JAI api when the method JAI.create("AffineNoData") is called. 

In addition to these 3 classes, should be considered the partial modification of the JAI AffineOpImage for handling input ROI data.

The affine transformation is an operation which mantains the lines straight and parallels. Transformations with these charachteristics are: translation, scale, rotation and shear. The affine transformation that the AffineNoDataDescriptor.create() method must perform can be passed by using an instance of the **AffineTransformation** class. Even the interpolation object provided is important because it changes the final image: a wider interpolation kernel will slow the computation but the final result will be better than that of an image interpolated with a nearest-neighbor interpolation type. If the interpolator belongs to one of the 3 new classes inside the roi-aware-op project, it is possible to set the range of source No Data at the interpolator initialization and then using it during the interpolation; at the interpolator creation time, the user must even define the value for the destination No Data for filling the pixel containing a not accepted data value. If the interpolator doesn't belong to one of the 3 classes inside this project, the destination No Data value should be passed as an input parameter. The next parameter to pass to the descriptor is the eventual ROI object used on computations. The last 2 parameters to set are two boolean: the first is useful only in presence of ROI and indicates if a ROI RasterAccessor must be used during image pixel computations; the second parameter indicates whether the pixel outside the final image bounds should be filled with the destination No Data value or not.

When the create method is executed, the RenderedImageFactory associated to this version of the JAI affine operation is called. By evaluating the transformation matrix values and the presence of the ROI, the RenderedImageFactory choose which class should be called for performing the requested operation. For example, if the affine transformation is a simple translation of an integral value without using any ROI object, then the RenderedImageFactory calls the TranslateIntOpImage instead of the more general AffineNoDataOpImage avoiding the use of any interpolation. 


A simple code for better understanding the scale operation:

```
// destNumBand = destination image band number
// minYpositionIndex, minXpositionIndex = destination image minimum index values on the source array 
// destHeight, destWidth = destination image dimensions
// sourceDataArray, destinationDataArray = source and destination image data array
// ROI = possible roi object
// noDataRange = possible range of source no data
// transform = affine transformation

for(int k = 0; k < destNumBand; k++){
    for(int j = minYpositionIndex; j < destHeight; j++){
        for(int i = minXpositionIndex; i < destWidth; i++){            
            int sourceValue = sourceDataArray[k][i + j];
            int destinationValue = interpolate(i,j,k,sourceValue ,transform  ROI, noDataRange);
            destinationDataArray[k][i + j] = destinationValue;
        } 
    }
}
```

For testing the functionalities of the classes described above, 5 J-Unit test-classes have been created:

* **NearestAffineTest.java** 
* **BilinearAffineTest.java**
* **BicubicAffineTest.java**
* **ImageRGBTest.java**
* **CoverageClassTest.java**

These 5 classes extends the class **TestAffine.java** (which is on turn an extension of the **TestBase.java** class located in the utilities project). The first 3 classes execute the affine transformation with 3 different kind of interpolation on synthetic images of different data types(even on binary images). The 4th class tests the functionality of the affine operation on an RGB image. The last class tests the functionality of the AffineNoDataDescriptor and of the AffineNoDataCRIF classes.