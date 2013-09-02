In this page will be listed all the JAI Operations modified for supporting no data values.

Currently the new JAI operations are:

* [**Mosaic**](https://github.com/n-lagomarsini/jai-ext/wiki/New-JAI-Mosaic-Operation)
* [**Scale**](https://github.com/n-lagomarsini/jai-ext/wiki/New-JAI-Scale-Operation)
* [**Affine**](https://github.com/n-lagomarsini/jai-ext/wiki/New-JAI-Affine-Operation)
* [**Translate**](https://github.com/n-lagomarsini/jai-ext/wiki/New-JAI-Translate-Operation)
* [**Lookup**](https://github.com/n-lagomarsini/jai-ext/wiki/New-JAI-Lookup-Operation)


The new version of the _Scale_ and _Affine_ operation supports the ROI and No Data with the help of the 3 new interpolators used:

* **InterpolatorNearest.java** for Nearest-Neighbor interpolation.
* **InterpolatorBilinear.java** for Bilinear interpolation.
* **InterpolatorBicubic.java** for Bicubic or Bicubic2 interpolation

All of them are extension of the abstract class **Interpolation.java** and perform the 3 types of interpolations described above, but these 3 interpolators also gives the possibility to set a ROI or a No Data Range and then every interpolator will take in account the presence of them inside the calculations. These interpolators support every type of data, so they can be used with any kind of image, even for binary images. These interpolators are located inside the _jt-utilities_ module of the project. A junit test-class called InterpTest.java is used for testing the functionality of this 3 interpolators. The interpolation object provided is important because it changes the final image: a wider interpolation kernel will slow the computation but the final result will be better than that of an image interpolated with a nearest-neighbor interpolation type.


The current workflow can be seen at this link: [**JAI-EXT WorkFlow**](https://docs.google.com/spreadsheet/ccc?key=0AvH-B1p4qGi6dFRQVTFDWlEycmtPMms3N1MxV2pTSkE#gid=0)