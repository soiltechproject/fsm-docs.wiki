# Generating Images and viewing Grid Data

Often, is it important to allow the user to view the grid data in context of the paddocks. This will allow the user to make decisions about what layers to data in in the tools. For instance, if there is not much variation in the elevation, the user may decide not to use that layer as it is unlikely to provide any utility to the analysis. 

In this tutorial, we will create images of elevation, NDVI and elevation. This tutorial follows on from the previous tutorial where we learnt how to make a paddock.

## Lesson one - Svg + Bounding box


```python
from fsm.models.gradients import farmSoilMappingGradients

grad = farmSoilMappingGradients.ELEVATION
graphics_config = GradientConfig(
    attribute=ELEVATION,
    gradient=grad,
    output_dir="./tests/temp",
    output_format=GradientConfig.OutputFormat.SVG,
    fit_to_data=True)

p_br = paddockToPaddockBuildResult(paddock)
gr = GraphicsRenderer([p_br])
gr.build(graphics_config) 
```