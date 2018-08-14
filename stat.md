Invalid arguments.

```
Usage:
    st stat <stats> [<input>...]
    st stat (-h | --help)
```

[See this page](opts) for the options common to all commands.

## Description
This command is equivalent to 'st pass --to-txt <stats>', but
variable prefixes (s:) are not necessary. Example:

```bash
st stat seqlen,gc seqs.fa
```

Example output:

```
seq1	291	50.51546391752577
seq2	297	57.57575757575758
...
```