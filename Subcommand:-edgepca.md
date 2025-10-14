Perform Edge PCA (Principal Component Analysis) for a set of samples.

Usage: `gappa analyze edgepca [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--kappa</code></td><td> <code>FLOAT=1</code><br> Exponent for scaling between weighted and unweighted splitification.</td></tr>
<tr><td><code>--epsilon</code></td><td> <code>FLOAT=1e-05</code><br> Epsilon to use to determine if a split matrix’s column is constant for filtering. Set to a negative value to deavtivate constant columnn filtering.</td></tr>
<tr><td><code>--components</code></td><td> <code>UINT=5</code><br> Number of principal coordinates to calculate. Use 0 to calculate all possible coordinates.</td></tr>
<tr><td><code>--point-mass</code></td><td> <code>FLAG</code><br> Treat every pquery as a point mass concentrated on the highest-weight placement. In other words, ignore all but the most likely placement location (the one with the highest LWR), and set its LWR to 1.0.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. For phylogenetic placement, the multiplicity is the equivalent of read abundances. This flag hence ignores the read abundances, treating each pquery as a singleton.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=spectral</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual comma-separated list of colors. Colors can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
<tr><td><code>--reverse-color-list</code></td><td> <code>FLAG</code><br> If set, the order of colors of the <code>--color-list</code> is reversed.</td></tr>
<tr><td><code>--mask-color</code></td><td> <code>TEXT=#dfdfdf</code><br> Color used to indicate masked or invalid values, such as infinities or NaNs. Color can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--write-newick-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a Newick file. This format cannot store color information.</td></tr>
<tr><td><code>--write-nexus-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a Nexus file. This can for example be opened in FigTree.</td></tr>
<tr><td><code>--write-phyloxml-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a Phyloxml file. This can for example be used in Archaeopteryx.</td></tr>
<tr><td><code>--write-svg-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a SVG file. This gives a file for vector graphics editors.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Newick Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--newick-tree-branch-length-precision</code></td><td> <code>INT=6 Needs: --write-newick-tree</code><br> Number of digits to print for branch lengths in Newick format.</td></tr>
<tr><td><code>--newick-tree-quote-invalid-chars</code></td><td> <code>FLAG  Needs: --write-newick-tree</code><br> If set, node labels that contain characters that are invalid in the Newick format (i.e., spaces and <code>:;()[],{}</code>) are put into quotation marks. If not set (default), these characters are instead replaced by underscores, which changes the names, but works better with most downstream tools.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Svg Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--svg-tree-shape</code></td><td> <code>TEXT:{circular,rectangular}=circular Needs: --write-svg-tree</code><br> Shape of the tree.</td></tr>
<tr><td><code>--svg-tree-type</code></td><td> <code>TEXT:{cladogram,phylogram}=cladogram Needs: --write-svg-tree</code><br> Type of the tree, either using branch lengths (<code>phylogram</code>), or not (<code>cladogram</code>).</td></tr>
<tr><td><code>--svg-tree-stroke-width</code></td><td> <code>FLOAT=5 Needs: --write-svg-tree</code><br> Svg stroke width for the branches of the tree.</td></tr>
<tr><td><code>--svg-tree-ladderize</code></td><td> <code>FLAG  Needs: --write-svg-tree</code><br> If set, the tree is ladderized.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Global Options</th></tr></thead>
<tbody>
<tr><td><code>--allow-file-overwriting</code></td><td> <code>FLAG</code><br> Allow to overwrite existing output files instead of aborting the command.</td></tr>
<tr><td><code>--verbose</code></td><td> <code>FLAG</code><br> Produce more verbose output.</td></tr>
<tr><td><code>--threads</code></td><td> <code>UINT</code><br> Number of threads to use for calculations.</td></tr>
<tr><td><code>--log-file</code></td><td> <code>TEXT</code><br> Write all output to a log file, in addition to standard output to the terminal.</td></tr>
</tbody>
</table>

## Description

Performs [Edge PCA](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0056859). The command is a re-implementation of [`guppy epca`](http://matsen.github.io/pplacer/generated_rst/guppy_epca.html), see there for more details.

## Details

Edge PCA is an analysis method for phylogenetic placement data that reveals consistent differences between samples (`jplace` files). It uses the imbalance of placements across the edges of tree, which allows to find differences in placements that may be close in the tree.

### Output Files

Similar to guppy, the command produces two tables that contain the result of the analysis. The `projection.csv` table contains the `jplace` samples projected into principal coordinate space, and the `transformation.csv` table lists the top eigenvalues (first column) and their corresponding eigenvectors (remaining columns).

Furthermore, we split the `transformation` table here, for post-processing convenience. The `eigenvalues.csv` table just contains the eigenvalues, while the `eigenvectors.csv` contains the eigenvectors across all edges that were used in the PCA computation.

The correspondence of eigenvectors to edges is a bit tricky: Only the inner edges of the tree (the ones not leading to leaf nodes) have a meaningful edge imbalance value (which is the value used for computing the PCA). Furthermore, some inner edges might have a constant imbalance value, for instance, if no sequences had any placement stored in the outer branches of an edge. In that case, we filter out these edges before computing the PCA as well, as they are not meaningful and might lead to numerical issues if retained.

Hence, for the correspondence between the (inner, non-constant imbalance) edges and the eigenvector components of the PCA, we need some extra work. The `edge_indices.newick` tree contains an annotated tree with inner nodes labeled according to the edge index. This edge index is the first column in `eigenvectors.csv`, making it possible to link the two. Note that we label the nodes in that file, and not the edges, as the Newick file format does not support the latter; see [here](https://doi.org/10.1093/molbev/msx055) for this shortcoming of the Newick file format, and resulting issues. You can for example use [Dendroscope](https://doi.org/10.1186/1471-2105-8-460) to examine the newick file, or use some programmatic way.

Furthermore, we produce separate Newick files for each PCA component, named `eigenvector_*.newick`. These are in NHX format, and annotate the components of the eigenvectors onto the edges, using `0.0` for leaf edges and those that were filtered out for the PCA. They can for example be displayed by [iTOL](https://itol.embl.de/); search for NHX in the iTOL help to see how those values can be displayed.

### Plotting and Analysis

The principal components projection of the samples can be plotted and for example colored according to some per-sample metadata feature, in order to reveal dependencies between the placements of a samples and its metadata:

![First two Edge PCA components projected.](https://github.com/lczech/gappa/blob/master/doc/png/analyze_edgepca_plot.png?raw=true)

Furthermore, if the `--write-...-tree` options are used, the principal components are visualized on the tree:

![First two Edge PCA component trees.](https://github.com/lczech/gappa/blob/master/doc/png/analyze_edgepca_trees.png?raw=true)

These trees allow to interpret how the plot above separates samples; that is, they show which edges contribute most to distinguish samples from each other. These trees can also be re-created using the annotated `eigenvector_*.newick`, so that instead of colors, some other way of visualization can be used.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)

> Frederick Matsen, Steven Evans.
> **Edge Principal Components and Squash Clustering: Using the Special Structure of Phylogenetic Placement Data for Sample Comparison.**
> *PLOS ONE*, 2013.
> doi:[10.1371/journal.pone.0056859](https://doi.org/10.1371/journal.pone.0056859)
