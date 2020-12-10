# Generating Images and viewing Grid Data

Often, is it important to allow the user to view the grid data in context of the paddocks. This will allow the user to make decisions about what layers to data in in the tools. For instance, if there is not much variation in the elevation, the user may decide not to use that layer as it is unlikely to provide any utility to the analysis. 

In this tutorial, we will create images of elevation, NDVI and elevation. This tutorial follows on from the previous tutorial where we learnt how to make a paddock.

## Lesson one - Svg + Bounding box


In this lesson, we will learn about the "buildResult" and how to use it to create images. Generally, the tools and processors will produce build results as their outputs and they can cover a range of output information, including sample locations and layer data.

We can convert a paddock to a PaddockBuildResult using the paddockToPaddockBuildResult function:

```python
from fsm.utils.paddockConverters import paddockToPaddockBuildResult
p_br = paddockToPaddockBuildResult(paddock)
```

The paddock br includes

```python
from fsm.models.gradients import farmSoilMappingGradients

grad = farmSoilMappingGradients.ELEVATION
graphics_config = GradientConfig(
    attribute=ELEVATION,
    gradient=grad,
    output_dir="./tests/temp",
    output_format=GradientConfig.OutputFormat.SVG,
    fit_to_data=True)

```

GraphicsRenderer

```python
from fsm.graphicsRenderer import GraphicsRenderer

gr = GraphicsRenderer([p_br])
gr.build(graphics_config) 
```