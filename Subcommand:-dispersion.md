Calculate the Edge Dispersion between samples.

Usage: `gappa analyze dispersion [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--mass-norm</code></td><td><strong>Required.</strong> <code>TEXT:{absolute,relative}=absolute</code><br> Set the per-sample normalization method. With <code>absolute</code>, the total mass is not changed, so that input jplace samples with more pqueries (more placed sequences) have a higher influence on the result. With <code>relative</code>, the total mass of each sample is normalized to 1.0, so that each sample has the same influence on the result, independent of its number of sequences and their abundances.</td></tr>
<tr><td><code>--point-mass</code></td><td> <code>FLAG</code><br> Treat every pquery as a point mass concentrated on the highest-weight placement. In other words, ignore all but the most likely placement location (the one with the highest LWR), and set its LWR to 1.0.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. For phylogenetic placement, the multiplicity is the equivalent of read abundances. This flag hence ignores the read abundances, treating each pquery as a singleton.</td></tr>
<tr><td><code>--edge-values</code></td><td> <code>TEXT:{both,imbalances,masses}=both</code><br> Values per edge used to calculate the dispersion. Using <code>masses</code> focuses on per-branch dispersion, while using <code>imbalances</code> focuses on per-clade dispersion; see the paper for details.</td></tr>
<tr><td><code>--method</code></td><td> <code>TEXT:{all,cv,cv-log,sd,sd-log,var,var-log,vmr,vmr-log}=all</code><br> Method of dispersion. Either <code>all</code> (as far as they are applicable), or any of: coefficient of variation (<code>cv</code>, standard deviation divided by mean), coefficient of variation log-scaled (<code>cv-log</code>), standard deviation (<code>sd</code>), standard deviation log-scaled (<code>sd-log</code>)variance (<code>var</code>), variance log-scaled (<code>var-log</code>), variance to mean ratio (<code>vmr</code>, also called Index of Dispersion), variance to mean ratio log-scaled (<code>vmr-log</code>). It typically is useful to use <code>all</code>, in order to spot all patterns that can emerge from this method.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=viridis</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual comma-separated list of colors. Colors can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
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

The command takes a set of `jplace` files, and calculates and visualizes the Edge Dispersion per edge of the reference tree. The files need to have the same reference tree.

Edge Dispersion is explained and evaluated in detail in our article (doi:[10.1371/journal.pone.0217050](https://doi.org/10.1371/journal.pone.0217050)). The following figure and its caption are an example adapted from this article:

<br>

![Dispersion Trees.](https://github.com/lczech/gappa/blob/master/doc/png/analyze_dispersion.png?raw=true)

<br>

The command is useful as a first exploratory tool to detect placement heterogeneity across samples. Subfigure (a) shows the standard deviation of the edge masses, without any further processing. One outlier (marked with an arrow) dominates the variances, which hides the values on most other edges. Thus, in subfigure (b), we used logarithmic scaling, which reveals more details on the edges with lower placement mass variance.
Subfigure (c) shows the Index of Dispersion of the edge masses, that is, the variance normalized by the mean. That means, edges with a higher number of placements can also have a higher variance. The subfigure again uses a logarithmic scale because of the outlier. The subfigure reveals more details on edges that exhibit a lower variance, which are shown in medium green colors. Lastly, subfigure (d) shows the variance of edge imbalances (instead of edge masses), and thus reveals information about whole clades of the tree.

## Details

By default, the command creates dispersion trees using all valid combinations of variants of the method. The following two options change this behavior.

### Edge Masses and Imbalances (`--edge-values`)

Controls whether to use masses or imbalances. By default, trees using both of them are crated. Using masses highlights the dispersion on single edges, while using imbalances considers whole clades. See the article for details on the differences between these two variants.

### Dispersion Method (`--method`)

Controls which method of dispersion is used for the visualization. By default, all valid ones are used, that is, trees for each of them are created.

When using edge masses (see `--edge-values`), the per-branch values can be scaled and normalized in different ways: Simple variance (`var`) or standard deviation (`sd`), coefficient of variation (`cv`, that is, standard deviation divided by mean), or variance to mean ratio (`vmr`, also called the Index of Dispersion), and the logarithmically scaled versions of these (`var-log`, `sd-log`, `cv-log`, and `vmr-log`).

When using edge imbalances however, only the variance and standard deviation are valid methods. This is because imbalances are not zero-based values, so dividing by mean is not a reasonable operation.

### Normalization (`--mass-norm`)

As the command is meant to show differences in a set of `jplace` samples files, it is important how those are normalized. Thus, the option is required.

If using `--mass-norm relative`, each sample (that is, each input `jplace` file) is normalized to unit mass 1.0, so that they all contribute equally to the result. Hence, the dispersion is measured relatively. That is, a branch exhibits a high dispersion if samples differ in the relative amount of placements on that branch (or in the clade, for imbalances) compared to the other placements in that sample.

On the other hand, if `--mass-norm absolute` is specified, the samples are not normalized. Thus, dispersion is measured absolutely. Branches then exhibit a high dispersion, if samples differ in the absolute number of placements on that branch (or clade). This can vastly differ from the normalized result, as the dispersion then depends on the total number of pqueries in each sample - which in turn depend on things like amplification bias, rarefaction, and other factors that can change the total number of sequences per sample.

The decision whether to use relative or absolute abundances depends on the use case and what each sample represents. See our article for details.

<!--
Example to run both:
${GAPPA} analyze dispersion --jplace-path ${SAMPLES} --write-svg-tree --svg-tree-ladderize --out-dir ${BASEDIR}/dispersion/ --tree-file-prefix disp_rel_ --mass-norm relative
${GAPPA} analyze dispersion --jplace-path ${SAMPLES} --write-svg-tree --svg-tree-ladderize --out-dir ${BASEDIR}/dispersion/ --tree-file-prefix disp_abs_ --mass-norm absolute

Caveat: imbalances basically only makes sense with relative masses... should mention that!
-->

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
