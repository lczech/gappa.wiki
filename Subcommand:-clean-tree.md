Clean a tree in Newick format by removing parts that other parsers have difficulties with.

Usage: `gappa prepare clean-tree [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--tree-file</code></td><td><strong>Required.</strong> <code>TEXT:FILE</code><br> Tree file in Newick format.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--remove-inner-labels</code></td><td> <code>FLAG</code><br> Some Newick trees contain inner node labels, which can confuse some parsers. This option removes them.</td></tr>
<tr><td><code>--replace-invalid-chars</code></td><td> <code>FLAG</code><br> Replace invalid characters in node labels (<code> ,:;"()[]</code>) by underscores. The Newick format requires node labels to be wrapped in double quotation marks if they contain these characters, but many parsers cannot handle this. For such cases, replacing the characters can help.</td></tr>
<tr><td><code>--remove-comments-and-nhx</code></td><td> <code>FLAG</code><br> The Newick format allows for comments in square brackets <code>[]</code>, which are also often (mis-)used for ad-hoc and more established extensions such as the New Hampshire eXtended (NHX) format <code>[&&NHX:key=value:...]</code>. Many parsers cannot handle this; this option removes such annotations.</td></tr>
<tr><td><code>--remove-extra-numbers</code></td><td> <code>FLAG</code><br> The Rich/Rice Newick format extension allows to annotate bootstrap values and probabilities per branch, by adding additional <code>:[bootstrap]:[prob]</code> fields after the branch length. Many parsers cannot handle this; this option removes such annotations.</td></tr>
<tr><td><code>--remove-jplace-tags</code></td><td> <code>FLAG</code><br> The Jplace file format for phylogenetic placements also uses a custom Newick extension, by introducing curly brackets to annotate edge numbers in the tree <code>{1}</code>. We are not aware of any other Newick extension that uses this style, but still, with this option, all annotations in curly brackets is removed.</td></tr>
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

The command cleans a tree in Newick format (and some of its extensions) by removing parts that might lead some downstream parsers to fail.

The Newick file format for phylogenetic trees in its original standard only supports node names (taxa names) and branch lengths. Over the years, many ad-hoc and custom extensions have been suggested and used in practice, to compensate for missing flexibility of the format.
This however lead to many downstream parsers not being able to work with all those dialects of the format, see

> A Critical Review on the Use of Support Values in Tree Viewers and Bioinformatics Toolkits.<br />
> Czech L, Huerta-Cepas J, Stamatakis A.<br />
> Molecular Biology and Evolution, 17(4), 2017.<br />
> https://doi.org/10.1093/molbev/msx055

for some of the issues that might arise.

This command can be used to clean some of those difficult extensions/annotations, by simply removing them. It is meant as a cleaning tool for other software packages that cannot read a given Newick tree. When all options are activated, all types of extra data (that we know of) are removed, leading to a tree with just node names at the terminal (leaf) nodes, and branch lengths. Note that branch lengths might slightly change even if nothing is removed, due to numerical rounding.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)
