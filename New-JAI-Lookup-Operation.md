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


The lookup operation consists of passing all the source image pixels through a lookup table. 


