Try it.

```
$ ogr2ogr -f FlatGeobuf output.fgb data/suzhoubeizhan.json
Warning 1: The output driver does not natively support StringList type for field highlight_group. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support StringList type for field nexts. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 1: The output driver does not natively support StringList type for field prevs. Misconversion can happen. -mapFieldType can be used to control field type conversion.
ERROR 1: ICreateFeature: Missing implementation for OGRFieldType 5
ERROR 1: Unable to write feature 0 from layer suzhoubeizhan.
ERROR 1: Terminating translation prematurely after failed
translation of layer suzhoubeizhan (use -skipfailures to skip errors)
ERROR 1: toColumnType: Unknown OGRFieldType 5
ERROR 1: toColumnType: Unknown OGRFieldType 5
ERROR 1: toColumnType: Unknown OGRFieldType 5
```

No features wrote out?!