Chunkify a set of fasta files and create abundance maps.

Usage: `gappa analyze assign [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--jplace-path</code></td><td><strong>Required.</strong> <code>TEXT ...</code><br> List of jplace files or directories to process. For directories, only files with the extension </code>.jplace</code> are processed.</td></tr>
<tr><td><code>--taxon-file</code></td><td><strong>Required.</strong> <code>TEXT</code><br> File containing a tab-separated list of taxon to taxonomic string assignments.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--sub-taxopath</code></td><td> <code>TEXT</code><br> Taxopath (example: Eukaryota;Animalia;Chordata) by which the high level summary should be filtered. Doesn't affect intermediate results, and an unfiltered verison will be printed as well.</td></tr>
<tr><td><code>--distribution-ratio</code></td><td> <code>FLOAT</code><br> Ratio by which LWR is split between annotations if an edge has two possible annotations. Specifies the amount going to the proximal annotation. If not set program will determine the ratio automatically from the 'distal length' specified per placement.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
</tbody>
</table>

## Description

The command takes one or more `jplace` files as input and assigns the likelihood weights of each placement to a taxonomic rank, then prints a high level profile of how the total likelihood weight is distributed on the taxonomy, specified by the `taxon-file`. To achieve this, the command operates in three phases.

First, the tree found in the `jplace` input is labelled according to the information found in the [`taxon-file`](#--taxon-file), beginning at the tip nodes.
Inner nodes of the tree are labelled according to the most specific taxonomic rank shared by both its child nodes (i.e. if one child is labelled A;B;C, and the other is labelled A;B;D, the parent node will be labelled A;B). The resulting labelled tree will be printed to file as the first intermediate result.

Then, the algorithm goes through each placement in the `jplace` input and assigns its likelihood weight to one or more taxonomic ranks, according to the [specified strategy](--distribution-ratio).

## Details

### `--taxon-file`
This file is used to assign machine-readable taxonomic paths to taxa in the reference tree (as specified in the `jplace` input).
The format is as follows. Each line represents one assignment and contains two columns: the taxon label as it appears in the tree, followed by the semicolon-separated taxonomic path. The two colums should be separated by a tab character.

#### Example:

```
Seal  Eukaryota;Animalia;Chordata;Mammalia;Carnivora;Phocoiae
Whale Eukaryota;Animalia;Chordata;Mammalia;Cetartiodactyla;
Mouse Eukaryota;Animalia;Chordata;Mammalia;Rodentia;Muridae
Human Eukaryota;Animalia;Chordata;Mammalia;Primates;Homonidae
Chicken Eukaryota;Animalia;Chordata;Amphibia;Galliformes;Phasianidae
Frog  Eukaryota;Animalia;Chordata;Amphibia;Anura;Dendrobatidae
Loach Eukaryota;Animalia;Chordata;Amphibia;Anura;Rhacophoridae
Cow Eukaryota;Animalia;Chordata;Mammalia;Artiodactyla;Bovidae
```

### Distribution Ratio (`--distribution-ratio`)
This option controls the strategy by which the likelihood weight of a placement is assigned to the taxonomic labels associated with the placement branch.
If the option is omitted, the strategy is an automatic ratio, meaning that the ratio is calculated from the attachment point of the placement on the placement branch, as specified by the `distal` (or `proximal`) length field.
#### Automatic Ratio Example:
In this example the edge drawn as the line between `p` and `d` represent the placement branch in the reference tree, while `q` represents the attached query sequence. Where the line from `q` meets the reference branch is the attachment point, defined by the `distal length`. As in this case the distal length is about 1/3 of the total branch lenth, the automatic distribution ratio will result in 2/3rds of the likelihood weight associated with this placement to contribute to the taxonomic label of the node `d`, while the label associated with node `p` receives 1/3rd of the likelihood weight.

```
          q
          |
          |
p---------------d
           <--->
              |
         distal length
```