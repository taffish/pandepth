# PanDepth

PanDepth calculates genomic coverage and read depth from SAM, BAM, CRAM or PAF alignments.

PanDepth is developed by the [PanDepth project](https://github.com/HuiyangYu/PanDepth). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `pandepth` · `2.26-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/pandepth/2.26-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/pandepth) and [GHCR](https://github.com/taffish/pandepth/pkgs/container/pandepth).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

PanDepth 2.26 provides `pandepth` for depth and coverage summaries from SAM, BAM, CRAM or PAF alignments. CRAM decoding and GC calculations require a user-supplied reference FASTA.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install pandepth 2.26-r2
```

## Quick Start

Use `sample.bam` in a writable directory; this example does not require a BAM index.

```sh
taf-pandepth-v2.26-r2 -i sample.bam -o sample -t 8
```

Inspect `sample.chr.stat.gz` for coverage and mean depth by reference sequence.

## Usage

### Additional examples

Show the TAFFISH package version:

```sh
taf-pandepth --version
```

Show upstream PanDepth help. PanDepth uses `-h` for help, which conflicts with
the TAFFISH wrapper help flag, so pass it after `--` or use command mode:

```sh
taf-pandepth -- -h
taf-pandepth pandepth -h
```

Calculate whole-reference coverage from an alignment file:

```sh
taf-pandepth -i sample.bam -o sample -t 8
```

Run target-specific modes:

```sh
taf-pandepth -i sample.bam -g genes.gff3 -o sample.genes -t 8
taf-pandepth -i sample.bam -b regions.bed -o sample.regions -t 8
taf-pandepth -i sample.bam -w 100000 -o sample.windows -t 8
taf-pandepth -i sample.bam -a -o sample.sites -t 8
taf-pandepth -i sample.cram -r reference.fa -c -o sample.gc -t 8
```

### Main Options

```text
-i FILE       input SAM/BAM/CRAM/PAF file, or a .list file
-o PREFIX     output prefix
-g GFF/GTF    summarize gene or transcript features
-f TYPE       GFF/GTF feature type, default CDS
-b BED        summarize BED regions
-w INT        summarize fixed windows
-a            output per-site depth
-q INT        minimum mapping quality, default 0
-d INT        minimum site depth for statistics, default 1
-x INT        exclude reads with these SAM flag bits, default 1796
-t INT        number of threads, default 3
-r FASTA      reference genome for CRAM decode or GC calculation
-c            calculate GC content, requires -r
-h            upstream help
```

### TAFFISH help

```sh
taf-pandepth-v2.26-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/pandepth/2.26-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Input Notes

`-i` accepts SAM, BAM, CRAM, PAF, or a `.list` file containing one input path per
line. PAF input may be gzip-compressed, but PanDepth expects PAF records to
include CIGAR information. For Minimap2 or Winnowmap-generated PAF, use the
aligner's CIGAR-producing option, such as Minimap2 `-c`.

Sorted and indexed BAM/CRAM files are not required. If matching indexes are
present, PanDepth can use them for multi-threaded acceleration. CRAM decoding
and GC calculation require `-r reference.fa`.

### Outputs

PanDepth writes gzip-compressed tabular outputs using the `-o` prefix:

```text
PREFIX.chr.stat.gz     whole-reference coverage and mean depth
PREFIX.gene.stat.gz    feature summaries when -g is used
PREFIX.bed.stat.gz     BED-region summaries when -b is used
PREFIX.win.stat.gz     fixed-window summaries when -w is used
PREFIX.SiteDepth.gz    per-site depth when -a is used
```

When `-c -r reference.fa` is used, GC columns are added to the relevant summary
files.

## Technical Details

Release: [v2.26-r2](https://github.com/taffish/pandepth/tree/v2.26-r2) · [Package manifest](https://github.com/taffish/pandepth/blob/eaf71320984dbdab5635f457c822d364b15198b0/taffish.toml) · Image: `ghcr.io/taffish/pandepth:2.26-r2`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [PanDepth](https://github.com/HuiyangYu/PanDepth), an
ultrafast genomic coverage and depth calculator for SAM, BAM, CRAM, and PAF
alignment files.

This app packages upstream PanDepth `v2.26` as `pandepth 2.26-r2`. The default
TAFFISH command runs the upstream `pandepth` executable directly, and command
mode remains enabled so the same container environment can also be inspected
explicitly with `taf-pandepth pandepth ...`.

Release `2.26-r2` is a help-only TAFFISH update. It keeps the upstream
software, Dockerfile, runtime dependencies, smoke tests, and command behavior
unchanged from `2.26-r1`, and refreshes the terminal `taf-pandepth --help`
text.

Package metadata:

```text
name: pandepth
command: taf-pandepth
version: 2.26-r2
kind: tool
image: ghcr.io/taffish/pandepth:2.26-r2
upstream release: v2.26
upstream runtime version: [v2.26] in help banner
```

</details>

<details>
<summary>Container Contents</summary>

The image contains:

```text
pandepth
gzip
Debian htslib runtime libraries
libdeflate and zlib runtime libraries
```

The app does not bundle aligners or alignment-preparation tools such as
Samtools, Minimap2, Winnowmap, BEDTools, or index-building helpers. Prepare SAM,
BAM, CRAM, PAF, BED, GFF/GTF, and reference FASTA inputs outside this app, then
pass those files to `taf-pandepth`.

</details>

<details>
<summary>Build Notes</summary>

The Dockerfile builds from the upstream `v2.26` source tag and verifies commit
`afc2e5f10c60384dc5574846fadf8dba67476b44`. The upstream release also provides
an x86_64 binary and includes prebuilt static libraries in the source tree, but
this TAFFISH package compiles the source against Debian system `htslib`,
`libdeflate`, and `zlib` libraries. A small build-time include adjustment points
PanDepth at those system headers and libraries; no CLI behavior is changed.

This keeps the app native on both declared platforms:

```text
linux/amd64
linux/arm64
```

</details>

<details>
<summary>Smoke Coverage</summary>

The package smoke checks are self-contained and offline. They verify:

```text
pandepth help and upstream version banner [v2.26]
runtime linkage to libhts and libdeflate
whole-reference coverage from a tiny SAM file
per-site output with -a
BED-region summaries
fixed-window summaries
GFF feature summaries from a .list input
GC-column output with -c -r
```

Smoke tests validate the container and a small functional path. They do not
replace full biological validation on real sequencing or assembly datasets.

</details>

<details>
<summary>Maintainer Commands</summary>

```sh
taf check
taf build
docker build -t ghcr.io/taffish/pandepth:2.26-r2 -f docker/Dockerfile .
taf publish --release --dry-run
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- Project: PanDepth
- Source: <https://github.com/HuiyangYu/PanDepth>
- Packaged release: <https://github.com/HuiyangYu/PanDepth/releases/tag/v2.26>
- Upstream license: MIT
- Citation: Yu et al. 2024, *Briefings in Bioinformatics*
- DOI: <https://doi.org/10.1093/bib/bbae197>
- PMID: <https://pubmed.ncbi.nlm.nih.gov/38701418/>

### License

The TAFFISH packaging files are licensed under Apache-2.0. Upstream PanDepth is
distributed under the MIT License.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
