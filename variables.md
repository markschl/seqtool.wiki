# Variables

Many commands can use variables, and some of them will
also provide part of their output as variables. See below
for a list of global variables. They are normally written in
curly braces: `{variable}`. The following example recodes
sequence IDs to `seq_1/2/3...`:

```bash
seqtool set -i seq_{num} seqs.fa > renamed.fa
```

Besides `num`, there are many other variables that can be used
in any other command (see [below](#variables-available-to-all-commands)).
Variables are structured into different categories which all have a specific
prefix divided with a colon from the variable `<prefix>:<varible>`.

* [properties](properties): `p:<name>`
* Data from [associated lists](lists): `l:<fieldname>` or `l:<column_index>`
* Sequence statistics: `s:<name>` (also available in dedicated [stat](stat) command)
* Variables provided by commands (currently: [find](find) (`f:`) and
  [split](split) (`split:`))

**Note**  that the variable is written inbetween curly brackets: `{<p:otu>}`.
This is also required when using them in [properties](#properties).

### Writing to output

Variables provided by commands (and all others) can be written to the output
in two ways: [properties](properties) and [CSV/TXT output](converting).
This example uses regex matching:

```bash
seqtool find -ir '([^\.]+).*' seqs.fa -p id={f:match::1}
# returns `>seqname.1234 id=seqname`

seqtool find -ir '([^\.]+).*' seqs.fa --to-txt id,f:match::1,seq
# returns `seqname.1234 seqname SEQ`
# Note: curly brackets are not necessary here.
```

## Math expressions

Simple mathematical expressions (possible thanks to [meval-rs](https://github.com/rekka/meval-rs))
are written with double curly brackets. This example calculates the length of
a match found by the _find_ command.

```bash
seqtool find -d3 GCATATCAATAAGCGGAGGA seqs.fa \
  -p match_len='{{f:end - f:start + 1}}'
```

## Variables available to most commands

```
Standard variables without prefix. Usage: <variable>
----------------------------------------------------
id           Record ID (in FASTA/FASTQ: string before space)
desc         Record description (everything after space)
seq          Record sequence
num          Sequence number starting with 1
path         Path to current input file (or '-' if reading from STDIN)
filename     Name to current input file with extension (or '-')
filestem     Name to current input file without extension.
extension    File extension

Examples:
Adding the sequence number to the ID :
> seqtool set -i {id}_{num}
Counting the number of records per file in the input:
> seqtool count -k filename *.fasta


Sequence statistics. Usage: s:<variable>[:opts]
-----------------------------------------------
s:seqlen     Sequence length
s:ungapped_len Sequence length without gaps (-)
s:gc         GC content as percentage of total bases. Lowercase (=masked) letters
             / characters other than ACGTU are not counted.
s:count      Count occurrence one or more characters. Usage:
             `s:count:<characters>`. Note that some characters (like '-') cannot
             be specified in math expressions.

Example:
Get absolute GC content (not relative to sequence length):
> seqtool stat count:GC input.fa


Properties. Usage: p:<name>
---------------------------
Properties stored in FASTA/FASTQ headers in the form key=value

Examples:
Summarizing over a property in the FASTA header '>id size=3':
> seqtool count -k p:size seqs.fa
Adding the sequence length to the header as property:
> seqtool . -p seqlen={s:seqlen} seqs.fa


Entries of associated lists.. Usage: l:<field>
----------------------------------------------
Fields from associated lists. (-l argument). Specify either a column number e.g.
{l:4}, or a column name ({l:<fieldname>}) if there is a header. With
multiple -l arguments, the lists can be selected in the same order using
l:<field>, l2:<field>, l3:<field>, and so on.

Example:
Extracting sequences with coordinates stored in a BED file:
> seqtool trim -l coordinates.bed -0 {l:2}..{l:3} input.fa > output.fa


Math expressions. Usage: {{<expression>}}
-----------------------------------------
Simple math expressions with variables. Common operators and functions can be
used (+, -, *, /, %, ^, min, max, sqrt, abs, exp, ln, trignometric functions,
floor, ceil, round, signum).

Examples:
Setting a GC content property as fraction instead of percentage:
> seqtool . -p gc={{s:gc / 100}} seqs.fa
Summarise over the fraction of invalid bases (uppercase):
> seqtool count -k 'n:0.05:{{(s:seqlen - s:count:ACGTMRWSYKVHDBN) / s:seqlen}}'


```
