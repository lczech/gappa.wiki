gappa is a collection of commands for working with phylogenetic data.
A typical use case is the evolutionary placement of short environmental (metagenomic) sequences on a reference phylogenetic tree.
<!-- See [Phylogenetic Placement](../wiki/Phylogenetic-Placement) for an introduction describing a typical pipeline. -->
<!-- It however also offers some commands for working with data such as sequences or trees. -->

Many commands in gappa are implementations of our novel methods.
At the same time, it offers some commands that are also implemented in the excellent
[guppy](http://matsen.github.io/pplacer/generated_rst/guppy.html) tool.
However, being written in C++, gappa is much faster and needs less memory for most of the tasks.

## Phylogenetic Placement

We recommend our review article as an introduction to the topic of phylogenetic placement:

> Metagenomic Analysis Using Phylogenetic Placement — A Review of the First Decade.<br />
> Lucas Czech, Alexandros Stamatakis, Micah Dunthorn, and Pierre Barbera.<br />
> Frontiers in Bioinformatics, 2022. https://doi.org/10.3389/fbinf.2022.871393<br />

<!-- The typical phylogenetic placement pipeline looks like this:
![Phylogenetic Placement Pipeline.](https://github.com/lczech/gappa/blob/master/doc/png/pipeline.png?raw=true)
-->

<!-- The most common programs for conducting this analysis are [EPA-ng](https://github.com/Pbdas/epa-ng),
[RAxML-EPA](http://sco.h-its.org/exelixis/web/software/epa/index.html) and
[pplacer](http://matsen.fhcrc.org/pplacer/). They usually store the data in
[jplace](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0031009) files, which is what many gappa commands work with. -->

For a full stack example of conducting phylogenetic placement with EPA-ng, [see here](https://github.com/Pbdas/epa-ng/wiki/Full-Stack-Example).

## Command Line Interface

gappa is used via its command line interface, with subcommands for each task.
The commands have the general structure:

    gappa <module> <subcommand> <options>

The modules are simply a way of organizing the commands.

## Modules

 * Module `analyze`: Analyze and compare different `jplace` files, that is, find differences and patterns between different samples.
 * Module `edit`: Edit, manipulate, and transform files in different formats.
 * Module `examine`: Examine, visualize, and tabulate information in files.
 * Module `prepare`: Prepare and generate data and files needed to run typical pipelines and analyses.
 * Module `simulate`: Simple random generation of files for testing.

<br />

### Module `analyze`

Commands for analyzing and comparing placement data, that is, finding differences and patterns.

| Subcommand  | Description |
| ----------- | ----------- |
| [correlation](../wiki/Subcommand:-correlation) | Calculate the Edge Correlation of samples and metadata features. |
| [dispersion](../wiki/Subcommand:-dispersion) | Calculate the Edge Dispersion between samples. |
| [edgepca](../wiki/Subcommand:-edgepca) | Perform Edge PCA (Principal Component Analysis) for a set of samples. |
| [imbalance-kmeans](../wiki/Subcommand:-imbalance-kmeans) | Run Imbalance k-means clustering on a set of samples. |
| [krd](../wiki/Subcommand:-krd) | Calculate the pairwise Kantorovich-Rubinstein (KR) distance matrix between samples. |
| [phylogenetic-kmeans](../wiki/Subcommand:-phylogenetic-kmeans) | Run Phylogenetic k-means clustering on a set of samples. |
| [placement-factorization](../wiki/Subcommand:-placement-factorization) | Perform Placement-Factorization on a set of samples. |
| [squash](../wiki/Subcommand:-squash) | Perform Squash Clustering for a set of samples. |

<br />

### Module `edit`

Commands for editing and manipulating files like jplace, fasta or newick.

| Subcommand  | Description |
| ----------- | ----------- |
| [accumulate](../wiki/Subcommand:-accumulate) | Accumulate the masses of each query in jplace files into basal branches so that they exceed a given mass threshold. |
| [extract](../wiki/Subcommand:-extract) | Extract placements from clades of the tree and write per-clade jplace files. |
| [filter](../wiki/Subcommand:-filter) | Filter jplace files according to some criteria, that is, remove all queries and/or placement locations that do not pass the provided filter(s). |
| [merge](../wiki/Subcommand:-merge) | Merge jplace files by combining their pqueries into one file. |
| [multiplicity](../wiki/Subcommand:-multiplicity) | Edit the multiplicities of queries in jplace files. |
| [split](../wiki/Subcommand:-split) | Split the queries in jplace files into multiple files, for example, according to an OTU table. |

<br />

### Module `examine`

Commands for examining, visualizing, and tabulating information in placement data.

| Subcommand  | Description |
| ----------- | ----------- |
| [assign](../wiki/Subcommand:-assign) | Taxonomically assign placed query sequences and output tabulated summarization. |
| [edpl](../wiki/Subcommand:-edpl) | Calcualte the Expected Distance between Placement Locations (EDPL) for all pqueries. |
| [graft](../wiki/Subcommand:-graft) | Make a tree with each of the query sequences represented as a pendant edge. |
| [heat-tree](../wiki/Subcommand:-heat-tree) | Make a tree with edges colored according to the placement mass of the samples. |
| [info](../wiki/Subcommand:-info) | Print basic information about placement files. |
| [lwr-distribution](../wiki/Subcommand:-lwr-distribution) | Print a summary table that represents the distribution of the likelihood weight ratios (LWRs) of all pqueries. |
| [lwr-histogram](../wiki/Subcommand:-lwr-histogram) | Print a table with histograms of the likelihood weight ratios (LWRs) of all pqueries. |
| [lwr-list](../wiki/Subcommand:-lwr-list) | Print a list of all pqueries with their likelihood weight ratios (LWRs). |

<br />

### Module `prepare`

Commands for preparing and preprocessing of phylogenetic and placement data.

| Subcommand  | Description |
| ----------- | ----------- |
| [chunkify](../wiki/Subcommand:-chunkify) | Chunkify a set of fasta files and create abundance maps. |
| [clean-tree](../wiki/Subcommand:-clean-tree) | Clean a tree in Newick format by removing parts that other parsers have difficulties with. |
| [phat](../wiki/Subcommand:-phat) | Generate consensus sequences from a sequence database according to the PhAT method. |
| [taxonomy-tree](../wiki/Subcommand:-taxonomy-tree) | Turn a taxonomy into a tree that can be used as a constraint for tree inference. |
| [unchunkify](../wiki/Subcommand:-unchunkify) | Unchunkify a set of jplace files using abundance map files and create per-sample jplace files. |

<br />

### Module `simulate`

Commands for random generation of phylogenetic and placement data.

| Subcommand  | Description |
| ----------- | ----------- |
| [random-alignment](../wiki/Subcommand:-random-alignment) | Create a random alignment with a given numer of sequences of a given length. |
| [random-placements](../wiki/Subcommand:-random-placements) | Create a set of random phylogenetic placements on a given reference tree. |
| [random-tree](../wiki/Subcommand:-random-tree) | Create a random tree with a given numer of leaf nodes. |

<br />

### Module `tools`

Auxiliary commands of gappa.

| Subcommand  | Description |
| ----------- | ----------- |
| [citation](../wiki/Subcommand:-citation) | Print references to be cited when using gappa. |
| [license](../wiki/Subcommand:-license) | Show the license of gappa. |
| [version](../wiki/Subcommand:-version) | Extended version information about gappa. |

