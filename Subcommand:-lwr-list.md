Print a list of all pqueries with their likelihood weight ratios (LWRs).

Usage: `gappa examine lwr-list [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--num-lwrs</code></td><td> <code>UINT=5</code><br> Number of LWR columns to print. That is, how many of the LWRs per pquery to output (most likely, second most likely, etc). If set to 0, all LWRs of each pquery are printed; as that can differ between pqueries though, the output won't be a proper table any more.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. Using this option, the base name can be amended to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. Using this option, the base name can be amended to distinguish runs with different data.</td></tr>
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

The command is a very simply tool to extract the likelihood weight ratios (LWRs)
of all pqueries in a set of `jplace` samples.
It turns the input into table formats to be used for further analysis,
with each pquery listed in a row.

## Details

The resulting comma-separated `lwr-list.csv` table contains the LWRs for each pquery of each sample.
The table contains several columns:
Sample name (using the input base file name), pquery name (one line for each name for pqueries with
multiple names), the weight (multiplicity) of the pquery, and the first LWR values of that pquery.
The number of values/columns being printed is controlled via `--num-lwrs`.

If the `--num-lwrs` value is set to 0, *all* LWRs per pquery are printed.
As each pquery can have a different number of LWR values stored in the input file,
this might result in a list that is no longer a table where each row has the same number of columns.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
