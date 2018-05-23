This list contains the modules and their subcommands.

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
