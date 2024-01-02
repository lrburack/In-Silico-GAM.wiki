<h1> utilities.py </h1>
<p>
utilities.py contains a few functions to help process structures. 
</p>

<h3> to_pkl </h3>
<p>
The to_pkl function converts a few common genome structure formats (gsd, dcd), to numpy arrays and saves them to pickle files in the format used by GAM.run.
</p>
<h4> Parameters </h4>
<table>
<tr>
<td> <b> Parameter </b> </td> <td> <b> Datatype </b> </td> <td> <b> Description </b> </td> <td> <b> Default </b> </td>
</tr>
<tr>
<td> structures </td>
<td> numpy array </td>
<td> Allowed contents: nx3 numpy arrays containing xyz coordinates for beads, paths to gsd files, paths to dcd files</td>
<td>  </td>
</tr>
<tr>
<td> outpath </td>
<td> string </td>
<td> The folder destination for the created files </td>
<td>  </td>
</tr>
<tr>
<td> fnames </td>
<td> string array </td>
<td> The names for each outputted structure </td>
<td> [0.pkl, 1.pkl,...] </td>
</tr>
</table>

<h3> random_walk </h3>
<p>
Generates a random walk polymer for example purposes
</p>
<h3> center_structure </h3>
<p>
Puts the center of mass of the structure at the origin
</p>
<h3> crop_structure </h3>
<p>
"Sphereulates" the structure by removing beads further from the origin than a given radius
</p>