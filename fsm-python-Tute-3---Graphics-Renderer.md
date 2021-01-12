# Generating Images and viewing Grid Data

Often, it is important to allow the user to view the grid data in the context of the paddocks. This will allow the user to make decisions about what layers to data in the tools. For instance, if there is not much variation in the elevation, the user may decide not to use that layer as it is unlikely to provide any utility to the analysis. 

In this tutorial, we will create images of NDVI and elevation. This tutorial follows on from the previous tutorial where we learnt how to make a paddock.

## Lesson one - Svg + Bounding box

### buildResult

In this lesson, we will learn about the "buildResult" and how to use it to create images. Generally, the tools and processors will produce build results as their outputs and they can cover a range of output information, including sample locations and layer data. The `buildResult`s are used by the `GraphicsRenderer` tool to produce images. 

We can convert a paddock to a PaddockBuildResult using the paddockToPaddockBuildResult function:

```python
from fsm.utils.paddockConverters import paddockToPaddockBuildResult
p_brs = [paddockToPaddockBuildResult(p) for p in paddocks]
```

### GraphicsRenderer

Now we can add these build results to the `GraphicsRenderer` tool:

```python
from fsm.graphicsRenderer import GraphicsRenderer

gr = GraphicsRenderer(p_brs)
```

### GradientConfig


To run each tool, we use the `.build()` method which takes a corresponding config object. Here we will learn about the `GradientConfig` and how to adjust the settings to get the desired result. The graident config has the following inputs

   - `attribute`: str - name of the `Layer` in the paddock
   - `gradient`: Gradient - the type of color graident to use
   - `output_dir`: str - where to save the file
   - `output_format`: GraphicsConfig.OutputFormat - either png or svg
   - `fit_to_data`: bool = field(default=False) - if `True` the graident will be stretched to fit the range of the values

```python
from fsm.models.gradients import farmSoilMappingGradients

grad = farmSoilMappingGradients.NDVI
graphics_config = GradientConfig(
    attribute=NDVI,
    gradient=grad,
    output_dir="./tests/temp",
    output_format=GradientConfig.OutputFormat.SVG,
    fit_to_data=True)

```
Finally, we run the `GraphicsRenderer` using the `.build` method.

```python
gr.build(graphics_config) 
```