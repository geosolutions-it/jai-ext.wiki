The "Border" operation adds the borders to an input image. The user can define the Padding for each image border. There are 4 possible way for filling the borders:

* filling with a constant value
* filling by copying the edge of the image repeatedly
* filling by reflecting the image values
* filling by wrapping the image; this means that the image border is equal to the value of the opposite side of the image.

The classes that composes this module are:
* **BorderOpImage.java** : this class executes the _Border_ operation defined by the user.
* **BorderDescriptor.java** : this class defines the parameters of the _Border_operation and returns a new instance of the **BorderOpImage** class.
* **BorderRIF.java** : this class is a RenderedImageFactory associated with the _Border_ operation.

The BorderOpImage class takes in input the padding dimensions on all the 4 image sides and an instance of the BorderExtender class. This object fills the image borders by calling its _extend()_ method on each border tile. If No Data are present, then an optional No Data Range can be used for checking if each value is a No Data and then substituting it with the _destinationNoData_ value defined by the user. 