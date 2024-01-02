<h2> GAM configuration class </h2>
The GAM class contains the parameters of the simulation and all the functions necessary to run the experiment and process the results.
<h3> Parameters </h3>
<p>
The constructor takes six optional parameters: slice width, multiplexing, detection probability, 'pick-slice' function, nuclear radius, and homolog map.
</p>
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
<td> The radius of the nucleus in the same units used by your structures. Used by some pick_slice functions. </td>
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

<h3> Pick-slice functions </h3>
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

<h3> Homolog maps </h3>
<p>
Homolog maps provide an easy way to simulate homologous loci that are experimentally indistinguishable, and support any level of ploidy. The GAM class provides a 'collapse' function that collapses homologous loci into a haploid (single set) version. 
</p>
<p>
Homolog maps are 1 dimensional numpy integer arrays, the same length as your structures. Index <i>i</i> in the homolog map corresponds to locus <i>i</i> in the structure. If index <i>i</i> in the homolog map has value <i>j</i>, locus <i>i</i> is mapped to position <i>j</i> in the collapsed version. If two loci <i>i<sub>1</sub></i> and <i>i<sub>2</sub></i> have the same value <i>j</i> in the homolog map, then they will be treated as indistinguishable. That is, if either locus <i>i<sub>1</sub></i> or <i>i<sub>2</sub></i> was detected, locus <i>j</i> in the collapsed version will be detected. The collapse function assumes that all integers between 0 and the maximum appear at least once in the homolog map. If this is not the case, you will observe gaps to which no loci from the structure were mapped.
</p>
<h4> Some examples </h4>
<p>
1. This homolog map would have no effect, because each locus is mapped to itself:
</p>

```python
homolog_map = np.arange(len(structure)) # ==> [0, 1, 2,..., # of beads - 1]
```

<p>
2. The genome is 1000 beads long, diploid. Chromosome 1 is 200 beads long, and chromosome 2 is 300 beads long. In the structure array, chromosomes appear in this order: chr1, chr2, chr1 homolog, chr2 homolog
</p>

```python
homolog_map = np.concatenate((
    np.arange(200),         # chr1
    np.arange(200, 500),    # chr2
    np.arange(200),         # chr1 homolog
    np.arange(200, 500)     # chr2 homolog
))
```

<h2> Utilities </h2>
<p>
utilities.py contains a few functions to help process structures. 
</p>

- random_walk: Generates a random walk polymer for example purposes
- center_structure: Puts the center of mass of the structure at the origin
- crop_structure: "Sphereulates" the structure by removing beads further from the origin than a given radius

The to_pkl function converts a few common genome structure formats (gsd, dcd), to numpy arrays and saves them to pickle files in the format used by GAM.run.
<table>
<tr>
<td> <b> Parameter </b> </td> <td> <b> Datatype </b> </td> <td> <b> Description </b> </td> <td> <b> Default </b> </td>
</tr>
<tr>
<td> structures </td>
<td> numpy array </td>
<td> The structure array may contain: nx3 numpy arrays containing xyz coordinates for beads, paths to gsd files, paths to dcd files</td>
<td>  </td>
</tr>
<tr>
<td> outpath </td>
<td> string </td>
<td> The folder location for the created pkl files </td>
<td>  </td>
</tr>
<tr>
<td> fnames </td>
<td> string array </td>
<td> The names for each outputted structure </td>
<td> [0.pkl, 1.pkl,...] </td>
</tr>
</table>