## Global Options

All gappa subcommands accept the following options:

| Option  | Description |
| ------------- | ------------- |
| `--verbosity` | Specify the verbosity level, where 0 is quiet, 1 (default) is some standard output, and higher levels (2, 3) are for printing some additional information that might be helpful for troubleshooting. |
| `--threads` | Number of hardware threads to use for calculations. By default, gappa uses the number of available cores. If your processor uses hyperthreads, it might be reasonable to limit the number of threads to the number of physical cores instead. |