gappa is a collection of commands for working with phylogenetic data.
Its main focus are evolutionary placements of short environmental sequences on a reference phylogenetic tree.
Such data is typically produced by tools like [EPA-ng](https://github.com/Pbdas/epa-ng),
[RAxML-EPA](http://sco.h-its.org/exelixis/web/software/epa/index.html) or
[pplacer](http://matsen.fhcrc.org/pplacer/) and usually stored in
[`jplace`](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0031009) files.
<!-- It however also offers some commands for working with data such as sequences or trees. -->

Many commands in gappa are implementations of our novel methods.
At the same time, it offers some commands that are also implemented in the excellent
[guppy](http://matsen.github.io/pplacer/generated_rst/guppy.html) tool.
However, being written in C++, our gappa is much faster and needs less memory for most of the tasks.

## Command Line Interface

gappa is used via its command line interface, with subcommands for each task.
The subcommands have the general structure:

    gappa <module> <subcommand> <options>

The modules are simply a way of organizing the subcommands.

### Module `analyze`

Commands for analyzing and visualizing placement data.

| Subcommand  | Description |
| ------------- | ------------- |
| [assign](../wiki/Subcommand:-assign)  | Perform taxonomic assignment of placements based on their likelihood weight scores. |
| [correlation](../wiki/Subcommand:-correlation)  | Calculate the Edge Correlation of samples and metadata features. |
| [dispersion](../wiki/Subcommand:-dispersion)  | Calculate the Edge Dispersion between samples. |
| [graft](../wiki/Subcommand:-graft)  | Make a tree with each of the query sequences represented as a pendant edge. |
| [visualize color](../wiki/Subcommand:-visualize-color)  | Make a tree with edges colored according to the placement mass of the samples. |

### Module `prepare`

Commands for preparing and preprocessing of placement data.

| Subcommand  | Description |
| ------------- | ------------- |
| [art](../wiki/Subcommand:-art)  | Generate consensus sequences from a sequence database according to our ART method. |
| [chunkify](../wiki/Subcommand:-chunkify)  | Chunkify a set of fasta files and create abundance maps. |
| [extract](../wiki/Subcommand:-extract)  | Extract placements from clades of the tree and write per-clade jplace files. |
| [unchunkify](../wiki/Subcommand:-unchunkify)  | Unchunkify a set of jplace files using abundace map files and create per-sample jplace files. |

## General Options

All gappa subcommands accept the following options:

| Option  | Description |
| ------------- | ------------- |
| `--verbosity` | Specify the verbosity level, where 0 is quiet, 1 (default) is some standard output, and higher levels (2, 3) are for printing some additional information that might be helpful for troubleshooting. |
| `--threads` | Number of hardware threads to use for calculations. By default, gappa uses the number of available cores. If your processor uses hyperthreads, it might be reasonable to limit the number of threads to the number of physical cores instead. |