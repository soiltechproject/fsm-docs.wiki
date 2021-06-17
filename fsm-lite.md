# fsm-lite

This evolution of the Farm soil Mapping tools has some significant changes from the previous evolution.

These changes include:
- moving away form Apache Spark to make instillation and easy and OS independent
- moving away form Apache Spark to so in-memory processing is faster
- Python UI chances so they are more pythonic
- Python UI changes to allow for greater flexibility in processing choices
- caching layers with netcdf4

Therefore you SHOULD be careful when swapping between the different evolutions (use virtual environments).

## Install

You may need to install wheel to install from github

```
pip install wheel
```

Install the FSM package

```
pip install git+ssh://git@github.com/Open-Source-Agriculture/fsm-lite.git
```

#### Upgrade

To upgrade to the latest version add `-U`:

```
pip install git+ssh://git@github.com/Open-Source-Agriculture/fsm-lite.git -U
```

---

## Usage

### Building the Paddocks

In this tutorial, we will focus on building our paddock. The Paddock object is a core part of using the farm soil mapping tools as it will contain all the information to perform the various types of analysis. As shown below, the paddock is made up of 3 components. A boundary, grids and point data. 

### GridInput

Before creating your paddocks, you will need to prepare your datasets using the GridInput object. This can be done with any type of measurements such as elevation or gamma radiometric readings. When using the GridInput object the fsm-tools will align the gird to a pre-defined specification (lat/lon spacings and point of origin). This ensures that all the paddock layers are aligned and for processing. 

To start, we can prepare the `GridInput` for the elevation layer. This is the `dem.tif` file. 

```python
from fsm import GridInput

ELEVATION = "elevation"
tiff_file_elevation = "/data/elevation.tif"
gi_elevation = GridInput(name=ELEVATION, file=tiff_file_elevation)
```

Note that we have also supplied:

- `name` the name of the layer
- `file` the location of the tif file 

Lets add another paddock layer using `GridInput`:

```python
GAMMA_TH = "gamma_th"
tiff_file_gamma_th = "data/gamma_th.tif"
gi_gamma_th = GridInput(name=GAMMA_TH, file=tiff_file_gamma_th, crs_code=4236)
``` 

Note, you can also pass in a crs_code if the tiff is user-defined


Finally, we can create our paddock:

```python
from fsm import Paddock
Paddock(id=f"my_paddock", boundary=boundary, grid_inputs=[gi_elevation, gi_gamma_th], cache_dir="cache")
```

**Note:** `cache_dir` will persist the processed data for faster access in future tasks. This MUST be set in this version

