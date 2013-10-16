This operation is a new version of the JaiTools ZonalStats operation supporting multiple zones. The ZonalStats operation consists of calculating various statistics on a list of geometries on an image. Optionally the user can supply a classifier image for computing statistics for each defined class. The main differences between the JaiTools ZonalStats and this new implementation are:

* the possibility to insert in input a list of geometries and calculate their statistics only one time instead of repeating the same operation on all the list of geometries like in the previous implementation.
* the support for JAI inner multithreading.
* the presence of a more performant Range class, instead of the JaiTools implementation.   

The WorkFlow for the creation of this module is presented:
* creation of the **ZoneGeometry** object used for storing the statistics for each geometry
* creation of the **ZonalStatsOpImage**, descriptor and RenderedImageFactory for executing the ZonalStats operation
* Testing of the previously written classes.

The classes that compose this module are:
* **ZonalStatsOpImage.java** : this class performs the ZonalStats operation.
* **ZonalStatsDescriptor.java** : this class describes the operation and the input parameters for the **ZonalStatsOpImage** class. 
* **ZonalStatsRIF.java** : this class is a RenderedImageFactory associated to the ZonalStats operation called by the _JAI.create()_ method.
* **ZoneGeometry.java** : this class saves the statistics results for every geometry supplied.

The ZonalStatsOpImage class is the place where all the statistics computations are performed. Before the calculations, a union of all the geometries is calculated for reducing the computations to only this active area. With this trick only the tiles inside the union bounds are considered and the others are skipped. For each active tile, all the pixels are evaluated. The pixel evaluation consists of searching with a spatial index the geometries on which the pixel is contained and then updating(in a synchronized block) the ZoneGeometry instances related to the following geometries. If the classifier image is present, then the related class statistics inside every ZoneGeometry instance are updated. This workflow has been created for supporting a multithreaded environment. 

The ZonalStatsDescriptor class is used for describing the input parameters used by the ZonalStatsOpImage and  its functionalities. Also it provides a simple static method called _create_ which takes the input parameters, groups them and finally send in input to the JAI.create() method. This method call the RenderedImageFactory associated with the ZonalStats operation, ZonalStatsRIF. The ZonalStatsRIF class has only one method called create which unpacks the input the parameterBlock and then         