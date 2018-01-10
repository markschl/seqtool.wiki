This command distributes sequences into multiple files based on different
criteria.

```
Usage:
    seqtool split [options][-a <attr>...][-l <list>...] [<input>...]
    seqtool split (-h | --help)
    seqtool split --help-vars

Options:
    -n, --num-seqs <N>  Split into chunks of <N> sequences and writes them to
                        'f_{split:chunk}.{default_ext}'. This is actually a
                        variable string which can be changed using -k/--key.
    -k, --key <key>     Any key/path which can contain variables.
    -p, --parents       Automatically create all parent directories found in -k
```

[See this page](opts) for the options common to all commands.

## Description
Immagine this FASTA file (`input.fa`):

```
>seq1;group=1
SEQUENCE
>seq1;group=2
SEQUENCE
>seq2;group=1
SEQUENCE
```

```bash
seqtool split -k 'group_{a:group}.fa' --adelim ';' input.fa
```

This will create the files `group_1.fa` and `group_2.fa`. In more
complicated scenarios, variables may be combined for creating nested subfolders
of any complexity.


### Provided variables
```
Split command variables. Usage: split:<variable>
------------------------------------------------
split:chunk  Chunk number starting with 1. With the -n argument, it will
             increment by one each time the size limit <N> is reached. Otherwise,
             it will always be 1.
```

