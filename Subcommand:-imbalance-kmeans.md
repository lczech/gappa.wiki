Run Imbalance k-means clustering on a set of samples.

Usage: `gappa analyze imbalance-kmeans [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension `.jplace[.gz]` are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--k</code></td><td><strong>Required.</strong> <code>TEXT</code><br> Number of clusters to find. Can be a comma-separated list of multiple values or ranges for k, such as `"1-5,8,10,12"`</td></tr>
<tr><td><code>--write-overview-file</code></td><td> If provided, a table file is written that summarizes the average distance and variance of the clusters for each k. Useful for elbow plots.</td></tr>
<tr><td><code>--point-mass</code></td><td> Treat every pquery as a point mass concentrated on the highest-weight placement.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> Set the multiplicity of each pquery to 1.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=BuPuBk</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual list of colors.</td></tr>
<tr><td><code>--reverse-color-list</code></td><td> If set, the `--color-list` is reversed.</td></tr>
<tr><td><code>--log-scaling</code></td><td> If set, the sequential color list is logarithmically scaled instead of linearily.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT=ikmeans_</code><br> File prefix for output files</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--write-newick-tree</code></td><td> If set, the tree is written to a Newick file.</td></tr>
<tr><td><code>--write-nexus-tree</code></td><td> If set, the tree is written to a Nexus file.</td></tr>
<tr><td><code>--write-phyloxml-tree</code></td><td> If set, the tree is written to a Phyloxml file.</td></tr>
<tr><td><code>--write-svg-tree</code></td><td> If set, the tree is written to a Svg file.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Svg Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--svg-tree-shape</code></td><td> <code>TEXT:{circular,rectangular}=circular</code><br> Shape of the tree.</td></tr>
<tr><td><code>--svg-tree-type</code></td><td> <code>TEXT:{cladogram,phylogram}=cladogram</code><br> Type of the tree.</td></tr>
<tr><td><code>--svg-tree-stroke-width</code></td><td> <code>FLOAT=5</code><br> Svg stroke width for the branches of the tree.</td></tr>
<tr><td><code>--svg-tree-ladderize</code></td><td> If set, the tree is ladderized.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Global Options</th></tr></thead>
<tbody>
<tr><td><code>--allow-file-overwriting</code></td><td> Allow to overwrite existing output files instead of aborting the command.</td></tr>
<tr><td><code>--verbose</code></td><td> Produce more verbose output.</td></tr>
<tr><td><code>--threads</code></td><td> <code>UINT</code><br> Number of threads to use for calculations.</td></tr>
<tr><td><code>--log-file</code></td><td> <code>TEXT</code><br> Write all output to a log file, in addition to standard output to the terminal.</td></tr>
</tbody>
</table>

## Description

Imbalance k-means has almost the same usage as [Phylogenetic k-means](../wiki/Subcommand:-phylogenetic-kmeans). See there for details. The difference is in the distance measure being used, which is a simple Euclidean distance of the edge imbalances of the samples, instead of using the more involved Phylogenetic KR distance between samples.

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
