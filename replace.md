This command does fast search and replace for patterns in sequences
or ids/descriptions.

```
Usage:
    seqtool replace [options][-a <attr>...][-l <list>...] <pattern> <replacement> [<input>...]
    seqtool replace (-h | --help)
    seqtool replace --help-vars

Options:
    <replacement>       Replacement string, cannot contain variables.
    -i, --id            Replace in IDs instead of sequences
    -d, --desc          Replace in descriptions
    -r, --regex         Interpret <pattern> as regular expression
    -t, --threads <N>   Number of threads [default: 1]
```

[See this page](opts) for the options common to all commands.

## Description
Example: Conversion of RNA to DNA by replacing all occurrences of `U` with `T`:

```bash
seqtool replace U T rna.fa > dna.fa
```

Regular expression (regex) groups can be accessed with
[the '$' prefix](https://doc.rust-lang.org/regex/regex/index.html#example-replacement-with-named-capture-groups)
in replacements.
