This command distributes sequences into multiple files based on different
criteria. In contrast to other commands, the output (-o) argument can
contain variables in order to determine the file path for each sequence.

```
Usage:
    seqtool split [options][-a <attr>...][-l <list>...] [<input>...]
    seqtool split (-h | --help)
    seqtool split --help-vars

Options:
    -n, --num-seqs <N>  Split into chunks of <N> sequences and writes them to
                        'f_{split:chunk}.{default_ext}'. This is actually a
                        variable string which can be changed using -o/--output.
    -p, --parents       Automatically create all parent directories found in -o
```

[See this page](opts) for the options common to all commands.

## Description
Immagine this FASTA file (`input.fa`):

```
>seq1;group=1
SEQUENCE
>seq2;group=2
SEQUENCE
>seq3;group=1
SEQUENCE
```

```bash
seqtool split -o "group_{a:group}.fa" --adelim ";" input.fa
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

