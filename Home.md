# Introduction
JAI-EXT is an open-source project which aims to replace in the long term the [JAI](http://en.wikipedia.org/wiki/Java_Advanced_Imaging) project. JAI is provides a set of high level objects for the image processing. One feature of the JAI API is the ability to process the images in a multithreaded environment; this functionality can be reached by calculating each image tile separately. JAI-EXT improves this API in three different ways:
* adding more features to the existing operations, like the support for nodata;
* improving the performances of the existing operations; 
* developing new operations.

# Releases
Current release is [**1.0.11**](http://demo.geo-solutions.it/share/github/jai-ext/releases/1.0.X/1.0.11/). More information about the releases can be found [here](https://github.com/geosolutions-it/jai-ext/wiki/Releases).

# Getting Started
Here the user can find a guide for executing a JAI-EXT operation and a brief description of the most important parameters to use: 

* [**Fifteen minutes guide**](https://github.com/geosolutions-it/jai-ext/wiki/Fifteen-minutes-Guide)
* [**Map algebra with Jiffle**](../Jiffle)

# Getting Support
## Mailing List
We have created two public mailing lists for JAI-Ext one for Developers and one for Users, you can find their homepages here below:

* [**JAI-Ext Users Group**](https://groups.google.com/d/forum/jai-ext-users)
* [**JAI-Ext Developers Group**](https://groups.google.com/d/forum/jai-ext-developers)


## Professional Support
JAI-Ext has been developed by [**GeoSolutions**](http://www.geo-solutions.it) as an internal effort to replace Oracle JAI operations which are basically unsupported at the time of writing. 

We welcome contributions in any form:

* pull requests for new features
* pull requests for bug fixes
* pull requests for documentation
* funding for any combination of the above

# More Documentation
In the following documentation it is possible to find the description of the various operations inside the project. 
Also we have developed a new version of the JAI TileCache which supports a better concurrency by using internally the Cache provided by the [Guava](https://code.google.com/p/guava-libraries) library. 
  
* [**ConcurrentCache**](https://github.com/geosolutions-it/jai-ext/wiki/ConcurrentCache-documentation)
* [**Operations**](https://github.com/geosolutions-it/jai-ext/wiki/Operations-HomePage)

## Release procedure
In the following page are described the steps to do for creating a new release of the JAI-EXT project. Note that the procedure requires to have the access credential to the release servers.
* [**Release Documentation**](https://github.com/geosolutions-it/jai-ext/wiki/Release-Documentation)

# Build it yourself
* Download the code from GitHub: ```git clone https://github.com/geosolutions-it/jai-ext.git```;
* Go into the *jai-ext* folder;
* Run ```mvn clean install```.

# R & D
Here are described the most relevant issues found during the development. Other issues can be found at the following [page](https://github.com/geosolutions-it/jai-ext/issues?state=open).
* [**Interpolation**](https://github.com/geosolutions-it/jai-ext/wiki/Interpolation-Issue)
* [**Optimization ideas**](https://github.com/geosolutions-it/jai-ext/wiki/Optimizations-ideas)

# License
The JAI-EXT project is licensed under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html).