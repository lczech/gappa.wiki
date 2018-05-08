Calculate the Edge Dispersion between samples.

Usage: `./gappa analyze dispersion [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT ... (REQUIRED)</code><br> List of jplace files or directories to process. For directories, only files with the extension .jplace are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--edge-values</code></td><td> <code>TEXT in {both,imbalances,masses}=both</code><br> Values per edge used to calculate the dispersion.</td></tr>
<tr><td><code>--method</code></td><td> <code>TEXT in {all,cv,cv-log,var,var-log,vmr,vmr-log}=all</code><br> Method of dispersion. Either all (as far as they are applicable), or any of: coefficient of variation (cv, standard deviation divided by mean), coefficient of variation log-scaled (cv-log), variance (var), variance log-scaled (var-log), variance to mean ratio (vmr, Index of Dispersion), variance to mean ratio log-scaled (vmr-log).</td></tr>
<tr><td><code>--no-normalize</code></td><td> If set, the masses of the input files are not normalized. Then, each sample contributes as much as to the result as it has pqueries.</td></tr>
<tr><td><code>--point-mass</code></td><td> Treat every pquery as a point mass concentrated on the highest-weight placement.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=viridis</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual list of colors.</td></tr>
<tr><td><code>--reverse-color-list</code></td><td> If set, the --color-list is reversed.</td></tr>
<tr><td><code>--mask-color</code></td><td> <code>TEXT=#ffff00</code><br> Color used to indicate masked values.</td></tr>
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
<tr><td><code>--svg-tree-shape</code></td><td> <code>TEXT in {circular,rectangular}=circular</code><br> Shape of the tree.</td></tr>
<tr><td><code>--svg-tree-type</code></td><td> <code>TEXT in {cladogram,phylogram}=cladogram</code><br> Type of the tree.</td></tr>
<tr><td><code>--svg-tree-stroke-width</code></td><td> <code>FLOAT=5</code><br> Svg stroke width for the branches of the tree.</td></tr>
<tr><td><code>--svg-tree-ladderize</code></td><td> If set, the tree is ladderized.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--tree-file-prefix</code></td><td> <code>TEXT=dispersion_</code><br> File prefix for tree files</td></tr>
</tbody>
</table>

## Description

The command takes a set of `jplace` files, and calculates and visualizes the Edge Dispersion per edge of the reference tree. The files need to have the same reference tree.

Edge Dispersion is explained and evaluated in detail in our article (in preparation). The following figure and its caption are an example from this article:

![Dispersion Trees.](https://github.com/lczech/gappa/blob/master/doc/img/png/all_dispersions.png?raw=true)

The command is useful as a first exploratory tool to detect placement heterogeneity across samples. Subfigure (a) shows the variance of the edge masses, without any further processing. One outlier (marked with an arrow) dominates the variances, which hides the values on most other edges. Thus, in subfigure (b), we used logarithmic scaling, which reveals more details on the edges with lower placement mass variance. 
Subfigure (c) shows the Index of Dispersion of the edge masses, that is, the variance normalized by the mean. That means, edges with a higher number of placements can also have a higher variance. The subfigure again uses a logarithmic scale because of the outlier. The subfigure reveals more details on edges that exhibit a lower variance, which are shown in medium green colors. Lastly, subfigure (d) shows the variance of edge imbalances (instead of edge masses).

## Details

By default, the command creates dispersion trees using all valid combinations of variants of the method. The following two options change this behavior.

### Edge Masses and Imbalances (`--edge-values`)

Controls whether to use masses or imbalances. By default, trees using both of them are crated. Using masses highlights the dispersion on single edges, while using imbalances considers whole clades. <!-- See the paper for details on the differences between these two variants. -->

### Dispersion Method (`--method`)

Controls which method of dispersion is used for the visualization. By default, all valid ones are used, that is, trees for each of them are created.

When using edge masses (see `--edge-values`), the per-branch values can be scaled and normalized in different ways: Simple variance (`var`), coefficient of variation (`cv`, that is, standard deviation divided by mean), or
variance to mean ratio (`vmr`, also called the Index of Dispersion), and the logarithmically scaled versions of these (`var-log`, `cv-log`, and `vmr-log`).

When using edge imbalances however, only the variance is a valid method. This is because imbalances are not zero-based values, so dividing by mean is not a reasonable operation.

### Normalization (`--no-normalize`)

By default, each sample (that is, each input `jplace` file) is normalized so that they all contribute equally to the result. Hence, the dispersion is measured relatively. That is, a branch exhibits a high dispersion if samples differ in the relative amount of placements on that branch (or in the clade, for imbalances) compared to the other placements in that sample.

On the other hand, if `--no-normalize` is specified, the normalization step is skipped. Thus, dispersion is measured absolutely. Branches then exhibit a high dispersion, if samples differ in the absolute number of placements on that branch (or clade). This can vastly differ from the normalized result, as the dispersion then depends on the total number of pqueries in each sample - which in turn depend on things like amplification bias, rarefaction, and other factors that can change the total number of sequences per sample.