# Dataset Structure
The dataset files in the `pbdl` package are essentially `.hdf5` files that follow specific conventions. An `.hdf5` file is a hierarchically structured collection of arrays (see the [official documentation](https://docs.h5py.org/en/stable/quick.html)). For `pbdl` datasets, the hierarchy is kept simple: there is a single group, `sim/`, which contains all simulations (NumPy arrays). These arrays are named by concatenating `sim` with an incremental index. The `.hdf5` format also supports attaching metadata to arrays, which is used in pbdl datasets to store constants.

Each simulation array has the shape `(frame, field, spatial dims...)`. The attached constant array has the shape `(const)`. The following code shows how to create a dataset file:

```python
import numpy as np
import h5py

sim = np.zeros((1000, 3, 64, 32))
const = np.zeros((2))

with h5py.File("mydataset.hdf5", "w") as f:
    dset = f.create_dataset("sims/sim0", data=sim) # create hdf5 dataset
    dset.attrs["const"] = const # attach constants to dataset

    # you can add more simulation arrays 'sims/sim1', 'sims/sim2', ...
```

