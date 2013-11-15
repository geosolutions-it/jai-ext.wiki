The **ChangeMatrix** operation is a new operation that takes in input two images, one called Reference image and the other called Source image, and counts, for each couple of source-reference pixels, how many times this couple is present. The pixel values are called classes, and the **ChangeMatrix** is used for storing informations about the possible changes of these. 

The classes that composes this module are:
* **ChangeMatrix** : this class is the place where the information about the class variations are stored.
* **ChangeMatrixOpImage** : this class executes the "ChangeMatrix" operation.
* **ChangeMatrixDescriptor** : this class defines the parameters for the "ChangeMatrix" operation.
* **ChangeMatrixRIF** : this class is a RenderedImageFactory called by JAI for returning a new instance of the **ChangeMatrixOpImage**. 

The **ChangeMatrix** class  defines an object which    
Not all the class pairs must be calculated, but only the ones defined by the user. Optionally the user can define a ROI on which the calculations are performed. 

The result image from the **ChangeMatrix** operation is calculated  