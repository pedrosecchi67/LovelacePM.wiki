# Saving an aircraft object

You can pickle an aircraft into a ".lpm" binary file loadable by LovelacePM with:

```
acft.dump(filename='duckling', filedir='/home/users/HorikoshiJiro/LPM', ext_append=True)
#ext_append adds .lpm extension. Default value is True
#You can also set an overwriting guard with overwrite=False
```

".lpm" files are pickled binary files built using [cloudpickle](https://github.com/cloudpipe/cloudpickle). You can load them using:

```
acft=read_aircraft(filename='duckling', filedir='/home/users/HorikoshiJiro/LPM')
```
## Memory management

To save memory, LovelacePM erases AIC matrices before saving aircraft (see documentation for method ```Solid.aic_memory_clean()```). This reduces file size from several hundred megabytes to the scale of a couple geometry-related tenths. You can override this behavior (with the due caution with memory usage) using kwarg ```erase_AIC=True``` (default value is ```False```).