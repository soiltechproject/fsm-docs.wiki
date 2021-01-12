```python
met_list = [NDVI, ELEVATION]
met_weights = dict(zip(met_list, [2]))
clhc_cfg = CLHCConfig(samples=10, metrics=met_list)
kMeans_cfg = KMeansConfig(zones=3, metrics=met_weights)
sample_zones_config = SampleConfig(clhcConfig=clhc_cfg, kMeansConfig=kMeans_cfg)
sample_zones_config.sampleOnZones = True
slr = SampleLocationRecommender(paddocks=paddocks)
br_list = slr.build(config=sample_zones_config)

print(br_list)


from fsm.models.gradients import farmSoilMappingGradients

grad = farmSoilMappingGradients.ZONES
graphics_config = GradientConfig(
    attribute="Zones",
    gradient=grad,
    output_dir="./tests/temp",
    output_format=GradientConfig.OutputFormat.SVG,
    fit_to_data=True)

gr = GraphicsRenderer(br_list)
gr.build(graphics_config) 
```