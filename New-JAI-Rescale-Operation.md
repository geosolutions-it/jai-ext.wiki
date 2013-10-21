This new implementation of the Rescale operation is equal to that of JAI but with the addition of the support for optional ROI and NoData objects. 

The workflow of this module can be divied in two steps:
*  creation of the class for performing the Rescale operation
*  test of the previously created classes.

The classes that compose this module are:
* **RescaleOpImage.java** : this class is the place where the rescale operation is done.
* **RescaleDescriptor.java** : this class contains the description of the operations and of the input parameters to pass to the **RescaleOpImage** class.
* **RescaleCRIF.java** : this class is a RenderedImageFactory object used for creating a new instance of the **RescaleOpImage** class.


