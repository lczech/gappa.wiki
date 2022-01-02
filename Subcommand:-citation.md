Print references to be cited when using gappa.

Usage: `gappa tools citation [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Options</th></tr></thead>
<tbody>
<tr><td><code>keys</code></td><td> <code>TEXT:{Czech2018-phat-and-multilevel-placement,Czech2019-analyzing-and-visualizing-samples,Czech2020-genesis-and-gappa,Evans2012-kr-distance,Matsen2011-edgepca-and-squash-clustering,Washburne2017-phylofactorization}=[] ...</code><br> Only print the citations for the given keys.</td></tr>
<tr><td><code>--format</code></td><td> <code>TEXT:{bibtex,markdown,both}=bibtex</code><br> Output format for citations.</td></tr>
<tr><td><code>--all</code></td><td> <code>FLAG</code><br> Print all relevant citations used by commands in gappa.</td></tr>
<tr><td><code>--list</code></td><td> <code>FLAG</code><br> List all available citation keys.</td></tr>
</tbody>
</table>

## Description

The auxiliary command prints references that need to be cited when using gappa. By default, it simply prints the genesis/gappa reference itself.

It can however also be used to print other references used by commands in gappa. Each reference has a citation key (similar to how BibTeX uses them). If such `keys` are listed after the command, only the specified references are printed:

    gappa tools citation Czech2020-genesis-and-gappa

The `--list` flag prints a list of all available citation keys.
Furthermore, the `--all` flag prints out all available references that are used in gappa commands.
Using the `--format` option, the output format can be chosen as needed.
