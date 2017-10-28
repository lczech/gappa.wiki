gappa is a collection of functions for the analysis, manipulation and visualization of phylogenetic placement files. It mainly works with files in the [`jplace` format](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0031009) as produced by programs such as [RAxML-EPA](https://academic.oup.com/sysbio/article/60/3/291/1667010/Performance-Accuracy-and-Web-Server-for), [EPA-ng](https://github.com/Pbdas/epa-ng) and [pplacer](http://matsen.fhcrc.org/pplacer/).

gappa aims at being an alternative and extension of the excellent [guppy](http://matsen.github.io/pplacer/generated_rst/guppy.html) tool. We will probably only re-implement parts of the guppy functionality, due to time limitations. At the same time however, gappa offers some new functions that are not available in any program (as far as we know).

<!-- Why use gappa then? Because the functions that are implemented are much faster and more memory efficient than their guppy equivalents, while delivering the same (or almost the same) output. -->

## Command Line Interface

gappa is used via a command line interface, where you have to specify the function that you want to run via a subcommand and its options:

    gappa [subcommand] [options]

## List of gappa subcommand

| Subcommand  | Description |
| ------------- | ------------- |
| [tog](../wiki/Subcommand:-tog)  | makes a tree with each of the reads represented as a pendant edge. |

## Behind the scenes

gappa is not much more than an interface for its functions. The actual work is done by our [genesis](https://github.com/lczech/genesis) library. See there if you are interested in the implementation details.