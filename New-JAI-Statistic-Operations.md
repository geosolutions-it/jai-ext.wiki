In this page is described the implementation of new Statistical operations similar to those of JAI. The main difference between the 2 operation groups consists of a different organization: while the old JAI operations are all subclasses of the **StatisticsOpImage**, the new operations differ for the **Statistics** object used, but the image operator is often the same. 

The JAITools statistical operators could be used for calculating the statistical parameters of an image but they were not used for 2 main reasons:
* the NoData handling is different. While in the Jai-Ext project, NoData are checked inside a single Range of NoData, in the JaiTools project NoData are checked inside a list of Ranges, with a different performance overhead.
* the Range classes used for the NoData are not the same; Jai-Ext Range class has better performances than that of JaiTools Range.
* Another reason is that the Jai-Ext Range class is used by all the modules inside the project and then, for compatibility, it has been maintained even in this module.


The workflow of this module can be described by the following steps:
* creation of the **Statistics** objects used for calculating some image statistics like mean, sum, variance.
* creation of the **SimpleStatsOpImage**, descriptor and RenderedImageFactory classes for working on the image data.
* provide some tests on the previously described classes.
* creation of the **Histogram** class.
* ...

Inside this module, these classes are used:
* **SimpleStatsOpImage.java** : this class is used for computing the provided statistics on every image tile.
* **SimpleStatsDescriptor.java** : this class provide a description of the operation and indicates which parameters should be passed.
* **SimpleStatsRIF.java** : this class is a RenderedImageFactory 
* **Statistics.java** : this abstract class defines the methods for calculating the statistics.
* **StatsFactory.java** : factory class used for creating various Statistics object.
* **MeanSum.java** : subclass of the **Statistics.java** class used for calculating the sum or the mean of the image pixels.
* **Max.java** : subclass of the **Statistics.java** class used for calculating the maximum value of the image pixels
* **Min.java** : subclass of the **Statistics.java** class used for calculating the minimum value of the image pixels
* **VarianceSTD.java** : subclass of the **Statistics.java** class used for calculating the variance or the standad deviation of the image pixels.

The **SimpleStatsOpImage** class is an extension of the JAI **OpImage** class and is used for calculating various kind of statistics on the entire image:
* Mean
* Sum
* Max
* Min
* Variance
* Standard Deviation

The computation is performed by storing the statistics for every tile and then accumulating them into a global container by calling the **accumulateStats()** method. This feature has been created for taking advantage of the multithreading inside JAI; with this improvement the statistical calculations can be made in parallel giving the final result in less time than that of the single-threaded statistical calculation. For every tile is created a temporary statistic container which updates the statistics for every pixel by calling the **addSampleNaN()** or **addSampleNoNaN()** method (the first should be used for Double or Float data). The optional presence of NoData Range or ROI object is taken into account by checking if the selected pixel is outside the ROI or is a No Data. When the calculation on the tile is finished, the stored statistics are added to the global container. This operation is wrapped with the "synchronized" keyword for maintaining the class thread-safe. The result of the computation is returned with the **getProperty()** method. The types of computations to perform are defined by setting in input an array of **StatsType**( _enum_ class inside the **Statistics** class). If the user wants to calculate 

The **SimpleStatsDescriptor** is used for describing the functionalities and the input parameters of the **SimpleStatsOpImage**. The static method _create()_ returns a new instance of the **SimpleStatsOpImage** by calling the **JAI.create()** method. This last operation calls the RenderedImageFactory associated with the selected operation, in this case **SimpleStatsRIF**, which returns a new instance of the **SimpleStatsOpImage**. 

The **StatsFactory** class is used for creating all the subclasses of the **Statistics** abstract class. The easiest way to create a new statistic object consists of calling the **createXXXObject()**, where the XXXX stands for the type of statistic to calculate; otherwise it can be created by indicating the index of the selected statistic as indicated by the **StatsType**. 

All the subclasses of the **Statistics** class must implement the addSample() method for updating the statistics, the accumulateStats() method for aggregating the results from different tiles, the clearStatistic() method for clearing the temporary results of computation and re-starting, the getResult() method which returns the result of the selected statistic.



A simple code for better understanding the Statistics operation, for example Mean:

```
// s[x][y] = pixel value of the source.
// globalStatObj = global statistic container.
// statObj = temporary statistic container.
// insideROI = boolean indicating that the value is inside ROI.
// validData = boolean indicating that the value is not a No Data.
// numTiles,srcHeight,srcWidth = source image tiles number, height, width.

for(int t = 0; t<numTiles;t++){
    Statistics statObj = StatsFactory.createMeanObject();
    for(int y = 0; y<srcHeight;y++){
        for(int x = 0; x<srcWidth;x++){
            if(insideROI && validData){
               statObj.addSamplesNoNaN(s[x][y],validData);            
            }
        }
    }
    // Synchronized operation
    globalStatObj.accumulateStats(statObj);
}
double mean = (Double)globalStatObj.getResult();
```     

Some tests are present for checking if the operation are correctly performed:
* **StatisticsTest.java**
* **SimpleStatTest.java**
* **ComparisonTest.java**

The first test compares the statistic results returned from all the subclasses of the **Statistics** object. The comparison is made by pre-calculating the statistics and then assuring that those values are equal (with a fixed tolerance) to the **Statistics** objects results. Also this test evaluates if the other methods like accumulateStats() or clearStatistics() do their work. The second test class is used for 






