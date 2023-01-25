RING-PyMOL Wiki. Here you can find all the information about how to use the plugin and how the calculations are performed. Install information are provided in the [README](https://github.com/BioComputingUP/ring-pymol).

## Configuration

### RING

<img align="right" src="https://github.com/BioComputingUP/ring-pymol/blob/main/doc_imgs/configuration.png" width="400" />

- `Run locally` - You can execute RING from a [local instance](https://biocomputingup.it/downloads) or on a remote server using the [RING webserver API](https://ring.biocomputingup.it). Windows users are forced to use the API as the RING software works only in Linux and MacOS
- `Rerun RING every time` - If you modify the underlying structure is better to rerun RING to avoid inconsistencies when the structure is modified
- `RING executable` - Path to the RING executable. By default, RING-PyMOL test a list of default paths, if it fail the field is empty
- `Edges` - The options for the edge calculation
    - Multi: Computes multiple edges for a pair of nodes, filtering out connections triangular connections like the one
      showed in the image below. It retains the connection with the lower distance computed between the interacting
      atoms

    - One:Return only the most valuable connection between two residues

    - All: Return all the connections found
- `Sequence separation` - The minimum sequence distance between two residues to be considered for an interaction
- `Distance thresholds` - The maximum euclidean distance between two atoms (or pseudo-atoms) to be considered for an interaction

### Visualization

This tab let you customize the width, transparency and colors of the edges visualized.


## RING execution

The plugin can be tested with the following example:

1. Download the multi-state structure 2H9R from PDBe-KB. Type `fetch 2h9r` in the PyMOL command line
2. Open the RING-PyMOL plugin. `Plugin` $\rightarrow$ `Ring plugin` or type in the command line `ring_plugin`
3. On the plugin top bar the PyMOL object 2h9r should be already selected. Now you can execute RING with the button `Execute RING`. This will run the RING executable (if present), or call the web server depending on your configuration
5. Once the results are ready you should see lines (edges) connecting atoms and two new Compiled Graphic Objects (CGO) representing interacting residues/groups of atoms `obj_nodes` and the interactions `obj_edges`. Edge objects contains sub-objects grouping interaction of the same type `obj_interactionType`

Interactions are shown state-by-state. If you navigate to different states the interactions may change, depending on the conformational heterogeneity of the ensemble.

### Filtering the results

Use the switches and controls in the top bar to filter the edges computed by the RING software. If the analyzed object
has multiple states then you can filter the interactions by their frequency, setting a minimum and maximum frequency.
Interactions that have a frequency that is not in that range will be filtered out from the visualization.

To visualize the results click on the `Show` button if RING was already launched, or `Execute RING` on the object.

## Nodes
<img align="right" src="https://github.com/BioComputingUP/ring-pymol/blob/main/doc_imgs/nodes_tab.png" width="400" />


### Pairwise interaction plot

By creating a selection of exactly two residues, and selecting the selection in the top bar, it is possible to produce a
plot showing the interaction occurring during an MD simulation (or in a multi-state structure) between the two residues.
In this plot different series represent different types of interaction occurring. In the $x$ axis the number of states
is represented, while in the $y$ axis there is the distance of interaction.

### Nodes interaction table

Clicking on this button will open a new window containing a table where all the residues of the selected structure that
are interacting are listed, with their frequency of interaction for each type of possible interaction. This is useful
to see for example if a residue is involved in a certain type of interaction, and the frequency of this interaction
(when the structure has multiple states).

The rows of the table can be selected in order to create a new selection (`sele_rows`) in PyMOL with the selected
residues.
The selection can be expanded by clicking on multiple rows. To reset the selection one can delete it
from PyMOL and then restart to select new rows.

### Color nodes by interaction frequency

This option lets you color the residues of the selected object based on the frequency of interaction of a certain type.
The coloring is done using a heatmap, where the residues with the highest frequency are colored in blue, while the
residues with the lowest frequency are colored in white.
The frequency is computed on the number of states that a residue present the selected type of interaction over the
total number of states.

Select the interaction of interest and then click on `Color nodes` to color the nodes in the structure.

## Edges

<img align="right" src="https://github.com/BioComputingUP/ring-pymol/blob/main/doc_imgs/edges_tab.png" width="400" />


### Interaction plots

The following two graphs are intended for giving a quick overview of the interactions occurring in the structure.

#### Chain interactions

This graph shows the interactions occurring between the different chains of the structure. The nodes of the graph are
the chains, while the edges are the interactions between the chains.

#### Secondary structure interactions

This graph shows the interactions occurring between the different secondary structure elements of the protein.
The nodes of the graph are the secondary structure elements, identified with $\alpha$ helices and $\beta$ strands.
The numbering of these elements is given starting from the N-terminus of the protein.
The edges are the interactions between the secondary structure elements.

### Probabilistic interchain residue contact map

This heatmap represents the probability of interaction between residues of different chains. The probability is computed
as the number of states in which the two residues are interacting over the total number of states.
The user can select different types of interactions using the drop-down menu. Showing `all` interactions will also show
intrachain interactions probabilities. Moreover, with `all` interactions, the probability of interaction between two
residues is computed as the number of any type of interaction between the two residues over the total number of states.
The heatmap can be zoomed and panned using the controls in the top bar, this can be useful to concentrate the plot in a
specific region (e.g. chain A interactions with chain B).

### Pairwise interaction correlation analysis

Correlation analysis can be performed by the plugin on the results of RING, to study correlations between contacts found
in a multi-state structure. Indeed, the correlation that the plugin computes is a correlation of the contacts over the
time variable. It is interesting to see if some contacts are in correlation over time because this can be a clear signal
of an allostery mechanism that is present in the protein of study, especially if the two contacts are located in
different regions in the protein.

With correlation one can see if two contacts are present in the structure at the same time for a repeated number of
times, or, if they anti-correlate, they are present most of the times alternatively. The plugin computes the correlation
matrix given the contact maps produced by RING, and produce a table that summarize the results.

For this analysis different settings for the creation and filter of the correlation matrix are available. One important
thing is to limit the number of spurious contacts by setting a minimum frequency of contact, and at the same time
removing the ones that are constantly present in the structure. This limits the number of results that would have small
significance. Once the correlation matrix is produced more filters can be applied to it, removing points where the
correlation coefficient is not high or low enough, or filtering on the p-value of the correlation. For further reading
on how the coefficient is computed and what the p-value is please refer
to [[https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html]]

The results of the calculation is a table composed by various column, from left to right we find:

- The first edge composed by the two residue in contact
- The frequency of the first edge in the multi-state structure, for the indicated type
- The type of interaction of the first **and** second edge, when the interaction type is *ALL* this means that all the
  interactions between the two edges were taken in consideration to compute the correlation value and p-value.
- The second edge composed by the two residue in contact
- The frequency of the second edge in the multi-state structure, for the indicated type
- The correlation value of the two edges
- The p-value of the two edges

Rows of the table can be filtered on all the columns, multiple additive filters can be set using the space as separator.
So if one wants to filter on rows that contains as part of edge_1 or edge_2 the chain A and have a correlation value of
0.8 for HBOND interactions can write: `A/ 0.8 HBOND`

Rows can also be selected (with multi-selection active, with `↑Shift` or `ctrl` ), and by pressing on
the `Visualize selected` button the two selected edges (if only one row selected) will be created in the PyMOL
interface, and two selections will be created containing the residues of edge_1 and edge_2. This has been done to
highlight the correlating interactions, that can be further analyzed with other features of the plugin, such as the
residue pair interaction plot on the two edges to confirm that the correlation or anti-correlation is present.

## Clustering

When dealing with large multi-state structures like molecular dynamics simulations it can be helpful to reduce the
number of states in the structure to better analyze some feature of the simulation. Moreover, with clustering one can
see if there is some kind of pattern in the simulation, and some interesting to study conformational states are emerging
during the simulation.

### Calculation of the hierarchical clustering

The plugin provides a simple way to perform clustering analysis on the structures loaded into PyMOL. The clustering that
the plugin provides is a hierarchical clustering based on RMSD distances calculated between all the states $(n\times n)$.
By default the clustering is done only on the $C\alpha$ atoms, so it can be faster to compute, but if it is
necessary one can change it taking in consideration all the atoms in the structure.

The clustering method to compute the linkage matrix can be changed, and it can be one of the ones described
here: [[https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.linkage.html]]

The clustering will be computed on demand, when the user wants to get one of the two plots to visualize the clustering
or wants to generate a new object with the representative states of the clustering. Once the hierarchical clustering is
computed, the hierarchical tree can be cut in two ways, by RMSD value or by number of desired clusters. Different cuts
produce different results, that can be confronted with the two proposed visualizations.

### Clustering visualizations

Two different plots can be produced with the results of the clustering, giving the user an idea of the distribution of
the clusters, their densities and separations.

The first plot is the Hierarchical Clustering Plot, which shows the hierarchical tree of the computed clustering,
relative to the cut that the user selected. In the **x** axis the labels are composed by **cluster representative -(#
states in cluster)**, where the cluster representative is the state that has the lower sum of distances between all the
other states in the same cluster.

The second plot represent each state individually as a cell, and a color is assigned to it based on the membership
cluster. This can show if there are stable conformation during the simulation, and if some conformation is repeated
during time. Moreover, each cluster is represented by a color, and to that color the representative state of that
cluster is associated. The user can interact with plot by positioning the mouse over a cell, and a label will appear,
showing the state number of the selected cell and the relative cluster representative.

Once the appropriate number of cluster is selected (via RMSD or explicitly), the user can press the "Create object"
button. This will extract the representative cluster states and stitch them together in a new PyMOL object. This new
object can be used for further analysis with other features of the plugin.

### Create object

Clicking on this button will apply the previously selected clustering and will create a new object with only the
clustering representative states of the original object.

## Example

The plugin can be tested with the following example:

1. Download the multi-state structure 2H9R from PDBe-KB
    - Type `fetch 2h9r` in the PyMOL command line
2. Load the plugin in PyMOL
    - `Plugin` $\rightarrow$ `Ring plugin` or type in the command line `ring_plugin`
3. Now the plugin should be loaded, and in its top bar there should be already selected the PyMOL object 2h9r, the
   structure that you previously loaded.
4. Now you can execute RING with the button `Execute RING`
    - This will run the RING executable (if present) on the selected object, or it will try to execute RING on the
      selected structure on a web server using the APIs.
5. Once the results are ready they will be parsed and visualized on the structure in the PyMOL interface.

<p align="center">
    <img height="400" src="https://github.com/BioComputingUP/ring-pymol/blob/main/doc_imgs/edges.png" width="650"/>
</p>


6. Now the edges can be filtered based on the type of interaction, frequency, and all the various tools can be used.
   E.g. we can see the `probabilistic interchain residue contact map` of the $\pi-\pi$ stack interactions:

   <p align="center">
       <img height="400" src="https://github.com/BioComputingUP/ring-pymol/blob/main/doc_imgs/contact_map.png" width="650"/>
   </p>

7. Finally, we can also try to cluster a multi-state object, with a RMSD-based clustering. We can for example set a
   threshold criterion on the RMSD value for cutting the hierarchical clustering, yielding a certain number of clusters.
   Otherwise, one can select the exact number of clusters, and the RMSD value for the cut will be calculated
   automatically. One example is the following, were we set a RMSD cut value of 3.5Å, yielding 5 different
   clusters:

   <p align="center">
       <img height="400" src="https://github.com/BioComputingUP/ring-pymol/blob/main/doc_imgs/clusters.png" width="650"/>
   </p>