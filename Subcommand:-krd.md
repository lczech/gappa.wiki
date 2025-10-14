Calculate the pairwise Kantorovich-Rubinstein (KR) distance matrix between samples.

Usage: `gappa analyze krd [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--exponent</code></td><td> <code>FLOAT=1</code><br> Exponent for KR integration.</td></tr>
<tr><td><code>--normalize</code></td><td> <code>FLAG</code><br> Divide the KR distance by the tree length to get normalized values.</td></tr>
<tr><td><code>--point-mass</code></td><td> <code>FLAG</code><br> Treat every pquery as a point mass concentrated on the highest-weight placement. In other words, ignore all but the most likely placement location (the one with the highest LWR), and set its LWR to 1.0.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. For phylogenetic placement, the multiplicity is the equivalent of read abundances. This flag hence ignores the read abundances, treating each pquery as a singleton.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Matrix Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--compress</code></td><td> <code>FLAG</code><br> If set, compress the output files using gzip. Output file extensions are automatically extended by <code>.gz</code>.</td></tr>
<tr><td><code>--matrix-format</code></td><td> <code>TEXT:{list,matrix,triangular}=matrix</code><br> Format of the output matrix file.</td></tr>
<tr><td><code>--omit-matrix-labels</code></td><td> <code>FLAG</code><br> If set, the output matrix is written without column and row labels.</td></tr>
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

Calculates the Kantorovich-Rubinstein distance between a collection of `jplace` samples. The command is a re-implementation of [`guppy kr`](http://matsen.github.io/pplacer/generated_rst/guppy_kr.html), see there for more details.

## Details

The command reads in the `jplace` samples and calculates their pairwise KR distances. The result is printed to a symmetrical matrix by default, but can also be printed as a list or an upper triangular matrix.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)

> Steven Evans, Frederick Matsen.
> **The phylogenetic Kantorovich-Rubinstein metric for environmental sequence samples.**
> *Journal of the Royal Statistical Society*, 2012.
> doi:[10.1111/j.1467-9868.2011.01018.x](https://doi.org/10.1111/j.1467-9868.2011.01018.x)
