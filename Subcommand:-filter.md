Filter jplace files according to some criteria, that is, remove all queries and/or placement locations that do not pass the provided filter(s).

Usage: `gappa edit filter [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Placement Filters</th></tr></thead>
<tbody>
<tr><td><code>--normalize-before</code></td><td> <code>FLAG</code><br> Before filtering placements, normalize the initial placement masses (likelihood weight ratios) by proportially scaling them so that they sum to one per pquery. </td></tr>
<tr><td><code>--min-accumulated-mass</code></td><td> <code>FLOAT:FLOAT in [0 - 1]=0</code><br> Only keep the most likely placements per query so that their accumulated mass is above the given minimum value.</td></tr>
<tr><td><code>--min-mass-threshold</code></td><td> <code>FLOAT:FLOAT in [0 - 1]=0</code><br> Only keep those placements per query whose mass is above the given minimum threshold.</td></tr>
<tr><td><code>--max-n-placements</code></td><td> <code>UINT=0</code><br> Only keep the n most likely placements per query.</td></tr>
<tr><td><code>--min-pendant-len</code></td><td> <code>FLOAT=0</code><br> Only keep placements with at least the given pendant length.</td></tr>
<tr><td><code>--max-pendant-len</code></td><td> <code>FLOAT=0</code><br> Only keep placements with at most the given pendant length.</td></tr>
<tr><td><code>--no-remove-empty</code></td><td> <code>FLAG</code><br> After filtering placements, there might be pqueries that do not have any placement locations remaining. By default, the whole pquery is removed in this case, as it is useless. However, if this flag is set, they are kept as empty pqueries with just their name.</td></tr>
<tr><td><code>--normalize-after</code></td><td> <code>FLAG</code><br> After filtering placements, normalize the remaining placement masses (likelihood weight ratios) by proportially scaling them so that they sum to one per pquery.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Name Filters</th></tr></thead>
<tbody>
<tr><td><code>--keep-names</code></td><td> <code>TEXT</code><br> Keep queries whose name matches the given names, which can be provided either as a regular expression (regex), or as a file with one name per line. Remove all others.</td></tr>
<tr><td><code>--remove-names</code></td><td> <code>TEXT</code><br> Remove queries whose name matches the given names, which can be provided either as a regular expression (regex), or as a file with one name per line. Keep all others.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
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

The command offers filtering for two aspects of jplace files:

  1. The placement locations, that is, individual placements within a pquery.
  2. The pquery names.

See below for details on each.
All filtering options can also be combined, and are executed on after another in the order that
is listed above; the order in which they are provided on the command line is not taken into account.

Note that when providing multiple jplace files as input (or a directory containing multiple jplace
files), the input files are merged prior to filtering. If instead filtering shall be applied
per file, simply call this command individually for each file.

## 1. Filtering by placement location

Each pquery (i.e., a placed sequence) can contain multiple placement locations, that is,
placements on multiple branches of the reference tree. Each of these locations is typically
annotated with a Likelihood Weight Ratio (LWR), which can be interpreted as a probability that the
placement on this branch is correct.
The placement locations can be filtered by their LWR, using several filtering options.

In theory, for a given pquery, the sum of all LWRs across all branches is 1.
However, to save storage, not all placement locations might be stored in a jplace file,
in which case the sum is lower than 1.
In order to have the remaining locations to sum to 1 again, we offer settings
for normalizing (proportially re-scale) the LWRs:

![Normalization of LWRs.](https://github.com/lczech/gappa/blob/master/doc/png/normalize.png?raw=true)

This can be applied before and/or after the filtering. Applying the normalization before of course
can change the effect of the thresholds provided for filtering, as the LWRs can change.
Applying it after is a simple way to ensure unit probability of each pquery;
this however hides the fact that not all probability mass is still represented
by the remaining placement locations.

## 2. Filtering by pquery names

Each sequence that is placed on the reference tree is stored in the jplace file using a name,
typically the name from the input fasta file used with the placement program.
This name can also be used for filtering, either as a list of names to keep or remove,
or as a [regular expression](https://en.wikipedia.org/wiki/Regular_expression) to match
all names to keep or remove.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
