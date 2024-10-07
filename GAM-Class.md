# GAM Class Documentation

The `GAM` class contains the parameters of the simulation and all the functions necessary to run the experiment and process the results.

---

## Methods

### `__init__`

The constructor takes six optional parameters: slice width, multiplexing, detection probability, 'pick-slice' function, nuclear radius, and homolog map.

#### Parameters

| Parameter           | Datatype         | Description                                                                                 | Default                |
|---------------------|------------------|---------------------------------------------------------------------------------------------|------------------------|
| `slice_width`       | `float`          | The distance between the top and bottom planes of the slice in the same units as structures  | `1.0`                  |
| `multiplexing`      | `int`            | The number of NPs pooled per sequenced tube. Use 1 for original, no-multiplex GAM            | `1`                    |
| `detection_probability` | `float`      | The probability that sectioned bead is successfully sequenced                                | `1.0`                  |
| `pick_slice`        | `function`       | The function to determine the position along the slice axis for the bottom of the slice. See [Pick-Slice Functions](https://github.com/lrburack/In-Silico-GAM/wiki/Pick%E2%80%90slice-functions). | `GAM.uniform_edges`    |
| `nuclear_radius`    | `float`          | The radius of the nucleus in the same units as structures. Used by some pick-slice functions | `None`                 |
| `homolog_map`       | `vector of ints` | Loci in the structure with the same homolog_map value will be treated as homologs. See [Homolog Maps](https://github.com/lrburack/In-Silico-GAM/wiki/Homolog-Maps). | `None`                 |

#### Returns

A `GAM` object.

---

### `run`

Runs the experiment over an ensemble of structures.

#### Parameters

| Parameter   | Datatype          | Description                                                                                    | Default |
|-------------|-------------------|------------------------------------------------------------------------------------------------|---------|
| `self`      | `GAM`             | The GAM configuration object                                                                   |         |
| `structures`| `string array`    | A one-dimensional array of paths to pickle files containing beadsx3 numpy arrays of coordinates |         |
| `beads`     | `int`             | The number of beads in each structure                                                          |         |
| `NPs`       | `int`             | The number of NPs to take per structure                                                        | `1`     |

#### Returns

A dictionary with the following fields:

```python
{
    'raw': boolean array,
    'results': {
        'sectioning_counts': integer array,
        'cosectioning_counts': integer array,
        'sectioning_frequency': float array,
        'cosectioning_frequency': float array,
        'normalized_cosectioning': float array
    }
}
```

---

### `NP`

Takes a single nuclear profile.

#### Parameters

| Parameter    | Datatype         | Description                                                            | Default |
|--------------|------------------|------------------------------------------------------------------------|---------|
| `self`       | `GAM`            | The GAM configuration object                                           |         |
| `structure`  | `float array`    | A beadsx3 numpy array of xyz coordinates                               |         |
| `slice_axis` | `int`            | The axis perpendicular to the slice plane (x=0, y=1, z=2)              | `2`     |

#### Returns

A boolean array indicating where beads appeared in the slice.

---

### `illustrate_NP`

Illustrates a nuclear profile on the given axes. Creates two planes to show the slice and highlights sectioned beads.

#### Parameters

| Parameter    | Datatype           | Description                                                                      | Default             |
|--------------|--------------------|----------------------------------------------------------------------------------|---------------------|
| `self`       | `GAM`              | The GAM configuration object                                                     |                     |
| `ax`         | `matplotlib.axes`  | The target axes for the illustration                                              |                     |
| `structure`  | `float array`      | A beadsx3 numpy array of xyz coordinates                                          |                     |
| `slice_pos`  | `float`            | Coordinate along the slice axis for the bottom of the slice                       | Sampled from `GAM.uniform_edges` |
| `slice_axis` | `int`              | The axis perpendicular to the slice plane (x=0, y=1, z=2)                         | `2`                 |

#### Returns

A boolean array indicating where beads appeared in the slice.

#### Example

```python
from GAM import *
from utilities import *
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Generate structure
structure = random_walk(length=500)
structure = center_structure(structure)

fig = plt.figure()
ax = Axes3D(fig, auto_add_to_figure=False)
fig.add_axes(ax)
ax.projection = '3d'
ax.plot(*structure.T)  # Plot structure

g = GAM(slice_width=5)  # Create GAM object
g.illustrate_NP(ax, structure)
```

<div align="center">
  <p>Result</p>
  <img src="https://github.com/lrburack/In-Silico-GAM/assets/121359508/7d6f346e-5580-4a8c-b19a-dcfdb62c2a04" alt="illustration result">
</div>

---

## Static Methods

### `results`

Computes the results of a GAM experiment from sectioning data.

#### Parameters

| Parameter   | Datatype       | Description                                                         | Default |
|-------------|----------------|---------------------------------------------------------------------|---------|
| `sec`       | `boolean array`| samples x beads numpy array of sectioning data                      |         |

#### Returns

A dictionary with the following fields:

```python
{
    'sectioning_counts': integer array,
    'cosectioning_counts': integer array,
    'sectioning_frequency': float array,
    'cosectioning_frequency': float array,
    'normalized_cosectioning': float array
}
```

---

### `collapse_homologs`

Collapses loci into a sectioning array that does not distinguish between homologs.

#### Parameters

| Parameter    | Datatype       | Description                                                          | Default |
|--------------|----------------|----------------------------------------------------------------------|---------|
| `sec`        | `boolean array`| samples x beads numpy array of sectioning data                       |         |
| `homolog_map`| `vector of ints`| Loci in the structure with the same homolog_map value. See [Homolog Maps](https://github.com/lrburack/In-Silico-GAM/wiki/Homolog-Maps).|         |

#### Returns

A collapsed array of sectioning data that does not distinguish between homologs.

---

### `multiplex`

Aggregates sectioning from NPs as though it was pooled in a single tube. Will randomly reorder samples.

#### Parameters

| Parameter    | Datatype       | Description                                                         | Default |
|--------------|----------------|---------------------------------------------------------------------|---------|
| `sec`        | `boolean array`| samples x beads numpy array of sectioning data                      |         |
| `multiplexing`| `int`         | The number of NPs pooled per sequenced tube. Use 1 for original, no-multiplex GAM |         |

#### Returns

A boolean array of multiplexed sectioning data.

---

### `detect`

Filters sectioning data based on detection probability.

#### Parameters

| Parameter            | Datatype       | Description                                               | Default |
|----------------------|----------------|-----------------------------------------------------------|---------|
| `sec`                | `boolean array`| samples x beads numpy array of sectioning data            |         |
| `detection_probability` | `float`     | The probability that sectioned bead is successfully sequenced |         |

#### Returns

A boolean array of filtered sectioning data.

---

### `uniform_radius`

A default pick-slice function that uniformly samples the sphere defined by nuclear_radius.

#### Returns

A position for the bottom of the slice.

---

### `uniform_edges`

A default pick-slice function that chooses the position for the bottom of the slice uniformly between the minimum and maximum positions of beads along the slice axis.

#### Returns

A position for the bottom of the slice.
