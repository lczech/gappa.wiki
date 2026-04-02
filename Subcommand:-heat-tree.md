Make a tree with edges colored according to the placement mass of the samples.

Usage: `gappa examine heat-tree [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--mass-norm</code></td><td> <code>TEXT:{absolute,relative}=absolute</code><br> Set the per-sample normalization method. With <code>absolute</code>, the total mass is not changed, so that input jplace samples with more pqueries (more placed sequences) have a higher influence on the result. With <code>relative</code>, the total mass of each sample is normalized to 1.0, so that each sample has the same influence on the result, independent of its number of sequences and their abundances.</td></tr>
<tr><td><code>--point-mass</code></td><td> <code>FLAG</code><br> Treat every pquery as a point mass concentrated on the highest-weight placement. In other words, ignore all but the most likely placement location (the one with the highest LWR), and set its LWR to 1.0.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. For phylogenetic placement, the multiplicity is the equivalent of read abundances. This flag hence ignores the read abundances, treating each pquery as a singleton.</td></tr>
<tr><td><code>--add-edge-nums</code></td><td> <code>FLAG</code><br> If set, the <code>edge_num</code> value (as defined in the jplace format) is added as a prefix to the node names at the distal end of each edge in the output tree. This can help to understand where placements and branches are, by connecting raw jplace information with the tree visualization.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=BuPuBk</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual comma-separated list of colors. Colors can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
<tr><td><code>--reverse-color-list</code></td><td> <code>FLAG</code><br> If set, the order of colors of the <code>--color-list</code> is reversed.</td></tr>
<tr><td><code>--under-color</code></td><td> <code>TEXT=#ff00ff</code><br> Color used to indicate values below the min value. Color can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
<tr><td><code>--clip-under</code></td><td> <code>FLAG</code><br> Clip (i.e., clamp) values less than min to be inside <code>[ min, max ]</code>, by setting values that are too low to the specified min value. If set, <code>--under-color</code> is not used to indicate values out of range.</td></tr>
<tr><td><code>--over-color</code></td><td> <code>TEXT=#00ffff</code><br> Color used to indicate values above the max value. Color can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
<tr><td><code>--clip-over</code></td><td> <code>FLAG</code><br> Clip (i.e., clamp) values greater than max to be inside <code>[ min, max ]</code>, by setting values that are too high to the specified max value. If set, <code>--over-color</code> is not used to indicate values out of range.</td></tr>
<tr><td><code>--clip</code></td><td> <code>FLAG</code><br> Clip (i.e., clamp) values to be inside <code>[ min, max ]</code>, by setting values outside of that interval to the nearest boundary of it. This option is a shortcut to set <code>--clip-under</code> and <code>--clip-over</code> at once.</td></tr>
<tr><td><code>--mask-color</code></td><td> <code>TEXT=#ffff00</code><br> Color used to indicate masked or invalid values, such as infinities or NaNs. Color can be specified in the format <code>#rrggbb</code> using hex values, or by web color names.</td></tr>
<tr><td><code>--log-scaling</code></td><td> <code>FLAG</code><br> If set, the sequential color list is logarithmically scaled instead of linearily.</td></tr>
<tr><td><code>--min-value</code></td><td> <code>FLOAT=0</code><br> Minimum value that is represented by the color scale. If not set, the minimum value of the data is used.</td></tr>
<tr><td><code>--max-value</code></td><td> <code>FLOAT=1</code><br> Maximum value that is represented by the color scale. If not set, the maximum value of the data is used.</td></tr>
<tr><td><code>--mask-value</code></td><td> <code>FLOAT=nan</code><br> Mask value that identifies invalid values (in addition to infinities and NaN values, which are always considered invalid, and hence always masked). Value of the data that compare equal to the mask value are colored using --mask-color. This is meant as a simple means of filtering and visualizing invalid values. If not set, no masking value is applied.</td></tr>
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

The command takes one or more jplace files as input and visualizes the distribution of placements on the branches of the tree. It uses color coding to show how much placement mass there is per branch.

![Placements visualized by per-branch colors.](https://github.com/lczech/gappa/blob/master/doc/png/analyze_visualize_color.png?raw=true)

The tree shows the distribution of placements across the tree. That is, it sums the LWR per branch for all query sequences that have placement mass on that branch (theoretically, all of them have, but usually, jplace files only store the top `n` most likely locations). Note that this hence does _not_ correspond to an actual numer of sequences per branch - it is a distribution!

However, when using `--point-mass`, each query sequence is reduced to only its most likely placement location, and the LWR of that location is set to 1.0. Hence, when this flag is set, the heat-tree visualization produced here also corresponds to individual query sequences, with the downside of losing the uncertainty information contained in the placement distribution.

**Important remark:**
If multiple jplace files are provided as input, their combined placements are visualized. It is then critical to correctly set the `--mass-norm` option. If set to `absolute`, no normalization is performed per jplace file - thus, absolute abundances are shown. However, if set to `relative`, the placement mass in each input file is normalized to unit mass 1.0 first, thus showing relative abundances.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
