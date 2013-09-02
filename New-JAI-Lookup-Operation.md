This operation is similar to the old LookupOpImage operation but with the addition of the No Data and ROI support.

The current workflow is this:
  
* creation of a new version of the lookupTable that considers also ROI and No Data.
* creation of a new version of the LookupOpImage, descriptor and RenderedImageFactory.
* testing of the new classes and speed comparison between the new and the old LookupOpImage. 

The new version of the Lookup operation uses these new classes:
* **LookupOpImage.java** : this class extends ColormapOpImage and performs the lookup operation.
* **LookupDescriptor.java** : this class describes the lookup parameters and gives the possibility to create a new instance of the **LookupOpImage.java** class.
* **LookupCRIF.java** : this class is a RenderedImageFactory called by the JAI.create() method. 
* **LookupTable.java** : this class abstract stores the table values and must be extended for handling all the possible data Types.
* **LookupTableByte.java** : this class extends the **LookupTable.java** class and is used for working with byte data images.
* **LookupTableUShort.java** : this class extends the **LookupTable.java** class and is used for working with unsigned short data images.
* **LooupTableShort.java** : this class extends the **LookupTable.java** class and is used for working with short data images.
* **LookupTableInt.java** : this class extends the **LookupTable.java** class and is used for working with integer data images.


The lookup operation consists of selecting an input pixel and passing it to the lookup table. This table simply takes the pixel value as a table index and then returns the index related output value. The table can be seen as an array which takes the input pixels as indexes and the output pixels as array values. For this reason the input data type can only be integral, a float value cannot be an index. On the contrary the output value can have all the possible data types. So source image and destination image can have both different data types. Also they could differ by the bands number; this is due to the fact that the lookup table can be single or multibanded. If the source image is single banded and the table is multibanded, then the destination image number of bands is equal to that of the table. If the source image is multibanded and the table is single banded then the destination image number of bands is equal to that of the source image. If the source image and the table are multibanded then the destination image number of bands is equal to that of the source image.           

The first class is used for saving the initial values and then, when an image tile is requested, it delegates the lookuptable to calculate the destination image tile. If the Roi RasterAccessor is used, then the Roi raster data are calculated from the Roi image and passed to the table.

The second class is used for taking the input operation parameters, packing and passing them to the _JAI.create()_ method. If needed a LookupPropertyGenerator can be used for taking an optional Roi passed as property from the source image and returning it.  
 


