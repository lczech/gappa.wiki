Create a random tree with a given numer of leaf nodes.

Usage: `gappa prepare random-tree [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--leaf-count</code></td><td><strong>Required.</strong> <code>UINT</code><br> Number of leaf nodes (taxa) to create.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files</td></tr>
</tbody>
</table>

## Description

The command creates a random tree with a given number of leaf nodes (taxa).
The taxa are named with simple letter combinations, going `a, ..., z, aa, ..., az, ba, ...`,
and are randomly distributed over the tree.
The branch lengths are randomly chosen in the unit interval.

The output file is `random-tree.newick`, potentially using the `--file-prefix` if provided.
