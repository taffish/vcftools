# VCFtools

VCFtools filters and compares variant datasets in VCF or BCF format and reports summary statistics.

VCFtools is developed by the [VCFtools project](https://vcftools.github.io/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `vcftools` · `0.1.17-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/vcftools/0.1.17-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/vcftools) and [GHCR](https://github.com/taffish/vcftools/pkgs/container/vcftools).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**VCFtools 0.1.17** runs as `vcftools`. To select a helper, give its name directly after the launcher.

- **Inspect and compare** — `vcf-validator`, `vcf-query`, `vcf-stats`, `vcf-indel-stats`, `vcf-tstv`, `vcf-compare` and `vcf-contrast`.
- **Select and combine** — `vcf-subset`, `vcf-isec`, `vcf-merge`, `vcf-concat`, `vcf-phased-join` and `vcf-shuffle-cols`.
- **Sort and convert** — `vcf-sort`, `vcf-convert`, `vcf-to-tab`, `vcf-consensus`, `vcf-fix-newlines` and `vcf-fix-ploidy`.
- **Annotate** — `vcf-annotate`, `fill-aa`, `fill-an-ac`, `fill-fs` and `fill-ref-md5`. Some helpers need reference files.
- **Compressed and indexed files** — `bgzip`, `tabix` and `samtools`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install vcftools 0.1.17-r1
```

## Quick Start

Use an uncompressed `input.vcf` and reserve the `depth` output prefix.

```sh
taf-vcftools-v0.1.17-r1 vcftools --vcf input.vcf --site-mean-depth --out depth
```

Check per-site mean depth in `depth.ldepth.mean`.

## Usage

```sh
taf-vcftools -- --help
taf-vcftools -- --version
taf-vcftools -- --vcf input.vcf --freq --out sample
taf-vcftools -- --gzvcf input.vcf.gz --recode --recode-INFO-all --out filtered
taf-vcftools vcftools --vcf input.vcf --site-mean-depth --out depth
taf-vcftools vcf-validator input.vcf
taf-vcftools vcf-query -f '%CHROM\t%POS\t%REF\t%ALT\n' input.vcf
```

`taf-vcftools` uses `vcftools` as the default upstream command. Because most
VCFtools options start with `--`, use `taf-vcftools -- ...` when passing
upstream options directly to the default command. Command mode is available for
the helper commands:

```sh
taf-vcftools vcf-sort input.vcf > sorted.vcf
taf-vcftools bgzip -c sorted.vcf > sorted.vcf.gz
taf-vcftools tabix -p vcf sorted.vcf.gz
taf-vcftools vcf-compare sorted.vcf.gz other.vcf.gz > compare.txt
```

### Common workflows

```sh
# Allele counts and frequencies
taf-vcftools -- --vcf cohort.vcf --freq --out cohort.freq
taf-vcftools -- --vcf cohort.vcf --counts --out cohort.counts

# Recode a filtered VCF while preserving INFO annotations
taf-vcftools -- --gzvcf cohort.vcf.gz --remove-indels --recode --recode-INFO-all --out snps

# Missingness, depth, and genotype matrix summaries
taf-vcftools -- --vcf cohort.vcf --missing-site --site-mean-depth --out qc
taf-vcftools -- --vcf cohort.vcf --012 --out cohort.matrix

# PCA, enabled in this image with LAPACK
taf-vcftools -- --vcf cohort.vcf --pca --out cohort.pca

# Validate, sort, index, compare, and query through helper commands
taf-vcftools vcf-validator cohort.vcf
taf-vcftools vcf-sort cohort.vcf > cohort.sorted.vcf
taf-vcftools bgzip -c cohort.sorted.vcf > cohort.sorted.vcf.gz
taf-vcftools tabix -p vcf cohort.sorted.vcf.gz
taf-vcftools vcf-query -f '%CHROM\t%POS\t%REF\t%ALT\n' cohort.sorted.vcf.gz
```

### TAFFISH help

```sh
taf-vcftools-v0.1.17-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/vcftools/0.1.17-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

VCFtools accepts plain or gzip-compressed VCF. Region-aware helpers generally expect a block-gzipped VCF with a tabix index. Most output filenames use the selected prefix or default to `out.*` in the working directory.

## Technical Details

Release: [v0.1.17-r1](https://github.com/taffish/vcftools/tree/v0.1.17-r1) · [Package manifest](https://github.com/taffish/vcftools/blob/cf79aa073f41783a19a205291650f4318a5b84d3/taffish.toml) · Image: `ghcr.io/taffish/vcftools:0.1.17-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for VCFtools, a C++ and Perl toolkit for working with VCF and
BCF variant files.

</details>

<details>
<summary>Package identity</summary>

- name: `vcftools`
- command: `taf-vcftools`
- TAFFISH version: `0.1.17-r1`
- kind: `tool`
- container image: `ghcr.io/taffish/vcftools:0.1.17-r1`
- upstream: VCFtools `v0.1.17`
- runtime version: `VCFtools (0.1.17)`
- upstream license: LGPL-3.0-only

</details>

<details>
<summary>What is packaged</summary>

This app builds VCFtools from the official `vcftools/vcftools` `v0.1.17` tag.
The image includes the main `vcftools` binary and the upstream-installed Perl
helper commands such as `vcf-validator`, `vcf-stats`, `vcf-query`, `vcf-sort`,
`vcf-compare`, `vcf-merge`, `vcf-isec`, `vcf-consensus`, `fill-an-ac`,
`fill-aa`, and `fill-ref-md5`.

The build enables the optional LAPACK-backed PCA feature. Runtime helper tools
include Perl, gzip/gunzip, GNU sort, bgzip/tabix, samtools faidx, md5sum, and
gnuplot for the helper paths that call them.

</details>

<details>
<summary>Notes and boundaries</summary>

- VCFtools writes most result files using the `--out` prefix. Without `--out`,
  upstream defaults to `out.*` in the current working directory.
- Compressed VCF input uses `--gzvcf`. Region-aware helper scripts usually need
  bgzipped and tabix-indexed files.
- Some helper commands are deprecated upstream in favor of BCFtools equivalents,
  especially query-style utilities. For BCF/VCF manipulation not covered here,
  use the separate `bcftools` app.
- This image includes `samtools` only to support VCFtools helper scripts that
  call `samtools faidx`; it is not intended to replace the dedicated `samtools`
  app.
- Reference genomes, population panels, annotation databases, PLINK, and
  BCFtools are not bundled.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: LGPL-3.0-only.

### Upstream

- homepage: <https://vcftools.github.io/>
- source: <https://github.com/vcftools/vcftools>
- release: <https://github.com/vcftools/vcftools/releases/tag/v0.1.17>
- citation: Danecek et al. 2011, The Variant Call Format and VCFtools
- DOI: `10.1093/bioinformatics/btr330`
- PMID: `21653522`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
