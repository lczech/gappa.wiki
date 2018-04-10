Unchunkify a set of jplace files using abundace map files and create per-sample jplace files.

Usage: `gappa prepare unchunkify [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--abundances-path</code></td><td><strong>Required.</strong> <code>TEXT ...</code><br> List of abundances files or directories to process. For directories, only files with the extension .json are processed.</td></tr>
<tr><td><code>--jplace-path</code></td><td> <code>TEXT ... Excludes: --chunk-list-file --chunk-file-expression</code><br> List of jplace files or directories to process. For directories, only files with the extension .jplace are processed.</td></tr>
<tr><td><code>--chunk-list-file</code></td><td> <code>TEXT Excludes: --jplace-path --chunk-file-expression</code><br> If provided, needs to contain a list of chunk file paths in the numerical order that was produced by the chunkify command.</td></tr>
<tr><td><code>--chunk-file-expression</code></td><td> <code>TEXT Excludes: --jplace-path --chunk-list-file</code><br> If provided, the expression is used to load jplace files by replacing any '@' character with the chunk number.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Options</th></tr></thead>
<tbody>
<tr><td><code>--jplace-cache-size</code></td><td> <code>UINT=0</code><br> Cache size to determine how many jplace files are kept in memory. Default (0) means all. Use this if the command runs out of memory. It however comes at the cost of longer runtime. In order to check how large the cache size can be, you can run the command with more verbosity (-vv), which will report the used cache size until it crashes. Then, set the cache size to something below that.</td></tr>
<tr><td><code>--hash-function</code></td><td> <code>TEXT in {MD5,SHA1,SHA256}=SHA1</code><br> Hash function that was used for re-naming and identifying sequences in the chunkify command.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
</tbody>
</table>

## Description


