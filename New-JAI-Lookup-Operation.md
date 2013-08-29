This operation is similar to the old LookupOpImage operation but with the addition of the No Data and ROI support.

The current workflow is this:
  
* creation of a new version of the lookupTable that considers also ROI and No Data.
* creation of a new version of the LookupOpImage, descriptor and RenderedImageFactory.
* testing of the new classes and speed comparison between the new and the old LookupOpImage. 

The new version of the Lookup operation uses these new classes:
* **LookupOpImage.java** : this class extends ColormapOpImage and performs the lookup operation.
* **LookupDescriptor.java** : this class describes the lookup parameters and gives the possibility to create a new instance of the **LookupOpImage.java** class.
* **LookupCRIF.java** : this class is a RenderedImageFactory called by the JAI.create() method. 
* **LookupTable.java**
* **LookupTableByte.java**
* **LookupTableUShort.java**
* **LooupTableShort.java**
* **LookupTableInt.java**