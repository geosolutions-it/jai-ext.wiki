This new version of the JAI Warp Operation is provided for supporting ROI and No Data values when the Warp operation is performed. Below are described the various step for achieving this goal.

WORKFLOW:
* extension of the JAI **WarpOpImage** class;
* creation of various subclasses, each of them implementing the Warp operation for a specific interpolation type;
* creation of the descriptor and the RenderedImageFactory associated to the Warp operation;
* testing of all the classes.

The classes used by the Warp operation are:
* **WarpOpImage.java** : this class is a super class which takes and prepares the input parameters for the subclasses. It is an extension of the JAI **WarpOpImage.java** class.
* **WarpDescriptor.java** : this class describes the input parameters to use for the Warp operation and provide an utility method for calculating the warp.
* **WarpRIF.java** : RenderedImageFactory class associated to the warp operation. This class is called when the JAI.create("WarpNoData",...) method is used.
* **WarpNearestOpImage.java** : Subclass of the **WarpOpImage** class optimized for the nearest-neighbor interpolation.
* **WarpBilinearOpImage.java** : Subclass of the **WarpOpImage** class optimized for the bilinear interpolation.
* **WarpBicubicOpImage.java** : Subclass of the **WarpOpImage** class optimized for the bicubic interpolation.
* **WarpGeneralOpImage.java** : Subclass of the **WarpOpImage** class to use when the interpolation object is none of the 3 defined above.
* **JaiI18N.java** : Utility class for loading definitions from a property file.

Warp is an operation which can cause distorsion on the input pixels positions and is defined in Java by the **Warp.java**. Any instance of this class must be able to apply the transformation on the defined point, line, Rectangle. 


**WarpOpImage.java** : this class 
