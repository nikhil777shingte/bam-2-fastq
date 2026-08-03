# PacBio BAM to compressed FASTQ on macOS

This guide uses **Samtools** to convert PacBio BAM files to gzip-compressed FASTQ files. Each output file is created in the **same directory as its input BAM file**.

> Conversion changes only the file format. A `hifi_reads.bam` remains HiFi read data; a `subreads.bam` remains subread data.

## 1. Install Samtools on macOS

### Homebrew (recommended)

Install [Homebrew](https://brew.sh/) first if it is not already installed, and then run:

```bash
brew install samtools
```

Verify the installation:

```bash
samtools --version
```

The Samtools help output should list this command:

```text
fastq          converts a BAM to a FASTQ
```

### Conda alternative

```bash
conda create -n bam-to-fastq -c conda-forge -c bioconda samtools
conda activate bam-to-fastq
samtools --version
```

`pbtk`/`bam2fastq` may not be available through Bioconda on macOS. Samtools is sufficient for ordinary PacBio BAM-to-FASTQ conversion.

## 2. Convert one BAM file

```bash
samtools fastq -@ 8 -n \
  /path/to/sample.hifi_reads.bam \
  | gzip -c \
  > /path/to/sample.hifi_reads.fastq.gz
```

For example, if the BAM is in the current directory:

```bash
samtools fastq -@ 8 -n \
  m21204_260701_213118.hifi_reads.bc2002.bam \
  | gzip -c \
  > m21204_260701_213118.hifi_reads.bc2002.fastq.gz
```

Options:

- `fastq`: runs the BAM-to-FASTQ converter. Do not omit this subcommand.
- `-@ 8`: uses eight additional threads; change the number if needed.
- `-n`: preserves the original read names.
- `gzip -c`: compresses the FASTQ while leaving the BAM unchanged.
- `>`: writes the compressed data to the named output file.

Samtools `fastq` excludes secondary and supplementary alignment records by default.

## 3. Convert every BAM in a directory

Save the following as `bam_directory_to_fastq.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail
shopt -s nullglob

input_dir="${1:-.}"
bam_files=("$input_dir"/*.bam)

if (( ${#bam_files[@]} == 0 )); then
    echo "Error: No BAM files found in: $input_dir" >&2
    exit 1
fi

for bam in "${bam_files[@]}"; do
    output="${bam%.bam}.fastq.gz"

    echo "Checking:   $bam"
    samtools quickcheck -v "$bam"

    echo "Converting: $bam"
    samtools fastq -@ 8 -n "$bam" | gzip -c > "$output"

    echo "Created:    $output"
done

echo "Conversion complete."
```

Make the script executable:

```bash
chmod +x bam_directory_to_fastq.sh
```

Convert BAM files in the current directory:

```bash
./bam_directory_to_fastq.sh
```

Convert BAM files in another directory:

```bash
./bam_directory_to_fastq.sh "/path/to/bam files"
```

For every input such as:

```text
/path/to/bam files/sample.bam
```

the script creates:

```text
/path/to/bam files/sample.fastq.gz
```

The original BAM files are not modified or deleted. The script processes BAM files directly inside the selected directory; it does not recursively search subdirectories.

## 4. Verify the input BAM

### Check whether the BAM appears intact

```bash
samtools quickcheck -v sample.bam
```

- No output and exit status `0` mean the basic checks passed.
- Any printed filename or error indicates a problem.

Display the exit status immediately afterward:

```bash
echo $?
```

### Show BAM details

```bash
samtools flagstat sample.bam
samtools view -H sample.bam | head
```

Count primary BAM records (secondary and supplementary records excluded):

```bash
samtools view -c -F 0x900 sample.bam
```

## 5. Verify the output FASTQ.gz

### Test gzip integrity

```bash
gzip -t sample.fastq.gz
```

No output means the gzip stream is valid. This tests compression integrity, not FASTQ structure.

### Validate FASTQ structure

This checks that every record has four lines, headers start with `@`, separator lines start with `+`, and sequence and quality lengths match:

```bash
gzip -dc sample.fastq.gz | awk '
BEGIN { bad=0 }

NR % 4 == 1 && substr($0,1,1) != "@" {
    print "ERROR: Invalid header at line " NR > "/dev/stderr"
    bad=1; exit
}

NR % 4 == 2 {
    sequence_length=length($0)
    if (sequence_length == 0) {
        print "ERROR: Empty sequence at line " NR > "/dev/stderr"
        bad=1; exit
    }
}

NR % 4 == 3 && substr($0,1,1) != "+" {
    print "ERROR: Missing + at line " NR > "/dev/stderr"
    bad=1; exit
}

NR % 4 == 0 && length($0) != sequence_length {
    print "ERROR: Sequence/quality length mismatch near line " NR > "/dev/stderr"
    bad=1; exit
}

END {
    if (bad) exit 1
    if (NR == 0) {
        print "ERROR: FASTQ is empty" > "/dev/stderr"
        exit 1
    }
    if (NR % 4 != 0) {
        print "ERROR: Incomplete FASTQ record" > "/dev/stderr"
        exit 1
    }
    print "FASTQ structure valid:", NR/4, "reads"
}'
```

Expected output resembles:

```text
FASTQ structure valid: 123456 reads
```

### Compare BAM and FASTQ read counts

Count primary BAM records:

```bash
samtools view -c -F 0x900 sample.bam
```

Count FASTQ records:

```bash
gzip -dc sample.fastq.gz | awk 'END {print NR/4}'
```

For a typical unaligned PacBio HiFi BAM, the numbers should match. Counts may require additional interpretation for unusual aligned, filtered, or paired-read BAM files.

### Inspect the first FASTQ record without extracting

```bash
gzip -dc sample.fastq.gz | head -n 4
```

## 6. Show file sizes and details

```bash
ls -lh sample.bam sample.fastq.gz
file sample.bam sample.fastq.gz
```

## 7. Unzip a FASTQ gzip file

### Extract and remove the `.gz` file

```bash
gunzip sample.fastq.gz
```

This creates `sample.fastq` and removes `sample.fastq.gz`.

### Extract while keeping the `.gz` file

```bash
gunzip -k sample.fastq.gz
```

If the macOS version of `gunzip` does not support `-k`, use:

```bash
gzip -dc sample.fastq.gz > sample.fastq
```

### Read the compressed FASTQ without extracting it

```bash
gzip -dc sample.fastq.gz | less
```

Press `q` to exit `less`.

### Compress an uncompressed FASTQ again

```bash
gzip sample.fastq
```

This creates `sample.fastq.gz` and removes the uncompressed `sample.fastq`.

To keep both files:

```bash
gzip -c sample.fastq > sample.fastq.gz
```

