# Configuration file
The config file is located in the same place where Python installs the package. This file allows you to define all static paths and initially looks like this:

```json
{
    "global_index_url" : "https://syncandshare.lrz.de/dl/fiFpt1oyzXW8J4uvg43JF8/index_global.json",
    "global_index_file" : "index_global.json",
    "local_index_path" : "datasets.json",
    "local_datasets_dir": "./",
    "dataset_dir" : "./datasets/",
    "dataset_ext" : ".hdf5"
}
```

For added flexibility, all settings in the configuration file can be overwritten by specifying the corresponding arguments when creating a `Dataloader` instance.

```python
dataset = Dataloader(
    "random-dataset",
    10,
    local_index_path="./local_datasets/datasets.json", # overwrite config
    local_datasets_dir="./local_datasets/" # overwrite config
)
```