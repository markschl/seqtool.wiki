Returns per sequence statistics as tab delimited list. All statistical variables
(s:<variable>) can be used.

```
Usage:
    seqtool stat [options] <stats> [<input>...]
    seqtool stat (-h | --help)

Options:
    <stats>             Comma delimited list of statistics. The 's:' prefix
                        is not necessary.
```

[See this page](opts) for the options common to all commands.

## Description
This command is equivalent to 'seqtool pass --to-txt <stats>', but
variable prefixes (s:) are not necessary. Example:

```bash
seqtool stat seqlen,gc seqs.fa
```

Example output:

```
seq1	291	50.51546391752577
seq2	297	57.57575757575758
...
```