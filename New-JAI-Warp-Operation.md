This new version of the JAI Warp Operation is provided for supporting ROI and No Data values when the Warp operation is performed. Below are described the various step for achieving this goal.

WORKFLOW:
* extension of the JAI **WarpOpImage** class;
* creation of various subclasses, each of them implementing the Warp operation for a specific interpolation type;
* creation of the descriptor and the RenderedImageFactory associated to the Warp operation;
* testing of all the classes.

The classes used by the Warp operation are:
* **WarpOpImage.java** : this class is a super class which takes and prepares the input parameters for the subclasses. It is an extension of the JAI **WarpOpImage.java** class.
* **WarpDescriptor.java** : this class describes the input parameters to use for the Warp operation.
* **WarpRIF.java** : RenderedImageFactory class associated to the warp operation. This class is called when the _JAI.create("WarpNoData",...)_ method is used.
* **WarpNearestOpImage.java** : Subclass of the **WarpOpImage** class optimized for the nearest-neighbor interpolation.
* **WarpBilinearOpImage.java** : Subclass of the **WarpOpImage** class optimized for the bilinear interpolation.
* **WarpBicubicOpImage.java** : Subclass of the **WarpOpImage** class optimized for the bicubic interpolation.
* **WarpGeneralOpImage.java** : Subclass of the **WarpOpImage** class to use when the interpolation object is none of the 3 defined above.
* **JaiI18N.java** : Utility class for loading definitions from a property file.

Warp is an operation which can cause distorsion on the input pixels positions and is defined in Java by the **Warp.java**. Any instance of this class must be able to apply the transformation on the defined point, line, Rectangle. 

**WarpOpImage.java** class is an abstract class used for the operation inizialization and containing some accessor methods.

**WarpDescriptor.java** and **WarpRIF.java** are two fundamental class for calculating an operation with JAI. The first class defines the operation parameters and also their default values. With its static method _create(...)_ it is possible to define the input parameters and source and then the descriptor internally groups these parameters into a **ParameterBlock** object and authomatically calls the _JAI.create(...)_ method. This method then searches for the RenderedImageFactory associated to the Warp operation, **WarpRIF**, and requests a new instance of the **WarpOpImage** class. The RenderedImageFactory takes the **ParameterBlock** object and searches for the subclass of the **WarpOpImage** associated to the interpolation object provided. Note that interpolation must be always defined.

For executing the Warp operation, the user can also directly call the _JAI.create(...)_ method with the associated **ParameterBlock** object by setting as operation name "WarpNoData".

The other four subclasses of **WarpOpImage** are quite similar between them, because they only override the **computeRect()** method of their super class and calculate the warp for each destination image tile. The calculation steps are these:
* backward mapping from the destination pixel positions to the source pixel positions with the **Warp** object;
* Selection of the pixel values related to the source positions;
* If ROI or No Data are present, check if the source pixel values are outside of the ROI or No Data;
* Pixel interpolation;
* Saving of the final value into the destination image tile.

A simple code for better understanding the Warp operation:


```
// destNumBand = destination image band number
// minYpositionIndex, minXpositionIndex = destination image minimum index values on the source array 
// destHeight, destWidth = destination image dimensions
// src, dest = source and destination images
// roi = possible ROI object
// noDataRange = possible range of source no data
// warp = warp transformation object
// interp = interpolation object
// x,y = source index positions

for(int k = 0; k < destNumBand; k++){
    for(int j = minYpositionIndex; j < destHeight; j++){
        double[] sourcePixelPositions = warp.warpRect(0,j,destWidth,1)
        
        for(int i = minXpositionIndex; i < destWidth; i++){
            //Source pixel positions
            x = round(sourcePixelPositions[i]);
            y = round(sourcePixelPositions[i+1]);
            //NoData and ROI check
            int pixel = src(x,y);
            if(roi.contains(pixel)){
                dest(i,j) = background;
            } else if(noDataRange.contains(pixel)){
                dest(i,j) = background;
            }else{
                dest(i,j) = interp.interpolate(x,y)
            }
        } 
    }
}
```