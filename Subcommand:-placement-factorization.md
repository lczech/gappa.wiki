Perform Placement-Factorization on a set of samples.

Usage: `gappa analyze placement-factorization [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT:PATH(existing)=[] ...</code><br> List of jplace files or directories to process. For directories, only files with the extension <code>.jplace[.gz]</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Metadata Table Input</th></tr></thead>
<tbody>
<tr><td><code>--metadata-table-file</code></td><td><strong>Required.</strong> <code>TEXT:FILE</code><br> Tabular char-separated input file.</td></tr>
<tr><td><code>--metadata-separator-char</code></td><td> <code>TEXT:{comma,tab,space,semicolon}=comma</code><br> Separator char for tabular data.</td></tr>
<tr><td><code>--metadata-select-columns</code></td><td> <code>TEXT Excludes: --metadata-ignore-columns</code><br> Set the columns to select, by their name in the first (header) line of the table. All others columns are ignored. The options expects either a file with one column name per line, or an actual list of column names separated by --metadata-separator-char</td></tr>
<tr><td><code>--metadata-ignore-columns</code></td><td> <code>TEXT Excludes: --metadata-select-columns</code><br> Set the columns to ignore, by their name in the first (header) line of the table. All others columns are selected. The options expects either a file with one column name per line, or an actual list of column names separated by --metadata-separator-char</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--point-mass</code></td><td> <code>FLAG</code><br> Treat every pquery as a point mass concentrated on the highest-weight placement. In other words, ignore all but the most likely placement location (the one with the highest LWR), and set its LWR to 1.0.</td></tr>
<tr><td><code>--ignore-multiplicities</code></td><td> <code>FLAG</code><br> Set the multiplicity of each pquery to 1.0. The multiplicity is the equvalent of abundances for placements, and hence ignored with this flag.</td></tr>
<tr><td><code>--factors</code></td><td> <code>UINT=5</code><br> Number of phylogenetic factors to compute.</td></tr>
<tr><td><code>--taxon-weight-tendency</code></td><td> <code>TEXT:{geometric-mean,arithmetic-mean,median,none}=geometric-mean</code><br> Tendency term to use for calculating taxon weights.</td></tr>
<tr><td><code>--taxon-weight-norm</code></td><td> <code>TEXT:{manhattan,euclidean,maximum,aitchison,none}=euclidean</code><br> Norm term to use for calculating taxon weights.</td></tr>
<tr><td><code>--pseudo-count-summand-all</code></td><td> <code>FLOAT=0.65</code><br> Constant that is added to all taxon masses to avoid zero counts.</td></tr>
<tr><td><code>--pseudo-count-summand-zeros</code></td><td> <code>FLOAT=0</code><br> Constant that is added to taxon masses that are zero, to avoid zero counts.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write output files to.</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most gappa commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--write-newick-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a Newick file. This format cannot store color information.</td></tr>
<tr><td><code>--write-nexus-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a Nexus file. This can for example be opened in FigTree.</td></tr>
<tr><td><code>--write-phyloxml-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a Phyloxml file. This can for example be used in Archaeopteryx.</td></tr>
<tr><td><code>--write-svg-tree</code></td><td> <code>FLAG</code><br> If set, the tree is written to a SVG file. This gives a file for vector graphics editors.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Newick Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--newick-tree-branch-length-precision</code></td><td> <code>INT=6 Needs: --write-newick-tree</code><br> Number of digits to print for branch lengths in Newick format.</td></tr>
<tr><td><code>--newick-tree-quote-invalid-chars</code></td><td> <code>FLAG  Needs: --write-newick-tree</code><br> If set, node labels that contain characters that are invalid in the Newick format (i.e., spaces and <code>:;()[],{}</code>) are put into quotation marks. If not set (default), these characters are instead replaced by underscores, which changes the names, but works better with most downstream tools.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Svg Tree Output</th></tr></thead>
<tbody>
<tr><td><code>--svg-tree-shape</code></td><td> <code>TEXT:{circular,rectangular}=circular Needs: --write-svg-tree</code><br> Shape of the tree.</td></tr>
<tr><td><code>--svg-tree-type</code></td><td> <code>TEXT:{cladogram,phylogram}=cladogram Needs: --write-svg-tree</code><br> Type of the tree, either using branch lengths (<code>phylogram</code>), or not (<code>cladogram</code>).</td></tr>
<tr><td><code>--svg-tree-stroke-width</code></td><td> <code>FLOAT=5 Needs: --write-svg-tree</code><br> Svg stroke width for the branches of the tree.</td></tr>
<tr><td><code>--svg-tree-ladderize</code></td><td> <code>FLAG  Needs: --write-svg-tree</code><br> If set, the tree is ladderized.</td></tr>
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

The command runs [Placement-Factorization](https://doi.org/10.1371/journal.pone.0217050)
on a set of `jplace` input samples.

## Details

### Input Meta-Data

The input meta-data table needs to be a character-separated table file, with a header line
that uniquely names the meta-data features, and a first column that contains the sample names.
These sample names are simply the names of the input `jplace` files, without the `.jplace` extension.
The name of the first column is irrelevant.

Example:

    specimen,amsel,nugent,pH
    p4z2r18,1,10,0
    p4z2r38,1,8,5.3
    p4z2r15,0,0,4.4
    p4z2r39,0,0,4.4
    p4z1r18,0,0,4

This table describes three meta-data features (`amsel`, `nugent`, and `pH`)
for five samples (`p4z2r18`, `p4z2r38`, ...).

The values of the columns can be numerical, boolean, or categorical:

 * Numerical values are simply numbers (e.g., `42`, `3.14`, or `10e10`).
 * Boolean values are `true`/`false` values, which are also called binary values in statistical
   analyses. They can be given in several formats: `true`/`false`, `1`/`0`, `on`/`off`, or `yes`/`no`.
 * Categorical values is everything else, for example strings,
   and can be used to describe body sites, locations, or the like.
   Such data is transformed into a set of dummy variables (called "factors" in R)
   in order to work with Generalized Linear Models.

The command only supports to use the meta-data features directly as provided.
That is, transformations or interactions, which are often used in analyses with Generalized Linear Models,
are not directly supported.
It would be cumbersome to offer such procedures via a command line.
Hence, if these are needed, such procedures have to be applied beforehand to the data,
and directly put into the table.

### Output Files

The output is written to several files:

 * `factor_balances.csv`: A list of the balance per samples for all factors.
 * `factor_taxa.txt`: A list of the taxa being split in each factor.
 * `factors_tree`: A tree showing the clades that are split by each factor.
 * `factor_edges_n`: More detailled trees for each factor, showing the taxa being split.
 * `objective_values_n`: A visualization of the objective function values of each branch for each factor.

All output tree files use the "Tree Output" and "Svg Tree Output" options.
Note that at least one of the `--write-...-tree` settings has to be set in order to write tree files
in the respective format.

## Citation

When using this method, please do not forget to cite

> Lucas Czech, Pierre Barbera, Alexandros Stamatakis.
> **Genesis and Gappa: Processing, Analyzing and Visualizing Phylogenetic (Placement) Data.**
> *Bioinformatics*, 2020.
> doi:[10.1093/bioinformatics/btaa070](https://doi.org/10.1093/bioinformatics/btaa070)

> Lucas Czech, Alexandros Stamatakis.
> **Scalable Methods for Analyzing and Visualizing Phylogenetic Placement of Metagenomic Samples.**
> *PLOS ONE*, 2019.
> doi:[10.1371/journal.pone.0217050](https://doi.org/10.1371/journal.pone.0217050)

> Alex Washburne, Justin Silverman, Jonathan Leff, Dominic Bennett, John Darcy, Sayan Mukherjee, Noah Fierer, Lawrence David.
> **Phylogenetic Factorization of Compositional Data Yields Lineage-Level Associations in Microbiome Datasets.**
> *PeerJ*, 2017.
> doi:[10.7717/peerj.2969](https://doi.org/10.7717/peerj.2969)
