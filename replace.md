This command searches for patterns in sequences or ids/descriptions
and replaces them by <replacement>. Approximative searches
are not possible, use 'match' for this.

```
Usage:
    seqtool replace [options][-p <prop>...][-l <list>...] <pattern> <replacement> [<input>...]
    seqtool replace (-h | --help)
    seqtool replace --help-vars

Options:
    -i, --id            Replace in IDs instead of sequences
    -d, --desc          Replace in descriptions
    -r, --regex         Interpret <pattern> as regular expression
    -t, --threads <N>   Number of threads [default: 1]
```

## Description
Example: Conversion of RNA to DNA by replacing all occurrences of `U` with `T`:

```bash
seqtool replace rna.fa U T > dna.fa
```

Regular expression (regex) groups can be accessed with
[the '$' prefix](https://doc.rust-lang.org/regex/regex/index.html#example-replacement-with-named-capture-groups)
in replacements.
