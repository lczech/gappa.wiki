Generate consensus sequences from a sequence database according to the ART method.

Usage: `gappa prepare art [options]`

## Options

<table>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--taxonomy-file</code></td><td><strong>Required.</strong> <code>TEXT</code><br> File that lists the taxa of the database.</td></tr>
<tr><td><code>--sequence-file</code></td><td><strong>Required.</strong> <code>TEXT</code><br> Fasta file containing the sequences of the database.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Taxonomy Expansion</th></tr></thead>
<tbody>
<tr><td><code>--target-size</code></td><td><strong>Required.</strong> <code>UINT</code><br> Target size of how many taxa to select for building consensus sequences.</td></tr>
<tr><td><code>--sub-taxonomy</code></td><td> <code>TEXT</code><br> If a taxopath from the taxonomy is provided, only the respective sub-taxonomy is used.</td></tr>
<tr><td><code>--min-subclade-size</code></td><td> <code>UINT</code><br> Minimal size of sub-clades. Everything below is expanded.</td></tr>
<tr><td><code>--max-subclade-size</code></td><td> <code>UINT</code><br> Maximal size of a non-expanded sub-clades. Everything bigger is first expanded.</td></tr>
<tr><td><code>--min-tax-level</code></td><td> <code>UINT</code><br> Minimal taxonomic level. Taxa below this level are always expanded.</td></tr>
<tr><td><code>--allow-approximation</code></td><td> Allow to expand taxa that help getting closer to the --target-size, even if they are not the ones with the highest entropy.</td></tr>
<tr><td><code>--no-taxa-selection</code></td><td> If set, no taxa selection using entropy is performed. Instead, all taxa on all levels/ranks are used and consensus sequences for all of them are calculated. This is useful for testing and to try out new ideas.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Consensus Method</th></tr></thead>
<tbody>
<tr><td><code>--consensus-method</code></td><td> <code>TEXT in {cavener,majorities,threshold}=majorities</code><br> Consensus method to use for combining sequences.</td></tr>
<tr><td><code>--consensus-threshold</code></td><td> <code>FLOAT=0.5 Requires: --consensus-method</code><br> Threshold value to use with --consensus-method threshold. Has to be in [ 0.0, 1.0 ].</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--write-info-files</code></td><td> If set, two additional info files are written, containing the new pruned taxonomy, as well as the entropy of all clades of the original taxonomy.</td></tr>
</tbody>
</table>

## Description

## Details

### Further Details
