The "Border" operation adds the borders to an input image. The user can define the Padding for each image border. There are 4 possible way for filling the borders:

* filling with a constant value
* filling by copying the edge of the image repeatedly
* filling by reflecting the image values
* filling by wrapping the image; this means that the image border is equal to the value of the opposite side of the image.

The classes that composes this module are:
* **BorderOpImage.java** : this class executes the _Border_ operation defined by the user.
* **BorderDescriptor.java** : this class defines the parameters of the _Border_operation and returns a new instance of the **BorderOpImage** class.
* **BorderRIF.java** : this class is a RenderedImageFactory associated with the _Border_ operation.

The BorderOpImage class takes in input the padding dimensions on all the 4 image sides and an instance of the BorderExtender class. This object fills the image borders by calling its _extend()_ method on each border tile. If No Data are present, then an optional No Data Range can be used for checking if each value is a No Data and then substituting it with the _destinationNoData_ value defined by the user. The No Data control is executed both on the image tiles and on the image borders. 

The BorderDescriptor class defines the operation parameters and functionalities. Also it provides an utility method for calculating the Border operation. This method calls the RenderedImageFactory associated with the BorderOperation (BorderRIF).

The BorderRIF class takes in input the parameters packed into a ParameterBlock object, unpacks them and then 
returns a new instance of the BorderOpImage with the defined parameters.


A simple pseudo-code for better understanding the border operation:
```
// s[x][y] = pixel value of the source.
// d[x][y] = pixel value of the destination.
// validData = boolean indicating that the value is not a No Data.
// destinationNoData = value indicating destination No Data.
// borderTile = boolean indicating that the tile is on the image border.
// checkBorderNoData() simple method for filling the No Data values with the destinationNoData value.
// numTiles,srcHeight,srcWidth = source image tiles number, height, width.

// Copying data into the inner tiles
for(int b = 0; b < numBands; b++){
    for(int y = 0; y<srcHeight;y++){
        for(int x = 0; x<srcWidth;x++){
            if(validData){
                d[x][y][b]=s[x][y][b];
            }else{
                d[x][y][b]=destinationNoData;
            }                         
        }
    }
}
// Control on the borders
if(borderTile){
    checkBorderNoData();
}
``` 

For checking the border operation these test-classes are used:
* **BorderTest.java**
* **ComparisonTest.java**

