This JAI scale implementation supports ROI and no data values in the source image. 

WORKFLOW:

* re-organization of the roiaware project by adding maven scale submodule. This first operation is important for having a better comprehension of the roiaware project structure. The submodule division provides a more logical organization of all the files, grouping them by the operation type(Scale,Affine,...).
* creation of new interpolators of type Nearest-Neighbor, Bilinear and Bicubic supporting ROI and no data values. This interpolator simplifies the interpolation used in the scale operation by calling the interpolate() method. ROI and no data support are added for handling these special cases. 
* creation of various JUnit test-file for checking all the functionality of the JAI scale operation modified using the new interpolator. This test-file tries all the interpolation type for an image and then check if the operation has been done in the correct way.
* development of a new JAI scale OpImage class to test with the previous test-file, the related Descriptor and RenderedImageFactory. This classes substitute the various JAI scale classes with different interpolation types with only one class that can use all of them by simply changing the interpolator used.
 

 