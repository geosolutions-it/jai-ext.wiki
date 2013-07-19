This new version of the JAI Affine Operation is provided for supporting ROI and No Data values when an Affine operation is performed. Below are described the various step for achieving this goal.

WORKFLOW

* Creation of the affine-ops module inside the roi-aware-ops project.
* Creation of a JUnit test-class for checking if the results from this new operators are correct.
* Extension of the JAI AffineOpImage class called AffineNoDataOpImage for adding the ROI and No Data support.
* Creation of the a RenderedImageFactory and a Descriptor for registering the new Operator and describing its functionalities.
* Testing of the 3 class created and update of the documentation.  


This new version of the Affine operation uses 3 classes:

* **AffineNoDataOpImage.java** : this class is an extension of the AffineOpImage class and performs a user-defined affine transformation with the supplied interpolation type. 
* **AffineNoDataDescriptor.java** : this class describes the parameters used for executing an affine operation on the selected image and provides an efficient method for calling the AffineNoDataOpImage on it.
* **AffineNoDataCRIF.java** : this class is a ContextualRenderedImageFactory which is used by the JAI api when the method JAI.create("AffineNoData") is called. 

In addition to these 3 classes, should be considered the partial modification of the JAI AffineOpImage for handling inout ROI data.

The affine transformation is an operation which mantains the lines straight and parallels. The affine transformation that the AffineNoDataDescriptor must perform can be passed  

defined by the user with an instance of the **AffineTransformation** class. The transformation could be a translation, scale, rotation, shear.   




   