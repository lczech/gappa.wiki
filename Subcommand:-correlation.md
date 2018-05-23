Calculate the Edge Correlation of samples and metadata features.

Usage: `./bin/gappa analyze correlation [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT ... (REQUIRED)</code><br> List of jplace files or directories to process. For directories, only files with the extension .jplace are processed.</td></tr>
<tr><td><code>--metadata-file</code></td><td><strong>Required.</strong> <code>TEXT (REQUIRED)</code><br> Csv file with the metadata columns to use.</td></tr>
<tr><td><code>--metadata-fields</code></td><td> <code>TEXT</code><br> Metadata fields to use, separated by commata. If not provided, all are used.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--mass-norm</code></td><td><strong>Required.</strong> <code>TEXT in {absolute,relative}=absolute (REQUIRED)</code><br> Set the per-sample normalization method. 'absolute' does not change the masses, while 'relative' normalizes them to a total mass of 1 per input jplace sample.</td></tr>
<tr><td><code>--point-mass</code></td><td> Treat every pquery as a point mass concentrated on the highest-weight placement.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> Set the multiplicity of each pquery to 1.</td></tr>
<tr><td><code>--edge-values</code></td><td> <code>TEXT in {both,imbalances,masses}=both</code><br> Values per edge used to calculate the correlation.</td></tr>
<tr><td><code>--method</code></td><td> <code>TEXT in {all,pearson,spearman}=all</code><br> Method of correlation.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Color</th></tr></thead>
<tbody>
<tr><td><code>--color-list</code></td><td> <code>TEXT=spectral</code><br> List of colors to use for the palette. Can either be the name of a color list, a file containing one color per line, or an actual list of colors.</td></tr>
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
<tr><td><code>--tree-file-prefix</code></td><td> <code>TEXT=correlation_</code><br> File prefix for tree files</td></tr>
</tbody>
</table>

## Description

The command takes a set of `jplace` files (called samples), as well as a table containing metadata features for each sample. It then calculates and visualizes the Edge Correlation with the metadata features per edge of the reference tree. The files need to have the same reference tree.

Edge Correlation is explained and evaluated in detail in our article (in preparation). The following figure and its caption are an example adapted from this article:

![Correlation Trees.](https://github.com/lczech/gappa/blob/master/doc/png/analyze_correlation.png?raw=true)
