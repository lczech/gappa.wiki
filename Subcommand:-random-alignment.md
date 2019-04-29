Create a random alignment with a given numer of sequences of a given length.

Usage: `gappa prepare random-alignment [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--sequence-count</code></td><td><strong>Required.</strong> <code>UINT</code><br> Number of sequences to create.</td></tr>
<tr><td><code>--sequence-length</code></td><td><strong>Required.</strong> <code>UINT</code><br> Length of the sequences to create.</td></tr>
<tr><td><code>--characters</code></td><td> <code>TEXT=-ACGT</code><br> Set of characters to use for the sequences.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files</td></tr>
<tr><td><code>--write-fasta</code></td><td> Write sequences to a fasta file.</td></tr>
<tr><td><code>--write-phylip</code></td><td> Write sequences to a phylip file.</td></tr>
</tbody>
</table>

## Description

The command creates a random alignment with a given number of sequences of a given length.
The sequences are named with simple letter combinations, going `a, ..., z, aa, ..., az, ba, ...`.
The characters in the alignment sequences are randmonly chosen from the provided character set.

At least one of the output format option flags `--write-fasta` and `--write-phylip` has to be provided.
The output files are named `random-alignment.fasta` and `random-alignment.phylip`, respectively,
potentially using the `--file-prefix` if provided.
