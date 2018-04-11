Chunkify a set of fasta files and create abundance maps.

Usage: `gappa prepare chunkify [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Sequence Input</th></tr></thead>
<tbody>
<tr><td><code>--fasta-path</code></td><td><strong>Required.</strong> <code>TEXT ...</code><br> List of fasta files or directories to process. For directories, only files with the extension </code>.(fasta|fas|fsa|fna|ffn|faa|frn)</code> are processed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--chunk-size</code></td><td> <code>UINT=50000</code><br> Number of sequences per chunk file.</td></tr>
<tr><td><code>--min-abundance</code></td><td> <code>UINT=1</code><br> Minimum abundance of a single sequence. Sequences below are filtered out.</td></tr>
<tr><td><code>--hash-function</code></td><td> <code>TEXT in {MD5,SHA1,SHA256}=SHA1</code><br> Hash function for re-naming and identifying sequences.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--chunks-out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write chunks files to</td></tr>
<tr><td><code>--chunk-file-prefix</code></td><td> <code>TEXT=chunk_</code><br> File prefix for chunk files</td></tr>
<tr><td><code>--abundances-out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write abundances files to</td></tr>
<tr><td><code>--abundance-file-prefix</code></td><td> <code>TEXT=abundances_</code><br> File prefix for abundance files</td></tr>
</tbody>
</table>

## Description

The command takes one or more fasta files as input, e.g., each representing an environmental sample. It then writes out numbered chunks files of equal size, containing the unique sequences of the input. For each input file, it also writes an abundance map file, which stores the per-sequence abundances in the input. In order to identify unique sequences, it uses a hash value of the sequence data, which is also assigned as a new name to the sequences in the chunks.

The produced chunk files are intended to be used with phylogenetic placement next (after potentially aligning them first to the reference). Using chunks of equal size ensures relatively stable run times for each chunk, so that large datasets can be processed efficiently on a computer cluster. Furthermore, as the chunks only contain unique sequences, compute time is further reduced.

After finishing phylogentic placement, the [unchunkify](../wiki/Subcommand:-unchunkify) command then takes the per-chunk placement files as well as the abundance map files produced here, and creates placement files for each of the original input files, with all abundances and original sequences names restored. Thus, the combination of these two commands achieves the same effect as placing each input file separately, but lowers computational cost and maximizes load balancing.