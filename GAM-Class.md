The GAM class contains the parameters of the simulation and all the functions necessary to run the experiment and process the results.
<h2> Methods </h2>
<h3> __init__ </h3>
<p>
The constructor takes six optional parameters: slice width, multiplexing, detection probability, 'pick-slice' function, nuclear radius, and homolog map.
</p>
<h4> Parameters </h3>
<table>
<tr>
<td> <b> Parameter </b> </td> <td> <b> Datatype </b> </td> <td> <b> Description </b> </td> <td> <b> Default </b> </td>
</tr>
<tr>
<td> slice_width </td>
<td> float </td>
<td> The distance between the top and bottom planes of the slice in the same units used by your structures </td>
<td> 1.0 </td>
</tr>
</tr>
<tr>
<td> multiplexing </td>
<td> int </td>
<td> The number of NPs pooled per sequenced tube. Use 1 for original, no-multiplex GAM </td>
<td> 1 </td>
</tr>
</tr>
<tr>
<td> detection_probability </td>
<td> float </td>
<td> The probability that sectioned bead is successfully sequenced </td>
<td> 1.0 </td>
</tr>
</tr>
<tr>
<td> pick_slice </td>
<td> function </td>
<td> The function called each time a nuclear profile is taken to determine the position along the slice axis for the bottom of the slice. Read more about <a href="https://github.com/lrburack/In-Silico-GAM/wiki/_new#-pick-slice-functions-">pick-slice functions</a>. </td>
<td> GAM.uniform_edges </td>
</tr>
</tr>
<tr>
<td> nuclear_radius </td>
<td> float </td>
<td> The radius of the nucleus in the same units used by your structures. Used by some pick-slice functions. </td>
<td> None </td>
</tr>
</tr>
<tr>
<td> homolog_map </td>
<td> vector of ints </td>
<td> Loci in the structure with the same homolog_map value will be treated as homologs. Read more about <a href="https://github.com/lrburack/In-Silico-GAM/wiki/_new#-homolog-maps-"> homolog maps</a>. </td>
<td> None </td>
</tr>
</table>
<h4> Returns </h4>
<p> A GAM object </p>



<h3> run </h3>
<p>
Run the experiment over an ensemble of structures.
</p>
<h4> Parameters </h3>
<table>
<tr>
<td> <b> Parameter </b> </td> <td> <b> Datatype </b> </td> <td> <b> Description </b> </td> <td> <b> Default </b> </td>
</tr>

<tr>
<td> self </td>
<td> GAM </td>
<td> The GAM configuration object </td>
<td>  </td>
</tr>

<tr>
<td> structures </td>
<td> string array </td>
<td> A one dimensional array of paths to pickle files containing beadsx3 numpy arrays of xyz coordinates </td>
<td>  </td>
</tr>

<tr>
<td> beads </td>
<td> int </td>
<td> The number of beads in each structure </td>
<td>  </td>
</tr>

<tr>
<td> NPs </td>
<td> int </td>
<td> The number of NPs to take per structure </td>
<td> 1 </td>
</tr>
</table>

<h4> Returns </h4>
<p> A dictionary with the following fields.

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

'raw' contains the sectioning data for each sequenced tube.
</p>


<h3> NP </h3>
<p>
Take a single nuclear profile
</p>
<h4> Parameters </h3>
<table>
<tr>
<td> <b> Parameter </b> </td> <td> <b> Datatype </b> </td> <td> <b> Description </b> </td> <td> <b> Default </b> </td>
</tr>

<tr>
<td> self </td>
<td> GAM </td>
<td> The GAM configuration object </td>
<td>  </td>
</tr>

<tr>
<td> structure </td>
<td> float array </td>
<td> A beadsx3 numpy array of xyz coordinates </td>
<td>  </td>
</tr>

<tr>
<td> slice axis </td>
<td> int </td>
<td> x=0 y=1 z=2 The axis perpendicular to the slice plane </td>
<td> 2 </td>
</tr>
</table>

<h4> Returns </h4>
<p> A boolean array containing True where beads appeared in the slice </p>



<h3> illustrate_NP </h3>
<p>
Illustrates a nuclear profile on the given axes. Creates two planes to show the slice, and highlights sectioned beads.
</p>
<h4> Parameters </h3>
<table>
<tr>
<td> <b> Parameter </b> </td> <td> <b> Datatype </b> </td> <td> <b> Description </b> </td> <td> <b> Default </b> </td>
</tr>

<tr>
<td> self </td>
<td> GAM </td>
<td> The GAM configuration object </td>
<td>  </td>
</tr>

<tr>
<td> ax </td>
<td> matplotlib.axes </td>
<td> The target axes for the illustration </td>
<td>  </td>
</tr>

<tr>
<td> structure </td>
<td> float array </td>
<td> A beadsx3 numpy array of xyz coordinates </td>
<td>  </td>
</tr>

<tr>
<td> slice_pos </td>
<td> float </td>
<td> Coordinate along the slice axis for the bottom of the slice </td>
<td> Sampled from GAM.uniform_edges </td>
</tr>
</table>

<tr>
<td> slice axis </td>
<td> int </td>
<td> x=0 y=1 z=2 The axis perpendicular to the slice plane </td>
<td> 2 </td>
</tr>
</table>

<h4> Returns </h4>
<p> A boolean array containing True where beads appeared in the slice </p>

<h4> Example </h4>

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
ax.plot(*structure.T) # Plot structure

g = GAM(slice_width=5)# Create GAM object
g.illustrate_NP(ax, structure)
```

<div align="center">
  <p> Result </p>
  <img src="https://github.com/lrburack/In-Silico-GAM/assets/121359508/7d6f346e-5580-4a8c-b19a-dcfdb62c2a04">
</div>

<h2> Static Methods </h2>
