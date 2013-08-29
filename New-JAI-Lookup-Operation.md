This operation is similar to the old LookupOpImage operation but with the addition of the No Data and ROI support.

The current workflow is this:
  
* creation of a new version of the lookupTable that considers also ROI and No Data.
* creation of a new version of the LookupOpImage, descriptor and RenderedImageFactory.
* testing of the new classes and speed comparison between the new and the old LookupOpImage. 

