Generate consensus sequences from a sequence database according to the ART method.

Usage: `gappa prepare art [options]`

## Description



## Options

| Option  | Description |
| ------------- | ------------- |
| <nobr>`--taxonomy-file`</nobr> | Required. File that lists the taxa of the database. |
| <nobr>`--sequence-file`</nobr> | Required. Fasta file containing the sequences of the database. |
| <nobr>`--target-size`</nobr> | Required. Target size of how many taxa to select for building consensus sequences. |
| <nobr>`--sub-taxonomy`</nobr> | If a taxopath from the taxonomy is provided, only the respective sub-taxonomy is used. |
| <nobr>`--min-subclade-size`</nobr> | Minimal size of sub-clades. Everything below is expanded. |
| <nobr>`--max-subclade-size`</nobr> | Maximal size of a non-expanded sub-clades. Everything bigger is first expanded. |
| <nobr>`--min-tax-level`</nobr> | Minimal taxonomic level. Taxa below this level are always expanded. |
| <nobr>`--allow-approximation`</nobr> | Allow to expand taxa that help getting closer to the --target-size, even if they are not the ones with the highest entropy. |
| <nobr>`--no-taxa-selection`</nobr> | If set, no taxa selection using entropy is performed. Instead, all taxa on all levels/ranks are used and consensus sequences for all of them are calculated. This is useful for testing and to try out new ideas. |
| <nobr>`--write-info-files`</nobr> | If set, two additional info files are written, containing the new pruned taxonomy, as well as the entropy of all clades of the original taxonomy. |
| <nobr>`--consensus-method`</nobr> | One of `cavener`, `majoritie`, or `threshold`, default is `majorities`. Consensus method to use for combining sequences. |
| <nobr>`--consensus-threshold`</nobr> | Threshold value to use with --consensus-method threshold. Has to be in [ 0.0, 1.0 ]. |
| <nobr>`--out-dir`</nobr> | Directory to write files to. |

## Details

<font color="red">Status: **Not yet implemented**</font>

### Further Details
