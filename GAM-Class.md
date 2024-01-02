The GAM class contains the parameters of the simulation and all the functions necessary to run the experiment and process the results.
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
<h4> Returns </h4>
<p> A GAM object </p>
