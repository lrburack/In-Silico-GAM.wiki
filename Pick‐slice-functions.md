<p>
Pick-slice functions allow you to decide how nuclear profiles are sampled from the nucleus. Each time a nuclear profile is sampled, this function is called, and it returns a float defining the position of the bottom plane of the slice along the slice axis. The slice axis, z by default, is perpendicular to the slice plane. 
</p>
<p>
The pick-slice function is called with four parameters: slice_width, nuclear_radius, structure, and slice_axis. 
Because the returned position defines the bottom of the slice, most pick-slice functions should be asymmetrical about the center of the nucleus. It may be easiest to write a pick-slice function as though the returned float represents the midpoint of the slice, such that the function is symmetrical around zero, and then subtract half the slice width.
</p>
<p>
Two simple pick-slice functions are included as static methods in the GAM class. I have dropped them here as examples:
</p>

```python
def uniform_radius(slice_width, nuclear_radius, structure, slice_axis):
    """ pick_slice function
    :return a position for the bottom of the slice uniformly between the bounds of the sphere defined by
    nuclear_radius
    """
    return np.random.uniform(-nuclear_radius - slice_width, nuclear_radius)

# Uniform edges is the default function used by In-Silico GAM if nothing is provided
def uniform_edges(slice_width, nuclear_radius, structure, slice_axis):
    """ pick_slice function
    :return a position for the bottom of the slice uniformly between the minimum and maximum positions of beads
    along the slice axis
    """
    return np.random.uniform(np.min(structure[:, slice_axis]) - slice_width,
                             np.max(structure[:, slice_axis]))
```

