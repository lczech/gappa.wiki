Create a random alignment with a given numer of sequences of a given length.

Usage: `gappa simulate random-alignment [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--sequence-count</code></td><td><strong>Required.</strong> <code>UINT=0</code><br> Number of sequences to create.</td></tr>
<tr><td><code>--sequence-length</code></td><td><strong>Required.</strong> <code>UINT=0</code><br> Length of the sequences to create.</td></tr>
<tr><td><code>--characters</code></td><td> <code>TEXT=-ACGT</code><br> Set of characters to use for the sequences.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. Using this option, the base name can be amended to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. Using this option, the base name can be amended to distinguish runs with different data.</td></tr>
<tr><td><code>--compress</code></td><td> <code>FLAG</code><br> If set, compress the output files using gzip. Output file extensions are automatically extended by <code>.gz</code>.</td></tr>
<tr><td><code>--write-fasta</code></td><td> <code>FLAG</code><br> Write sequences to a fasta file.</td></tr>
<tr><td><code>--write-strict-phylip</code></td><td> <code>FLAG  Excludes: --write-relaxed-phylip</code><br> Write sequences to a strict phylip file.</td></tr>
<tr><td><code>--write-relaxed-phylip</code></td><td> <code>FLAG  Excludes: --write-strict-phylip</code><br> Write sequences to a relaxed phylip file.</td></tr>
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

The command creates a random alignment with a given number of sequences of a given length.
The sequences are named with simple letter combinations, going `a, ..., z, aa, ..., az, ba, ...`.
The characters in the alignment sequences are randmonly chosen from the provided character set.

At least one of the output format option flags `--write-fasta`, `--write-strict-phylip`,
and `--write-relaxed-phylip` has to be provided, but not both of the `phylip` formats at the same time.
The output files are named `random-alignment.fasta` and `random-alignment.phylip`, respectively,
potentially using the `--file-prefix` and `--file-suffix` if provided.

The differences between strict and relaxed phylip are as follows:
Strict phylip is the original specification, which uses exactly the first 10 characters of a line
to denote the name (filled with spaces if shorter), and requires the whole sequence to be in the rest
of the (potentially very long) line.
Relaxed phylip allows arbitrarily long names, separated by at least one white space from the actual sequence,
and the sequence can be broken down into multiple lines.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
