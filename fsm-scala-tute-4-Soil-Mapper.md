### *Regression Processor:*
Builds a linear regression model to predict soil properties with grid metrics

```scala
case class RegressionConfig(sampleField:String,
                            samples:Option[Seq[PointDataset]],
                            depths:List[(Double,Double)],
                            metrics:List[String],

                            // extra things to include in regression model
                            includeLatLong:Option[Boolean],
                            includePaddockId:Option[Boolean],

                            // user supplied range to use for results (colours on map)
                            clipRange:Option[(Double,Double)],
                            // remove samples that are outside of
                            filterExtremeValues:Option[Boolean],

                            // colour style
                            renderStyle:Option[String],

                            // mixing result with another map
                            mixRatio:Double = 0.5,
                            mixMetric:Option[String],

                            // krigin method (advanced)
                            krigMethod:Option[String],

                            // depths to project results to
                            splineDepths:Option[List[(Double,Double)]],
                            groupPaddocks:Option[String],
                            sumProfile:Option[Boolean],

                            runUncertainty:Option[Boolean] = None
                           ) extends ProcessingConfig
```
Example:
```scala
// Regression Parameters
val cfg = RegressionConfig(
  sampleField = property,
  samples = None,
  depths = depths,
  metrics = List("Average NDVI", "Elevation", "Northing", "Easting"),
  includeLatLong = Option(true),
  includePaddockId = Option(true),
  clipRange = None,
  filterExtremeValues = Option(false),
  renderStyle = None,
  mixMetric = None,
  krigMethod = None,
  splineDepths =  Some(List((0,30))),
  groupPaddocks = None,
  sumProfile = Option(true),
)
// Run Regression Build
val regressionRes = new RegressionProcessor().build(paddocks, Some(cfg))
```