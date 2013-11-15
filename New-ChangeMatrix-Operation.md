The **ChangeMatrix** operation is a new operation that takes in input two images, one called Reference image and the other called Source image, and counts, for each couple of source-reference pixels, how many times this couple is present. The pixel values are called classes, and the **ChangeMatrix** is used for storing informations about the possible changes of these. 

The classes that composes this module are:
* **ChangeMatrix** : this class is the place where the information about the class variations are stored.
* **ChangeMatrixOpImage** : this class executes the "ChangeMatrix" operation.
* **ChangeMatrixDescriptor** : this class defines the parameters for the "ChangeMatrix" operation.
* **ChangeMatrixRIF** : this class is a RenderedImageFactory called by JAI for returning a new instance of the **ChangeMatrixOpImage**. 

The **ChangeMatrix** is a container which stores the information about how many class pairs are founded between the two images. _Not all the class pairs must be recorded, but only the ones defined by the user_. Optionally the user can also define a **ROI** on which the calculations are performed. The **ChangeMatrix** must be set as a parameter for the **ChangeMatrixOpImage** class for having the desired calculations.

A simple pseudo-code for better understanding how the **ChangeMatrix** is calculated:
```
// s[x][y] = pixel value of the source.
// r[x][y] = pixel value of the reference.
// cm = changeMatrix object.
// insideROI = boolean indicating that the pixel is contained in the optional ROI object(if provided).
// srcHeight,srcWidth = source image tiles number, height, width.

// Calculation of the ChangeMatrix
for(int y = 0; y<srcHeight;y++){
    for(int x = 0; x<srcWidth;x++){
        if(insideROI){
            // Selection of the input class values 
            // and update of the counter associated 
            // to this couple.
            cm.registerPair(s[x][y],r[x][y]);
        }                                
    }
}
```







 

The result image from the **ChangeMatrix** operation is calculated  