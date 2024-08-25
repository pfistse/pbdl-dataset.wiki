# Local Datasets
In the following example we will add a local dataset to the index, so it can be used with `Dataloader`. First we need to generate a dataset (random array):
```python
import os
import urllib
import h5py

# this is our directory for local datasets
os.makedirs(os.path.dirname("./local_datasets/"), exist_ok=True)

with h5py.File("./local_datasets/random_dataset.hdf5", "w") as f:
    for i in range(10): # generate 10 simulations

        random_data = np.random.rand(1000, 4, 64, 32)
        random_const = np.random.rand(3)

        dset = f.create_dataset("sims/sim" + str(i), data=random_data)
        dset.attrs["const"] = random_const

```

The dataloader searches for datasets in two locations: the global index, which is fetched from the server, and, if available, the local index. The local index is a JSON file specified by the `local_index_path` in the [config](Config.md) and lists all local datasets that should be loaded. Local datasets are expected to reside in the directory defined by `local_datasets_dir` in the [config](Config.md). The following example shows the content of a local index file:

```json
{
    "random-dataset": {
        "path": "random_dataset.hdf5",
        "fields": "VVdp",
        "field_desc": [
            "velocity x",
            "velocity y",
            "density",
            "pressure"
        ],
        "const_desc": [
            "constant 1",
            "constant 2",
            "constant 3"
        ]
    }
}
```

The local index file must follow a specific structure:
- `path`: Specifies the path to your local `.hdf5` file. If the `.hdf5` extension is omitted, the dataset is treated as a partitioned dataset (directory with one file for each simulation). In this case, you must also specify the `num_part` attribute to indicate the number of partitions.
- `fields`: Contains information about the types of physical fields represented as a string, such as `VVdp`. Consecutive identical letters indicate that the physical field comprises the corresponding indices (e.g., velocity x and velocity y form a vector field due to two consecutive `V`s, while density and pressure are scalar fields). This information determines how normalization is applied: for vector fields, the vector norm is applied before calculating the standard deviation.
- `field_desc` and `const_desc`: Provide descriptors for the fields and constants.

With the local dataset now registered, it is ready for use:
```python
from pbdl.loader import Dataloader

dataset = Dataloader(
    "random-dataset",
    10,
    local_datasets_dir="./local_datasets/" # overwrite config
)
```