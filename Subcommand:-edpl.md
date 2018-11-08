Calcualte the Expected Distance between Placement Locations (EDPL) for all Pqueries.

Usage: `gappa analyze edpl [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT ...</code><br> List of jplace files or directories to process. For directories, only files with the extension .jplace are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--histogram-bins</code></td><td> <code>UINT=25</code><br> Number of histogram bins for binning the EDPL values.</td></tr>
<tr><td><code>--histogram-max</code></td><td> <code>FLOAT=-1</code><br> Maximum value to use in the histogram for binning the EDPL values. To use the maximal EDPL found in the samples, use a negative value (default).</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT=edpl_</code><br> File prefix for output files</td></tr>
</tbody>
</table>

## Description

Calculates the expected distance between placement locations (EDPL) for all pqueries in the given
samples.
The command is a re-implementation of [`guppy edpl`](http://matsen.github.io/pplacer/generated_rst/guppy_edpl.html), see there for more details.

## Details

The command produces two tables:

 * `list.csv`: A list of the EDPL for each pquery of each sample. The list contains three columns:
   Sample name (using the input file name), pquery name (one line for each name for pqueries with
   multiple names), and the EDPL value of that pquery.
 * `histogram.csv`: A summary histogram of the EDPL values. This can be used in spreadsheet
   tools to produce a graph that allows an overview of the values for easy assessment.

Using the settings `--histogram-bins` and `--histogram-max`, the histogram output can be refined.

## Citation

When using this method, please do not forget to cite

> F. A. Matsen, R. B. Kodner, and E. V. Armbrust,
> **"pplacer: linear time maximum-likelihood and Bayesian phylogenetic placement of sequences onto a fixed reference tree."**,
> *BMC Bioinformatics*, vol. 11, no. 1, p. 538, 2010,
> doi: [https://doi.org/10.1186/1471-2105-11-538](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-538)
