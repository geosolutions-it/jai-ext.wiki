# Operations
In this page will be listed all the Operations modified for supporting no data values.

Currently the new JAI operations are:

* [**Mosaic**](https://github.com/geosolutions-it/jai-ext/wiki/Mosaic-Operation)
* [**Scale**](https://github.com/geosolutions-it/jai-ext/wiki/Scale-Operation)
* [**Affine**](https://github.com/geosolutions-it/jai-ext/wiki/Affine-Operation)
* [**Translate**](https://github.com/geosolutions-it/jai-ext/wiki/Translate-Operation)
* [**Lookup**](https://github.com/geosolutions-it/jai-ext/wiki/Lookup-Operation)
* [**Statistic**](https://github.com/geosolutions-it/jai-ext/wiki/Statistic-Operations)
* [**ZonalStatistics**](https://github.com/geosolutions-it/jai-ext/wiki/ZonalStats-Operation)
* [**Crop**](https://github.com/geosolutions-it/jai-ext/wiki/Crop-Operation)
* [**Rescale**](https://github.com/geosolutions-it/jai-ext/wiki/Rescale-Operation)
* [**Null**](https://github.com/geosolutions-it/jai-ext/wiki/Null-Operation)
* [**BandMerge**](https://github.com/geosolutions-it/jai-ext/wiki/BandMerge-Operation)
* [**Border**](https://github.com/geosolutions-it/jai-ext/wiki/Border-Operation)
* [**Warp**](https://github.com/geosolutions-it/jai-ext/wiki/Warp-Operation)

## Operations Registry
By default, JAI-EXT machinery is initialized to register these new JAI-EXT operations to replace the standard JAI ones. However, is it possible to [re]initialize it by invoking the `JAIExt.initJAIEXT(boolean useJaiExtOps, boolean forceReInit)` method to decide whether to use JaiExtOps as well as forcing a re-initialization of the registry. 

## Useful classes
The new versions of the _Scale_, _Affine_ and _Warp_ operation supports 3 new interpolators:

* **InterpolatorNearest.java** for Nearest-Neighbor interpolation.
* **InterpolatorBilinear.java** for Bilinear interpolation.
* **InterpolatorBicubic.java** for Bicubic or Bicubic2 interpolation

All of them are extension of the abstract class **Interpolation.java** and implementations of **InterpolationNoData** interafce. They perform the 3 types of interpolations described above, but these interpolators also give the possibility to set a ROI or a No Data Range and then every interpolator will take in account the presence of them inside the calculations. These interpolators support every type of data, so they can be used with any kind of image, even for binary images. These interpolators are located inside the _jt-utilities_ module of the project. A junit test-class called InterpTest.java is used for testing the functionality of this 3 interpolators. The interpolation object provided is important because it changes the final image: a wider interpolation kernel will slow the computation but the final result will be better(smoothed) than that of an image interpolated with a nearest-neighbor interpolation type.

All the operations which handle No Data use the subclasses of the abstract class **Range.java**. This class and its subclasses are located inside the _jt-utilities_ module of the project. The 6 subclasses are used for supporting the 6 possible JAI data types (Byte, Unsigned Short, Short, Integer, Float, Double). All of these classes can be both normal and degenerated ranges. For the Double and Float data types it is possible to indicate if the NaN values should be considered inside or outside the range(for the No Data control, they must be considered inside it). All the Range subclasses can be instantiated from the **RangeFactory.java** class by indicating the Range bounds and if they are included, for Double and Float data the NaN control must be added.

# Road Map
The current state of the project as well as its Roadmap can be seen at this link: [**JAI-EXT Roadmap**](https://docs.google.com/spreadsheet/ccc?key=0AvH-B1p4qGi6dFRQVTFDWlEycmtPMms3N1MxV2pTSkE#gid=0)   