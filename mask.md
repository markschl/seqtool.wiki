Masks the sequence within a given range or comma delimited list of ranges
by converting to lowercase (soft mask) or replacing with a character (hard
masking). Reverting soft masking is also possible.

```
Usage:
    seqtool mask [options][-a <attr>...][-l <list>...] <ranges> [<input>...]
    seqtool mask (-h | --help)
    seqtool mask --help-vars

Options:
    <range>             Range in the form 'start..end' or 'start..' or '..end',
                        Variables containing one range bound or the whole range
                        are possible.
    --hard <C>          Do hard masking instead of soft masking, replacing
                        everything in the range(s) with the given character
    --unmask            Unmask (convert to uppercase instead of lowercase)
    -e, --exclude       Exclusive range: excludes start and end positions
                        from the masked sequence.
    -0                  Interpret range as 0-based, with the end not included.
```

[See this page](opts) for the options common to all commands.

## Description
Masking ranges are 1-based, using negative numbers means that the number is
relative to the sequence end (see [the explanation of ranges](ranges)
with basic examples).
A comma delimited list of ranges can be supplied, which may contain
variables, or the [whole range may be a variable](find#variables).

```bash
seqtool find -r -a rng={f:drange:all} [AG]GA seqs.fa \
  | seqtool mask a:rng
```
