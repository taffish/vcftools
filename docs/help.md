taf-vcftools 0.1.17-r1

TAFFISH wrapper for VCFtools 0.1.17, a C++ and Perl toolkit for filtering,
summarizing, validating, comparing, and converting VCF/BCF variant files.

Usage:
  taf-vcftools [TAF-APP-OPTION]
  taf-vcftools -- [VCFTOOLS-OPTION...]
  taf-vcftools vcftools [VCFTOOLS-OPTION...]
  taf-vcftools <HELPER-COMMAND> [HELPER-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Default upstream command:
  vcftools

Upstream help and version:
  taf-vcftools -- --help
  taf-vcftools -- --version
  taf-vcftools vcftools --help
  taf-vcftools vcf-validator --help

Command mode:
  Most VCFtools options begin with "--", so the safest default-command form is:

    taf-vcftools -- --vcf input.vcf --freq --out sample
    taf-vcftools -- --gzvcf input.vcf.gz --recode --recode-INFO-all --out out

  Helper commands are separate executables in the same image:

    taf-vcftools vcf-validator input.vcf
    taf-vcftools vcf-sort input.vcf > sorted.vcf
    taf-vcftools bgzip -c sorted.vcf > sorted.vcf.gz
    taf-vcftools tabix -p vcf sorted.vcf.gz

Common workflows:
  taf-vcftools -- --vcf cohort.vcf --freq --out cohort.freq
  taf-vcftools -- --vcf cohort.vcf --counts --out cohort.counts
  taf-vcftools -- --vcf cohort.vcf --missing-site --site-mean-depth --out qc
  taf-vcftools -- --vcf cohort.vcf --012 --out cohort.matrix
  taf-vcftools -- --vcf cohort.vcf --pca --out cohort.pca
  taf-vcftools vcf-query -f '%CHROM\t%POS\t%REF\t%ALT\n' cohort.vcf.gz
  taf-vcftools vcf-compare cohort.vcf.gz other.vcf.gz > compare.txt
  taf-vcftools vcf-consensus cohort.vcf.gz < reference.fa > consensus.fa

Packaged VCFtools helper commands:
  fill-aa, fill-an-ac, fill-fs, fill-ref-md5
  vcf-annotate, vcf-compare, vcf-concat, vcf-consensus, vcf-contrast
  vcf-convert, vcf-fix-newlines, vcf-fix-ploidy, vcf-indel-stats
  vcf-isec, vcf-merge, vcf-phased-join, vcf-query, vcf-shuffle-cols
  vcf-sort, vcf-stats, vcf-subset, vcf-to-tab, vcf-tstv, vcf-validator

Runtime helpers included:
  perl, gzip, gunzip, GNU sort, bgzip, tabix, samtools faidx, md5sum, gnuplot

Notes:
  - VCFtools writes most outputs using the --out prefix. If --out is omitted,
    upstream writes out.* files in the current directory.
  - Use --gzvcf for gzipped VCF input.
  - Region-aware helper scripts generally expect bgzipped and tabix-indexed VCF
    files.
  - PCA support is enabled in this image through LAPACK.
  - Some upstream helper commands are deprecated in favor of BCFtools
    equivalents. Use the separate bcftools app when that is the better tool.
  - This image includes samtools only for helper scripts that call samtools
    faidx; it is not a replacement for the dedicated samtools app.
  - Reference genomes, annotation databases, PLINK, and BCFtools are not
    bundled.

Container:
  image: ghcr.io/taffish/vcftools:0.1.17-r1
  platforms: linux/amd64, linux/arm64

Upstream:
  project: VCFtools
  homepage: https://vcftools.github.io/
  source: https://github.com/vcftools/vcftools
  release: v0.1.17
  license: LGPL-3.0-only
  citation: Danecek et al. 2011, DOI 10.1093/bioinformatics/btr330
