# Recogmending Soil Sampling Locations

## *SampleLocationRecommender*

Often, paddocks require new soil samples. This tool recommends the optimal locations to take these samples. The soil attribute data from these locations will inform the next tool; the `soilMapper`.

Following on from the previous lesson, and in a similar manner, we start by importing config objects.

```python
from fsm.configs import CLHCConfig, KMeansConfig, SampleConfig
```

The `SampleConfig` takes 3 optional arguments:

```python
    clhcConfig: Optional[CLHCConfig] = None
    kMeansConfig: Optional[KMeansConfig] = None
    sampleOnZones: bool = False
```

### Recommend sample locations (simple)

The `CLHCConfig` informs the `SampleLocationRecommender` tool on how to select sampling locations.

```python
    samples: int # Number of samples to pick
    metrics: List[str] # The metrics (or paddock layer names) to use in the CLHC algorithm 
```

**Note:** that the CLHC (Conditioned Latin HyperCube) algorithm is based on *Minasny, Budiman, and Alex B. McBratney. 2006*

With just the `CLHCConfig`, you can run the `SampleLocationRecommender`.

```python
from fsm.sampleLocation import SampleLocationRecommender

clhc_cfg = CLHCConfig(samples=10, metrics=[NDVI, ELEVATION])
sample_zones_config = SampleConfig(clhcConfig=clhc_cfg)
slr = SampleLocationRecommender(paddocks=paddocks)
br_list = slr.build(config=sample_zones_config)
```
This will output a list of `buildResult`s with `len(pbr_list) == 1` with a `LocationBuildResult`. You can then use the `GraphicsRenderer` to create a `.csv` file:

```python
gr = GraphicsRenderer(br_list)

points_config = PointsConfig(
    output_filetype=PointsConfig.OutputFiletype.CSV,
    output_dir="path/to/output/location"
)

gr.build(points_config) 
```

### Creating 'potential management' zones

Sometimes, paddocks should be divided into "zones". This is generally the case when, based on the user's experience, certain layers appear to be divided into a number of areas. These areas may be determined by using a K-means clustering algorithm. To perform this, we start with the `KMeansConfig` with inputs:

```python
    zones: int # number of zones to create
    metrics: List[Dict[str, int]] # The weighting (or importance) of each layer
```

For example:

```python
kMeans_cfg = KMeansConfig(zones=3, metrics={NDVI: 2, ELEVATION: 1})
sample_zones_config = SampleConfig(kMeansConfig=kMeans_cfg)
slr = SampleLocationRecommender(paddocks=paddocks)
br_list = slr.build(config=sample_zones_config)
```

This will output a list of `PaddockBuildResults`.

We can now use the `GraphicsRenderer`  to display the zones to the user.

```python
from fsm.models.gradients import farmSoilMappingGradients

grad = farmSoilMappingGradients.ZONES
graphics_config = GradientConfig(
    attribute="Zones",
    gradient=grad,
    output_dir="path/to/output/location",
    output_format=GradientConfig.OutputFormat.PNG,
    fit_to_data=True)

gr = GraphicsRenderer(br_list)
gr.build(graphics_config) 
```

### Recommend sample locations (advanced)

Finally, it may be the case that we want to use the zones to help inform the locations of the samples; ie, treat each zone as separate areas and divide the user-defined number of samples among these zones. 

In this case, we would set up our config like:

```python
sample_zones_config = SampleConfig(
	kMeansConfig=kMeans_cfg, 
	clhcConfig=clhc_cfg, 
	sampleOnZones=True) 
```

where `sampleOnZones` tells the `SampleLocationRecommender` to divide the samples evenly among the zones. If set to `False`, each process, CLHC and K-means will be treated separately. 

We can finally output the results:

```python
gr = GraphicsRenderer(br_list)
gr.build(graphics_config) 
gr.build(points_config) 
```
