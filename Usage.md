# Usage
```bash
java -jar metamer.jar -k number [-f format | --format format] [input_file] [output_file]
```

## Options
`-h`, `--help` - show usage.

`-k` - the length of `k` that will be used to build De Bruijn graph.

`-f`, `--format` - the format of input data that will be used to read records, can be one of: `fasta`, `fastq`.

## Examples
Use `Fasta` file as input: 
```bash
java -jar metamer.jar -k 42 --format fasta ~/path/to/input.fasta ~/path/to/output.fasta
```
Use `FastQ` file as input:
```bash
java -jar metamer.jar -k 42 --format fastq ~/path/to/input.fastq ~/path/to/output.fasta
```