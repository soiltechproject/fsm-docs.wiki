
### *Latin Hyper Cube Processor:*
Generates suggested sample point locations based on the Latin Hyper Cuble sampling method

Parameters for LHC processing are passed to the ```LHCConfig``` object:
```scala
/**
  * @param samples - Number of samples to pick
  * @param metrics - Metrics to use, e.g. Seq("Average NDVI", "Elevation")
  * @param perPaddock - 
  * @param makeBackupPoints -
  * @param exculdePoints -
  * @param filterBy -
  * @param excludeBoundary - An optional to exclude samples taken 'x' metres from the boundary of any paddock/zone
  */

case class LHCConfig(samples:Int,metrics:Seq[String], perPaddock:Boolean, makeBackupPoints:Option[Boolean] = None,excludeBoundary:Option[Double] = None, exculdePoints:Option[Iterable[(Double,Double)]] = None, filterBy:Option[(String,Double)] = None)
```
Example:
```scala
val lhcConfig = Option(LHCConfig(samples=4, metrics=Seq("Average NDVI", "Elevation"), perPaddock = false))
val lhcRes = new CLHCProcessor().build(paddocks, lhcConfig)
```


### *K-Means Processor:*
Creates physical zones by clustering grid metrics data into k groups using k-means clustering.

The K-Means Processor requires a ```KMeansConfig``` object:

```scala
/**
  * @param zones - number of KMeans zones to created
  * @param metrics - set of the metrics (Dimensions) used in this process
  * @param subSample - When set perform a stratified sub sampling on each of the zones
  */
case class KMeansConfig(id:String, zones:Int, metrics:Seq[KMeansMetricConfig], subSample:Option[LHCConfig] = None)
```
Note that the metrics paramwter requires a list of ```KMeansMetricConfig```, e.g:

```scala
val metricsConfig = List(KMeansMetricConfig("Average NDVI"), KMeansMetricConfig ("Elevation"))
```

Example:
```scala
// k-means parameters
val metricsConfig = List(KMeansMetricConfig("Average NDVI"), KMeansMetricConfig ("Elevation"))
val cfg = Option(KMeansConfig(
  id = "test",
  zones = 4,
  metrics = metricsConfig
))

// Process k-means
kMeansRes = new KMeansProcessor().build(TEST_PADDOCKS(), cfg)
```