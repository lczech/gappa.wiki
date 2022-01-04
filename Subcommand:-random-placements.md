Create a set of random phylogenetic placements on a given reference tree.

Usage: `gappa simulate random-placements [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--reference-tree</code></td><td><strong>Required.</strong> <code>TEXT</code><br> File containing a reference tree in newick format.</td></tr>
<tr><td><code>--pquery-count</code></td><td><strong>Required.</strong> <code>UINT=0</code><br> Number of pqueries to create.</td></tr>
<tr><td><code>--subtree</code></td><td> <code>INT=-1</code><br> If given, only generate random placements in one of the subtrees of the root node. For example, if the root is a trifurcation, values 0-2 are allowed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. Using this option, the base name can be amended to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. Using this option, the base name can be amended to distinguish runs with different data.</td></tr>
<tr><td><code>--compress</code></td><td> <code>FLAG</code><br> If set, compress the output files using gzip. Output file extensions are automatically extended by <code>.gz</code>.</td></tr>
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

The command creates a set of random phylogenetic placmeents on a given reference tree.
It generates as many pqueries as given by `--pquery-count`, named `pquery_n`,
with each having a random number of placements on nearby branches of a randomly chosen edge.

The output file is named `random-placements.jplace`, potentially using the `--file-prefix` and
`--file-suffix` if provided.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
