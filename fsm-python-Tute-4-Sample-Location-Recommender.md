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

```


```python

```
