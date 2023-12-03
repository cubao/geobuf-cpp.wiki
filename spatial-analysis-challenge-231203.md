https://twitter.com/spatialthoughts/status/1730545770246664410?t=bxinVp6E7pRmpCz0aMEw_g&s=19

<!--
![img_v3_025p_3b8b987a-5d3e-43e6-9814-88f95e84eb9g](https://github.com/cubao/geobuf-cpp/assets/5262037/a34e7f46-81bb-410f-8e77-3ae86d74998b)
-->

## check data

```python
import geopandas as gpd
import fiona
from pybind11_geobuf import geojson

output = geojson.FeatureCollection()
gpkg_path = 'data.gpkg'

layers = fiona.listlayers(gpkg_path)
for layer in layers:
    if 'style' in layer:
        continue
    gdf = gpd.read_file(gpkg_path, layer=layer)
    gdf.set_crs(epsg=3857, inplace=True)
    gdf_wgs84 = gdf.to_crs(epsg=4326)
    opath = f'output_{layer}.json'
    gdf_wgs84.to_file(opath, driven='GeoJSON')
    fc = geojson.FeatureCollection().load(opath)
    output.extend(fc)
output.dump('output.json', indent=True)
```

[river.tar.gz](https://github.com/cubao/geobuf-cpp/files/13538123/river.tar.gz)

![image](https://github.com/cubao/geobuf-cpp/assets/5262037/55af63bb-5d93-4340-8fc4-647d2bd59089)



