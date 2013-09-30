In this page is described the implementation of new Statistical operations similar to those of JAI. The main difference between the 2 operation groups consists of a different organization: while the old JAI operations are all subclasses of the **StatisticsOpImage**, the new operations differ for the **Statistics** object used, but the image operator is often the same. 

The JAITools statistical operators could be used for calculating the statistical parameters of an image but they were not used for 2 main reasons:
* the NoData handling is different. While in the Jai-Ext project, NoData are checked inside a single Range of NoData, in the JaiTools project NoData are checked inside a list of Ranges, with a different performance overhead.
* the Range classes used for the NoData are not the same; Jai-Ext Range class has better performances than that of JaiTools Range.
* Another reason is that the Jai-Ext Range class is used by all the modules inside the project and then, for compatibility, it has been maintained even in this module.


The workflow of this module can be described by the following steps:
* creation of the **Statistics** objects used for calculating some image statistics like mean, sum, variance.
* creation of the **SimpleStatsOpImage**, descriptor and RenderedImageFactory classes for working on the image data.
* provide some tests on the previous described classes.
* creation of the Histogram class.