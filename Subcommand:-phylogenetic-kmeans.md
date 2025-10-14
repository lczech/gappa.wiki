Run Phylogenetic k-means clustering on a set of samples.

Usage: `gappa analyze phylogenetic-kmeans [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--k</code></td><td><strong>Required.</strong> <code>TEXT</code><br> Number of clusters to find. Can be a comma-separated list of multiple values or ranges for k, such as <code>"1-5,8,10,12"</code></td></tr>
<tr><td><code>--write-overview-file</code></td><td> <code>FLAG</code><br> If provided, a table file is written that summarizes the average distance and variance of the clusters for each k. Useful for elbow plots.</td></tr>
<tr><td><code>--point-mass</code></td><td> <code>FLAG</code><br> Treat every pquery as a point mass concentrated on the highest-weight placement. In other words, ignore all but the most likely placement location (the one with the highest LWR), and set its LWR to 1.0.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. For phylogenetic placement, the multiplicity is the equivalent of read abundances. This flag hence ignores the read abundances, treating each pquery as a singleton.</td></tr>
<tr><td><code>--bins</code></td><td> <code>UINT=0</code><br> Bin the masses per-branch in order to save time and memory, with only minor differences in the cluster assignments. Default is 0, that is, no binning. If set, we recommend to use 50 bins or more.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=BuPuBk</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual comma-separated list of colors. Colors can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
<tr><td><code>--reverse-color-list</code></td><td> <code>FLAG</code><br> If set, the order of colors of the <code>--color-list</code> is reversed.</td></tr>
<tr><td><code>--log-scaling</code></td><td> <code>FLAG</code><br> If set, the sequential color list is logarithmically scaled instead of linearily.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT=pkmeans_</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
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

The command runs a Phylogenetic k-means clustering on a set of `jplace` files (called samples). The aim is to group samples that are similar to each other regarding the Phylogenetic KR distance. This is for example useful to find structure in a set of samples from different locations or points in time.

## Details

### Values for `k`

It is often not obvious what the "natural" number of clusters of a set of samples is. To this end, it makes sense to try different values for `k` and explore how the clustering changes. Then, techniques like the Elbow Method can be used to estimate a reasonable number of clusters. See below for more on that.

To this end, the option `--k` accepts multiple values, separated by commas, as well as ranges of numbers, specified via a dash. This is similar to how specific pages can be selected in common software before printing.

Example: `--k 1-6,10,15`

### Output Format

For each specified `k`, the result of the clustering is written to an assignment table, which lists for each sample the cluster number it was grouped into, as we as the distance (Phylogenetic KR distance) from the sample to the centroid of the cluster. The cluster numbers are zero based, and thus span the range `[0, k-1]`.

### Centroid Trees

If furthermore an output tree format is specified (via one of the `---write-...-tree` options), the centroids of each cluster are visualized as mass trees. That is, the average mass distribution of all samples that were assigned to a cluster is calculated and visualized on the tree. This is useful to explore what each cluster represents - that is, how the samples were clustered.

### Multiple `k` and Overview File

If multiple values for `k` are specified (see above), the option `--write-overview-file` can be used to write an overview table that lists for each value of `k` the average distance and variance from each sample to its assigned cluster centroid. This table can directly be visualized to create plots such as the Elbow Method.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)

> Lucas Czech, Alexandros Stamatakis.
> **Scalable Methods for Analyzing and Visualizing Phylogenetic Placement of Metagenomic Samples.**
> *PLOS ONE*, 2019.
> doi:[10.1371/journal.pone.0217050](https://doi.org/10.1371/journal.pone.0217050)