The boundary is a [shapely](https://shapely.readthedocs.io/en/stable/manual.html) `Polygon`.


### CSVInput


This is an example of preparing data using `CSVInput`.

Similar to GridInput, include a `name` and a `file`; but you must also include the indexes of `lat_col`, `lon_col` and `value_col`.

```python
from fsm import Paddock, CSVInput


YIELD = "yield"
yield_file = data_dir + "yield.csv"
csv_i_yield = CSVInput(name=YIELD, file=yield_file,  lat_col=1, lon_col=0, value_col=20)

paddocks = [
    Paddock(
        id=f"paddock{i}", 
        boundary=b, 
        csv_inputs=[csv_i_yield], 
        cache_dir="cache", 
        soil_point_data_array = spd_2019) 
    for i, b in enumerate(boundaries)]

```

### Point Data

#### PointAttribute


The first step in adding point data to your paddock is creating `PointAttribute` for each `PointDataset`. A point attribute represents a measured attribute from a soil sample. 

attribute: str - The attribute name. eg "clay"
value: float - the numerical value. eg 21.0

Usage:

```python
from fsm import PointAttribute

CLAY = "clay"
pa = PointAttribute(CLAY, 20)
```

#### PointDataset

Once you have put all of your attributes into a list, you may create your `PointDataset`. This represents a soil sample that was taken at a `date`, `depths` (upper and lower), and `location` (lat, lon).

Usage:

```python
from fsm import PointDataset
from datetime import datetime

pd = PointDataset(attributes=[pa1, pa2, pa3, pa4, pa5], location=(-23.6757, 133.8915), depths=(0, 10), date=datetime(2021,01,12))
```

---

## The Tools

### Soil Mapper

To use the `soil_mapper` tool, you MUST use an `attribute` that is the name of a set of `PointAttribute`s. 

Further, the `PointDataset`s will be organized into groups with the same location, these groups should have continuous depth ranges. for example; (0, 10), (10, 30), (30, 60), (60, 100).

You will need to create a config dict to run the `soil_mapper` tool. You must include the following

```python
from fsm import soil_mapper

mapper_config = dict(
    attribute=CLAY, 
    depths=(0, 30), 
    layers=[
        dict(name=ELEVATION),
        dict(name=GAMMA_TH),
        ], 
    cache_dir="cache"
    )
```

Where:
- `depths` is the desired depth range.
- `layers`: **List[Dict]** is the names of the `PaddockLayer`s in dict form
- `cache_dir` dir to cache processed data.


Run the `soil_mapper`

```python
paddock_layers_list = soil_mapper(paddocks, mapper_config)
```

Where `paddocks` is a `List[Paddock]`.

The **PaddockLayer**s in the `paddock_layers_list` will, by default, have the `method`: `"regression_residual"`

*Note:* the first run may take some time to align the grids; depending on the size of the paddocks and the orientation of the grid data.

### Render Graphics

First, you will need to create a config dict. 

```python
graphics_config = dict(
    layer=dict(name=CLAY, method="regression_residual", depths=(0, 30)),
    cache_dir="cache", 
    fit_to_data=True, 
    output_dir="outputs"
    )
```

Where:
- `fit_to_data` specified whether to fit the color gradient to the data or not
- `output_dir` the directory to save the data (sub dirs will be created in this one)

Choose an appropriate  color gradient:

```python
from fsm.models.gradients import FSMGradients
grad = FSMGradients.TRACE
```

And run the `graphics_renderer`

```python
graphics_renderer(paddocks, grad, graphics_config)
```

### grid_aligner

You may want to see your `PaddockLayers`s that were made form the `GridInput`s. You can align them using the 'grid_aligner':

```python
from fsm.processors import grid_aligner

layers=[dict(name=ELEVATION), dict(name=GAMMA_K), dict(name=YIELD)]
grid_aligner(paddocks, layers)
```

And then render them:

```python
graphics_config = dict(
    layer = dict(name=ELEVATION),
    cache_dir="cache", 
    fit_to_data=True, 
    output_dir="outputs"
    )
grad = FSMGradients.ELEVATION
graphics_renderer(paddocks, grad, graphics_config)


graphics_config = dict(
    layer = dict(name=GAMMA_K),
    cache_dir="cache", 
    fit_to_data=True, 
    output_dir="outputs"
    )
grad = FSMGradients.GAMMA_K
graphics_renderer(paddocks, grad, graphics_config)
```


### mix_processor

If you need to mix layers together, you can do this by using the `mix_processor`.

Like before, create you config dict:

```python
NDVI = "ndvi"
mix_config = dict(
    name = NDVI,
    layers=[
        dict(name=RED), 
        dict(name=NIR),
    ],
    cache_dir="cache",
    func = lambda red, nir: (nir-red)/(nir+red),
)
```

*Note:* The number of params in the `func` MUST be the same as the number of layers. 

You can now run the `mix_processor`:

```python
from fsm.processors import mix_processor

mix_layers = mix_processor(paddocks, mix_config)
```

---

### AWC

Based on the Available Water Capacity (AWC) pedotransfer function, the AWC may be estimated.

When setting up your config dict, you MUST include, at minimum, `sand` and `clay`.

You can also include:
- `oc` for an organic carbon layer
- `bd` for a bulk density layer
- `cec` for a CEC layer

```python
from fsm.processors import awc_processor

AWC = "awc"

awc_config = dict(
    name=AWC,
    sand = dict(name=SAND, method="regression_residual", depths=DEPTHS),
    clay = dict(name=CLAY, method="regression_residual", depths=DEPTHS),
    oc = dict(name=OC, method="regression_residual", depths=DEPTHS),
    cache_dir="cache", 
    )

awc_layers = awc_processor(paddocks, awc_config)
```

*Note:* that in this case we included a `method` and `depths` in the layer(s) dict. This is so that the processor points to the correct layer in the `cache_dir` as there may be multiple **depths** and **methods**.

---

The AWC `method` and `depths` will be the same as the `sand` layer. 

In order to process the graphics, run:

```python
graphics_config = dict(
    layer = dict(name=AWC, method="regression_residual", depths=DEPTHS),
    cache_dir="cache", 
    fit_to_data=True, 
    output_dir="outputs"
    )
grad = FSMGradients.AWC

graphics_renderer(paddocks, grad, graphics_config)
```

*Note:* We have a color grad for the AWC `FSMGradients.AWC`


---

### Texture Processor

You can use sand, clay and silt layers to create a soil texture zone map:

```python
from fsm.processors import texture_processor

TEXTURES = "Textures"

texture_config = dict(
    name=TEXTURES,
    sand = dict(name=SAND, method="regression_residual", depths=DEPTHS),
    clay = dict(name=CLAY, method="regression_residual", depths=DEPTHS),
    silt = dict(name=SILT, method="regression_residual", depths=DEPTHS),
    cache_dir="cache", 
    )

texture_layers = texture_processor(paddocks, texture_config)
```

and to render the zone maps use `FSMGradients.TEXTURE_ZONES`.

```python
graphics_config = dict(
    layer=dict(name=TEXTURES, method="regression_residual", depths=DEPTHS),
    cache_dir="cache", 
    output_dir="outputs"
    )
grad = FSMGradients.TEXTURE_ZONES

graphics_renderer(paddocks, grad, graphics_config)
```

---

## Change Log

#### 0.0.6

- Patch: 2 geojson outputs
- realign param for grid_aligner
- Feature: texture_processor
- Texture color pallette: `FSMGradients.TEXTURE_ZONES`
- graphics_renderer to handel Zones
- BREAKING CHANGE: now use `from fsm import graphics_renderer`
- Some internal refactoring

#### 0.0.5

- Feature: CSVInput - for reading unstructured csv lat, lon data
- Patch: geojson outputs
- Enhancement: Splint to sort depths

#### 0.0.4

- Feature: error geojsons output files

#### 0.0.3

- Feature: awc_processor - for calculating the Available Water Capacity

#### 0.0.2

- Typing fixes
- Bug: Fix render bug when no locations exits on layers
- Feature: mix_processor - for mixing layers


