This new version of the JAI Affine Operation is provided for supporting ROI and No Data values when an Affine operation is performed. Below are described the various step for achieving this goal.

WORKFLOW

* Creation of the affine-ops module inside the roi-aware-ops project.
* Creation of a JUnit test-class for checking if the results from this new operators are correct.
* Extension of the JAI AffineOpImage class called AffineNoDataOpImage for adding the ROI and No Data support.
* Creation of the AffineNoDataCRIF and AffineNoDataDescriptor class for registering the new Operator and describing its functionalities.
* Testing of the 3 class created and update of the documentation.  