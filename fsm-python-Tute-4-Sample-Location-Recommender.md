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
This will output a list of `buildResult`s with `len(pbr_list) == 1`. You can then use the `GraphicsRenderer` to create a `.csv` file:

```python
gr = GraphicsRenderer(br_list)

points_config = PointsConfig(
    output_filetype=PointsConfig.OutputFiletype.CSV,
    output_dir="path/to/output/location"
)

gr.build(points_config) 