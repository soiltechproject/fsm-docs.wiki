#### Step 1: Load data metric inputs
Before creating your paddocks, you will need to prepare your datasets using the ```GridDataFile``` object. This may be done with any type of measurements such as elevation or gamma radiometric readings.
```scala
import java.net.URL
import org.fsm

val nirInput = new URL(s"url/to/file/nir.tif")
val nirData = GridDataFile(uid="nir", metricType="Average NDVI", file=nirInput, fileType=DataFormat.Tiff)
```

#### Step 2: Load paddock bounds and current sample points

```scala
val paddockJson = new FeatureJSON().readFeatureCollection(new URL(s"url/to/file/paddocks.json").openStream())
val samplePoints = Json.parse(new URL(s"url/to/file/samples.json").openStream()).as[List[PointDataset]]
```

#### Step 3: Create NDVI file
We've also included an NDVIFile for you to help group the data that is needed (nir and red) to calculate the ndvi. Create your nir and red GridInputFile's as you did above then:
```scala
val ndviFile = NDVIFile(uid="ndvi", red=redData, nir=nirData)
```

#### Step 4: Load samples (if any)

```scala
val samplePoints = Json.parse(new URL(s"url/to/file/samples.json").openStream()).as[List[PointDataset]]
```

#### Step 5: Create paddock objects
WIP - This is how the paddocks are loaded in testing, should maybe make this a helper function?

```scala
val paddocks = paddockJson.toArray().flatMap{
      case sf:SimpleFeature if sf.getDefaultGeometry.isInstanceOf[Polygon] =>
        val bounds = sf.getDefaultGeometry.asInstanceOf[Polygon]
        val samplesInside = samplePoints.filter(s => bounds.contains(geomFactory.createPoint(s.location)))
        Some(
          Paddock(
            ndviFiles = List(ndviFile),
            otherGridFiles = List(elevationFile),
            bounds = bounds,
            soilPointDataArray = samplesInside,
            id = sf.getID
          )
        )
      case _ =>
        None
    }
```

---


### *Sample Align Processor:*
Sample Align takes loaded samples and aligns them to a paddock's data grid.

Example:
```scala
sampleAlignRes = new SampleAlignProcessor().build(paddocks)
```

