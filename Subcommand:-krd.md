Calcualte the pairwise Kantorovich-Rubinstein (KR) distance matrix between samples.

Usage: `gappa analyze krd [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension `.jplace[.gz]` are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--exponent</code></td><td> <code>FLOAT=1</code><br> Exponent for KR integration.</td></tr>
<tr><td><code>--normalize</code></td><td> Divide the KR distance by the tree length to get normalized values.</td></tr>
<tr><td><code>--point-mass</code></td><td> Treat every pquery as a point mass concentrated on the highest-weight placement.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> Set the multiplicity of each pquery to 1.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Matrix Output</th></tr></thead>
<tbody>
<tr><td><code>--krd-out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write krd files to</td></tr>
<tr><td><code>--krd-file-prefix</code></td><td> <code>TEXT</code><br> File prefix for krd files</td></tr>
<tr><td><code>--krd-file-suffix</code></td><td> <code>TEXT</code><br> File suffix for krd files</td></tr>
<tr><td><code>--krd-compress</code></td><td> If set, compress the krd files using gzip. Output file extensions are automatically extended by `.gz`.</td></tr>
<tr><td><code>--krd-matrix-format</code></td><td> <code>TEXT:{list,matrix,triangular}=matrix</code><br> Format of the output matrix file.</td></tr>
<tr><td><code>--omit-krd-matrix-labels</code></td><td> If set, the output matrix is written without column and row labels.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Global Options</th></tr></thead>
<tbody>
<tr><td><code>--allow-file-overwriting</code></td><td> Allow to overwrite existing output files instead of aborting the command.</td></tr>
<tr><td><code>--verbose</code></td><td> Produce more verbose output.</td></tr>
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
