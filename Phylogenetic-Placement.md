The typical phylogenetic placement pipeline looks like this:

![Phylogenetic Placement Pipeline.](https://github.com/lczech/gappa/blob/master/doc/png/pipeline.png?raw=true)

The most common programs for conducting this analysis are [EPA-ng](https://github.com/Pbdas/epa-ng),
[RAxML-EPA](http://sco.h-its.org/exelixis/web/software/epa/index.html) and
[pplacer](http://matsen.fhcrc.org/pplacer/). They usually store the data in
[jplace](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0031009) files, which is what many gappa commands work with.

For a full stack example of using placement with EPA-ng, [see here](https://github.com/Pbdas/epa-ng/wiki/Full-Stack-Example).