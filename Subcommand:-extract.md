Extract placements from clades of the tree and write per-clade jplace files.

Usage: `gappa prepare extract [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Options</th></tr></thead>
<tbody>
<tr><td><code>--clade-list-file</code></td><td><strong>Required.</strong> <code>TEXT</code><br> File containing a tab-separated list of taxon to clade mapping.</td></tr>
<tr><td><code>--threshold</code></td><td> <code>FLOAT=0.95</code><br> Threshold of how much placement mass needs to be in a clade for extracting a pquery.</td></tr>
<tr><td><code>--color-tree-file</code></td><td> <code>TEXT</code><br> If a path is provided, an svg file with a tree colored by clades is written.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Jplace Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT ...</code><br> List of jplace files or directories to process. For directories, only files with the extension .jplace are processed.</td></tr>
<tr><td><code>--point-mass</code></td><td> Treat every pquery as a point mass concentrated on the highest-weight placement.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Sequence Input</th></tr></thead>
<tbody>
<tr><td><code>--fasta-path</code></td><td> <code>TEXT ...</code><br> List of fasta files or directories to process. For directories, only files with the extension .(fasta|fas|fsa|fna|ffn|faa|frn) are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--samples-out-dir</code></td><td> <code>TEXT=samples</code><br> Directory to write samples files to</td></tr>
<tr><td><code>--sequences-out-dir</code></td><td> <code>TEXT=sequences</code><br> Directory to write sequences files to</td></tr>
</tbody>
</table>

## Description



