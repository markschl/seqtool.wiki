

### Options recognized by all commands

```
Input options:
    --format <format>   Input format: fasta (default), fastq or csv. Compression:
                        <format>.<compression> (.gz, .bz2 or .lz4). Only
                        needed if the format cannot be guessed from the extension.
    --fields <fields>   CSV fields: 'id,seq,desc' (in order) or 'id:2,desc:6,seq:9'
                        (col. num.) or headers: 'id:id,seq:sequence,desc:desc'
                        [default: id,seq,desc]
    --delim <delim>     TXT/CSV delimiter. Defaults: '\t' for txt; ',' for csv
    --header            Specify if CSV file has a header. Auto-enabled with headers.
    --fa                FASTA input. Short for '--format fasta'.
    --fq                FASTQ input. Short for '--format fastq'.
    --csv <fields>      CSV input. Short for '--format csv --fields <fields>'
    --txt <fields>      TXT input. Short for '--format txt --fields <fields>'

Output options:
    -o, --output <f>    Write output to <file> instead of STDOUT [default: -].
    --no-out            No output at all
    --outformat <fmt>   Output format and compression. See --format. Only needed
                        if not guessed from the extension (default: input format).
    --wrap <width>      Wrap FASTA sequences to maximum <width> characters
    --out-delim <d>     TXT/CSV delimiter. Defaults: '\t' for txt; ',' for csv
    --outfields <f>     TXT/CSV fields (variables allowed). [default: id,seq,desc]
    --to-fa             FASTA output. Short for: '--outformat fasta'
    --to-fq             FASTQ output. Short for: '--outformat fastq'
    --to-csv <fields>   CSV output. Short for '--outformat csv --outfields <f>'
    --to-txt <fields>   TXT output. Short for '--outformat txt --outfields <f>'
    --compr-level <l>   Level for compressed output. 1-9 for GZIP/BZIP2 and
                        1-21 for ZSTANDARD

Attribute options:
    -a, --attr <a>      Add an attribute in the form name=value to FASTA/FASTQ
                        headers (multiple '-a key=value' args possible)
    --adelim <delim>    Attribute delimiter inserted before. If not a space,
                        attributes are appended to the ID (default: ' ')
    --aval-delim <d>    Delimiter between attribute names and values [default: =]

Associated lists:
    -l, --list <path>   Path to list with metadata (multiple -l args possible)
    --ldelim <delim>    Delimiter for list [default: \t]
    --lheader           List contains a header row. Automatically enabled if
                        variables in the form {l:<name>} are found.
    --id-col <no>       ID column number [default: 1]
    -u, --unordered     Allow lists to in different order than sequences.
    -m, --missing       Allow missing rows with '-u'. Variable output is empty.

General Information:
    -v, --verbose       Print more detailed information.
    -h, --help          Display this message
    --help-vars         List and explain all available variables

Advanced Options:
    --buf-cap <size>    Initial capacity of internal reader buffer [default: 68K]
    --max-mem <size>    Buffer size limit. Larger sequences will cause an error.
                        [default: 1G]
    -T, --read-thread   Read from a different thread. Enabled with compressed input.
    --write-thread      Write in a different thread. Enabled with compressed output.
    --read-tbufsize S   Buffer size of threaded reader (default: automatically determined)
    --write-tbufsize S  Buffer size of threaded reader (default: automatically determined)
```
