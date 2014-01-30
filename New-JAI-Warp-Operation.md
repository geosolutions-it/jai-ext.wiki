This new version of the JAI Warp Operation is provided for supporting ROI and No Data values when the Warp operation is performed. Below are described the various step for achieving this goal.

WORKFLOW:
* extension of the JAI **WarpOpImage** class;
* creation of various subclasses, each of them implementing the Warp operation for a specific interpolation type;
* creation of the descriptor and the RenderedImageFactory associated to the Warp operation;
* testing of all the classes.

The classes used by the Warp operation are:
* **WarpOpImage.java** : extension of the JAI **WarpOpImage.java**; this class is a super class which takes and prepares the input parameters and 
* **WarpDescriptor.java** : 
* **WarpRIF.java** :
* **WarpNearestOpImage.java** :
* **WarpBilinearOpImage.java** :
* **WarpBicubicOpImage.java** :
* **WarpGeneralOpImage.java** :
* **JaiI18N.java** :



