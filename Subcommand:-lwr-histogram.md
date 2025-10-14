Print a table with histograms of the likelihood weight ratios (LWRs) of all pqueries.

Usage: `gappa examine lwr-histogram [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. For phylogenetic placement, the multiplicity is the equivalent of read abundances. This flag hence ignores the read abundances, treating each pquery as a singleton.</td></tr>
<tr><td><code>--histogram-bins</code></td><td> <code>UINT=20</code><br> Number of histogram bins for binning the LWR values. This is the number of rows of the output table.</td></tr>
<tr><td><code>--num-lwrs</code></td><td> <code>UINT=5</code><br> Number of histograms to print. That is, how many of the LWRs per pquery to output (most likely, second most likely, etc), or in other words, how many LWR columns the output table should have.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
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

The command takes one or more `jplace` samples, and prints a histogram showing the
likelihood weight ratios (LWRs) of all pqueries, as shown below.

## Details

The command produces a histogram table that contains the `--num-lwrs` most likely
likelihood weight ratios (LWRs) of the pqueries (query sequences) in the input `jplace` files.
This can be used in spreadsheet tools to produce a graph that allows an overview of the LWRs
for easy assessment and quality control.
The output contains columns for the absolute values (summed multiplicities of all pqueries at
the particular bin), relative values (as percentages), as well as accumulated absolute and relative
values.

We provide an [R script to plot these histograms](https://github.com/lczech/gappa/blob/master/scripts/plot-lwr-histogram.R), which for example visualizes a histogram like this:

![Example of the LWR histograms for the first three most likely LWRs.](https://github.com/lczech/gappa/blob/master/doc/png/lwr-histogram-small.png?raw=true)

The histogram shows the percentage of the first, second, and third most likely placement.
The x-axis are likelihood weight ratios (always in the range 0.0 to 1.0), the y-axis shows how
many of the query sequences have their first, second and third most likely placement
at that LWR value. (More exactly, it shows the summed *multiplicities* of the pqueries.)

For example, the highest bin of `LWR.1` on the right hand side of the plot
indicates that ~20% of the query sequences have a first
(most likely) placement position at or above an LWR of 0.95. That is, these placements have a high
LWR and are hence placed with high certainty at their respective branches.

Note that the second most likely placement can never have a LWR of more than 1/2
(otherwise, it would be the most likely), the third most likely not more than 1/3
(otherwise, it would be the second most likely), and so forth.

See Supplementary Figure 14 of [Mahé *et al.*, *Nature Ecology and Evolution*, 2017](https://doi.org/10.1038/s41559-017-0091)
for an example of these histograms in practice.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
