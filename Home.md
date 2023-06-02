Welcome to the geobuf-cpp wiki!


![图片](https://user-images.githubusercontent.com/5262037/230627512-f7615b3c-a4ce-4fab-af9e-d9f4c6d1782f.png)

mac m1:

<img width="847" alt="image" src="https://user-images.githubusercontent.com/5262037/230695822-61083597-9ce5-42bf-ba51-e65a082fc392.png">

```
inline void
normalize_json(RapidjsonValue &json,                              //
               bool sort_keys = true,                             //
               std::optional<int> round_geojson_non_geometry = 3, //
               const std::optional<std::array<int, 3>> &round_geojson_geometry =
                   std::array<int, 3>{8, 8, 3}, //
               bool denoise_double_0 = true,    //
               bool strip_geometry_z_0 = true)
```

提供 --round-non-geojson 参数。