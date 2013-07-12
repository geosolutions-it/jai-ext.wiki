This JAI scale implementation supports ROI and no data values in the source image. 

WORKFLOW:

* re-organization of the roiaware project by adding maven scale submodule. This first operation is important for having a better comprehension of the ROI-aware project structure. The submodule division provides a more logical organization of all the files, grouping them by the operation type(Scale,Affine,...).
* creation of new interpolators of type Nearest-Neighbor, Bilinear and Bicubic supporting ROI and no data values. This interpolator simplifies the interpolation used in the scale operation by calling the interpolate() method. ROI and no data support are added for handling these special cases. 
* creation of various JUnit test-file for checking all the functionality of the JAI scale operation modified using the new interpolator. This test-file tries all the interpolation type for an image and then check if the operation has been done in the correct way.
* development of a new JAI scale OpImage class to test with the previous test-file, the related Descriptor and RenderedImageFactory. This classes substitute the various JAI scale classes with different interpolation types with only one class that can use all of them by simply changing the interpolator used.
 

This variant of the JAI scale operation supports the ROI and No Data with the help of the 3 new interpolators used:

* **InterpolatorNearestNew.java** for Nearest-Neighbor interpolation.
* **InterpolatorBilinearNew.java** for Bilinear interpolation.
* **InterpolatorBicubicNew.java** for Bicubic or Bicubic2 interpolation

All of them are extension of the abstract class **Interpolation.java** and perform the 3 types of interpolations described above, but these 3 interpolators also gives the possibility to set a ROI or a No Data Range and then every interpolator will take in account the presence of them inside the calculations. These interpolators support every type of data, so they can be used with any kind of image, even for binary images.

The class used by the new scale operations are:

* **ScaleNoDataOpImage.java** : this class extends the ScaleOpImage.java class; ScaleNoDataOpImage overrides the computeRect() method of the ScaleOpImage class and performs the scale operation.
* **ScaleNoDataDescriptor.java** : this class describes the parameters used by the ScaleNoDataOpImage. Also it gives the possibility to validate the input parameters and to extends the ROI data with the same scale with the same scale parameters used on the image.
* **ScaleNoDataCRIF.java** : this class is the RenderedImageFactory used by JAI for executing the scale operation   when the method JAI.create("ScaleNoData") is called.

The first class is the most important between them because it executes the scale operation. When the computeRect() method is called, it takes the Raster source data and the WritableRaster destination data and put them inside the related RasterAccessor; if ROI is used, even its RasterAccessor is created. After this step, the destination image pixel positions are calculated from the source positions; these values could be fractional if the destination image pixels are not coincident with the old image ones. This values and the RasterAccessor are all used as parameters for the computeLoop() method, in which the interpolation is performed. The computeLoop() method ...  