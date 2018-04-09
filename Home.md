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

    gappa <module> <subcommand> [options]

The modules are simply a way of organizing the subcommands,
with no [deeper meaning](https://en.wikipedia.org/wiki/42_%28answer%29).

## List of gappa subcommands

| Subcommand  | Description |
| ------------- | ------------- |
| [tog](../wiki/Subcommand:-tog)  | makes a tree with each of the reads represented as a pendant edge. |

## Behind the scenes


<!-- Genesis Applications for Phylogenetic Placement Analysis -->


gappa is not much more than an interface for its functions. The actual work is done by our [genesis](https://github.com/lczech/genesis) library. See there if you are interested in the implementation details.