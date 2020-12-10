# Building the Paddocks

In this tutorial, we will focus on building our paddock. The Paddock object is a core part of using the farm soil mapping tools as it will contain all the information to perform the various types of analysis. As shown below, the paddock is made up of 3 components. A boundary, grids and point data. 

<img src="https://github.com/soiltechproject/fsm-docs/blob/master/tute-assets/paddock.png" width="500">

## Lesson one - GridInput

Before creating your paddocks, you will need to prepare your datasets using the GridInput object. This can be done with any type of measurements such as elevation or gamma radiometric readings. When using the GridInput object the fsm-tools will align the gird to a pre-defined specification (lat/lon spacings and point of origin). This ensures that all the paddock layers are aligned and for processing. 

To start, let's get the directory that has all of our sample data:

```python
input_dir = "/path/to/your/fsm_sample_data"
```

Now we can prepare the `GridInput` for the elevation layer. This is the `dem.tif` file. 

```python
import os
from fsm.models.paddock import GridInput, Paddock, inputFileTypes

ELEVATION = "Elevation"
ele_tif = "dem.tif"
ele_file = os.path.join(input_dir, ele_tif)
ele_gird_input = GridInput(uid=ELEVATION, measurementType="elevation", inputFile=ele_file, inputFileType=inputFileTypes.TIFF)
```

Note that we have also supplied:

- `uid` a unique identifier
- `measurementType` a helpful note about the type of measurement 
- `inputFile` the location of the tif file 
- `inputFileType` only `inputFileTypes.TIFF` is supported at this point

Lets add a few more paddock layers using `GridInput`:

```python
NIR = "nir"
nir_tif = "nir.tif"
nir_file = os.path.join(input_dir, nir_tif)
nir_gird_input = GridInput(uid=NIR, measurementType="ndvi", inputFile=nir_file, inputFileType=inputFileTypes.TIFF)

RED = "red"
red_tif = "red.tif"
red_file = os.path.join(input_dir, red_tif)
red_gird_input = GridInput(uid=RED, measurementType="ndvi", inputFile=red_file, inputFileType=inputFileTypes.TIFF)
``` 

Next we need to create a boundary. We can do this directly by using the `Boundary` object:


```python
from fsm.models.boundary import Boundary
# Boundary([[lon,lat],[lon,lat],[lon,lat],[lon,lat],[lon,lat]], bbox)
```

Or we can use a helper. Eg for `.shp` files:

```python
shpFileName = "paddock_b.shp"
sFile = os.path.join(input_dir, shpFileName)
boundary: Boundary = shpToBoundary(sFile)
```

Finally, we can create our paddock:

```python
paddock =  Paddock(inputData=[ele_gird_input, nir_gird_input, red_gird_input], id="myPaddock", bounds=boundary)
```

The `id` input will help with identifying the output files.

## Lesson two - PaddockInput


## Lesson three - Point Data