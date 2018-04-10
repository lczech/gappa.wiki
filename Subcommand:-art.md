Generate consensus sequences from a sequence database according to the ART method.

Usage: `gappa prepare art [options]`

## Description



## Options

**Input:**

| Option  | Description |
| ------- | ----------- |
| <nobr>`--taxonomy-file`</nobr> | **Required.** `TEXT`<br> File that lists the taxa of the database. |
| <nobr>`--sequence-file`</nobr> | **Required.** `TEXT`<br> Fasta file containing the sequences of the database. |

**Taxonomy Expansion:**

| Option  | Description |
| ------- | ----------- |
| <nobr>`--target-size`</nobr> | **Required.** `UINT`<br> Target size of how many taxa to select for building consensus sequences. |
| <nobr>`--sub-taxonomy`</nobr> | `TEXT`<br> If a taxopath from the taxonomy is provided, only the respective sub-taxonomy is used. |
| <nobr>`--min-subclade-size`</nobr> | `UINT`<br> Minimal size of sub-clades. Everything below is expanded. |
| <nobr>`--max-subclade-size`</nobr> | `UINT`<br> Maximal size of a non-expanded sub-clades. Everything bigger is first expanded. |
| <nobr>`--min-tax-level`</nobr> | `UINT`<br> Minimal taxonomic level. Taxa below this level are always expanded. |
| <nobr>`--allow-approximation`</nobr> | Allow to expand taxa that help getting closer to the `--target-size`, even if they are not the ones with the highest entropy. |
| <nobr>`--no-taxa-selection`</nobr> | If set, no taxa selection using entropy is performed. Instead, all taxa on all levels/ranks are used and consensus sequences for all of them are calculated. This is useful for testing and to try out new ideas. |

**Consensus Method:**

| Option  | Description |
| ------- | ----------- |
| <nobr>`--consensus-method`</nobr> | `TEXT in {cavener,majorities,threshold}=majorities`<br> Consensus method to use for combining sequences. |
| <nobr>`--consensus-threshold`</nobr> | `FLOAT=0.5 Requires: --consensus-method`<br> Threshold value to use with `--consensus-method threshold`. Has to be in `[ 0.0, 1.0 ]`. |

**Output:**

| Option  | Description |
| ------- | ----------- |
| <nobr>`--out-dir`</nobr> | `TEXT=.`<br> Directory to write files to |
| <nobr>`--write-info-files`</nobr> | If set, two additional info files are written, containing the new pruned taxonomy, as well as the entropy of all clades of the original taxonomy. |

## Details

### Further Details
