Create a set of random phylogenetic placements on a given reference tree.

Usage: `gappa prepare random-placements [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--reference-tree</code></td><td><strong>Required.</strong> <code>TEXT</code><br> File containing a reference tree in newick format.</td></tr>
<tr><td><code>--pquery-count</code></td><td><strong>Required.</strong> <code>UINT</code><br> Number of pqueries to create.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files</td></tr>
</tbody>
</table>

## Description

The command creates a set of random phylogenetic placmeents on a given reference tree.
It generates as many pqueries as given by `--pquery-count`, named `pquery_n`,
with each having a random number of placements on nearby branches of a randomly chosen edge.

The output file is named `random-placements.jplace`, potentially using the `--file-prefix` if provided.
