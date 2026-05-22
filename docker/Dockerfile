ARG VCFTOOLS_VERSION=0.1.17
ARG VCFTOOLS_TAG=v0.1.17
ARG VCFTOOLS_COMMIT=1c53c3c73be141103069965403e655536dda9c87
ARG VCFTOOLS_SOURCE_SHA256=00b54fc7349179c2efbdab0e4dcb65a69e7b0ab0d0d29b59cc823140d0b40bff
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG VCFTOOLS_VERSION
ARG VCFTOOLS_TAG
ARG VCFTOOLS_COMMIT
ARG VCFTOOLS_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            autoconf \
            automake \
            build-essential \
            ca-certificates \
            curl \
            liblapack-dev \
            make \
            perl \
            pkg-config \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o /tmp/vcftools.tar.gz \
      "https://github.com/vcftools/vcftools/archive/refs/tags/${VCFTOOLS_TAG}.tar.gz"; \
    echo "${VCFTOOLS_SOURCE_SHA256}  /tmp/vcftools.tar.gz" | sha256sum -c -; \
    mkdir -p vcftools; \
    tar --no-same-owner -xzf /tmp/vcftools.tar.gz -C vcftools --strip-components=1; \
    cd vcftools; \
    test "$(cat .tarball-version)" = "${VCFTOOLS_VERSION}"; \
    ./autogen.sh; \
    ./configure \
      --prefix=/opt/vcftools \
      --with-pmdir=lib/perl5 \
      --enable-pca; \
    make -j"$(nproc)"; \
    make install; \
    install -d \
      /opt/vcftools/share/doc/vcftools/examples \
      /opt/vcftools/share/licenses/vcftools; \
    install -m 0644 README.md /opt/vcftools/share/doc/vcftools/README.md; \
    install -m 0644 LICENSE /opt/vcftools/share/licenses/vcftools/LICENSE; \
    cp -R examples/. /opt/vcftools/share/doc/vcftools/examples/; \
    { \
      echo "name=VCFtools"; \
      echo "version=${VCFTOOLS_VERSION}"; \
      echo "tag=${VCFTOOLS_TAG}"; \
      echo "commit=${VCFTOOLS_COMMIT}"; \
      echo "source=https://github.com/vcftools/vcftools/archive/refs/tags/${VCFTOOLS_TAG}.tar.gz"; \
      echo "source_sha256=${VCFTOOLS_SOURCE_SHA256}"; \
      echo "homepage=https://vcftools.github.io/"; \
      echo "repo=https://github.com/vcftools/vcftools"; \
    } > /opt/vcftools/share/doc/vcftools/source.txt; \
    PERL5LIB=/opt/vcftools/lib/perl5 /opt/vcftools/bin/vcftools --version \
      | grep -Fx "VCFtools (${VCFTOOLS_VERSION})" >/dev/null; \
    PERL5LIB=/opt/vcftools/lib/perl5 perl -MVcf -MVcfStats -MFaSlice -e 1

FROM debian:12-slim

LABEL maintainer="taffish@163.com"

ARG VCFTOOLS_VERSION
ARG VCFTOOLS_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            fontconfig \
            fonts-dejavu-core \
            gnuplot-nox \
            gzip \
            libc-bin \
            libblas3 \
            liblapack3 \
            perl \
            samtools \
            tabix \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/vcftools /opt/vcftools

ENV PATH=/opt/vcftools/bin:${PATH}
ENV PERL5LIB=/opt/vcftools/lib/perl5

RUN set -eux; \
    for cmd in \
      vcftools fill-aa fill-an-ac fill-fs fill-ref-md5 vcf-annotate \
      vcf-compare vcf-concat vcf-consensus vcf-contrast vcf-convert \
      vcf-fix-newlines vcf-fix-ploidy vcf-indel-stats vcf-isec \
      vcf-merge vcf-phased-join vcf-query vcf-shuffle-cols vcf-sort \
      vcf-stats vcf-subset vcf-to-tab vcf-tstv vcf-validator \
      perl gzip gunzip bgzip tabix samtools gnuplot sort md5sum ldd bash; do \
        command -v "$cmd" >/dev/null; \
    done; \
    vcftools --version | grep -Fx "VCFtools (${VCFTOOLS_VERSION})" >/dev/null; \
    vcftools --help 2>&1 | grep -F "Process Variant Call Format files" >/dev/null; \
    vcf-validator --help 2>&1 | grep -F "Usage: vcf-validator" >/dev/null; \
    vcf-query --help 2>&1 | grep -F "Please use" >/dev/null; \
    perl -MVcf -MVcfStats -MFaSlice -e 1; \
    grep -F "commit=${VCFTOOLS_COMMIT}" /opt/vcftools/share/doc/vcftools/source.txt >/dev/null; \
    ldd "$(command -v vcftools)" > /tmp/vcftools-ldd.txt; \
    grep -F "libz.so" /tmp/vcftools-ldd.txt >/dev/null; \
    grep -F "liblapack.so" /tmp/vcftools-ldd.txt >/dev/null; \
    grep -F "libc.so" /tmp/vcftools-ldd.txt >/dev/null; \
    if grep -F "not found" /tmp/vcftools-ldd.txt; then exit 1; fi; \
    mkdir -p /tmp/vcftools-check; \
    cd /tmp/vcftools-check; \
    printf '%s\n' \
      '##fileformat=VCFv4.2' \
      '##contig=<ID=chr1,length=1000>' \
      '##INFO=<ID=DP,Number=1,Type=Integer,Description="Depth">' \
      '##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">' \
      '##FORMAT=<ID=DP,Number=1,Type=Integer,Description="Read Depth">' \
      '#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	s1	s2	s3' \
      'chr1	10	rs1	A	G	50	PASS	DP=10	GT:DP	0/0:4	0/1:3	1/1:3' \
      'chr1	20	rs2	C	T	60	PASS	DP=12	GT:DP	0/1:5	0/0:4	0/1:3' \
      'chr1	30	rs3	G	A	70	PASS	DP=15	GT:DP	1/1:5	0/1:5	0/0:5' \
      'chr1	40	rs4	T	C	80	PASS	DP=16	GT:DP	0/0:6	0/1:5	1/1:5' \
      'chr1	50	rs5	A	C	90	PASS	DP=18	GT:DP	0/1:6	0/0:6	0/1:6' \
      > tiny.vcf; \
    vcftools --vcf tiny.vcf --freq --out freq >/tmp/vcftools-core.log 2>&1; \
    test -s freq.frq; \
    grep -F "CHROM" freq.frq >/dev/null; \
    vcftools --vcf tiny.vcf --counts --out counts >/tmp/vcftools-counts.log 2>&1; \
    test -s counts.frq.count; \
    grep -F "CHROM" counts.frq.count >/dev/null; \
    vcftools --vcf tiny.vcf --recode --recode-INFO-all --out recoded >/tmp/vcftools-recode.log 2>&1; \
    test -s recoded.recode.vcf; \
    grep -F "rs1" recoded.recode.vcf >/dev/null; \
    vcftools --vcf tiny.vcf --site-mean-depth --out depth >/tmp/vcftools-depth.log 2>&1; \
    test -s depth.ldepth.mean; \
    vcftools --vcf tiny.vcf --012 --out matrix >/tmp/vcftools-012.log 2>&1; \
    test -s matrix.012; \
    vcftools --vcf tiny.vcf --pca --out pca >/tmp/vcftools-pca.log 2>&1; \
    test -s pca.pca; \
    vcf-validator tiny.vcf >/tmp/vcf-validator.log 2>&1; \
    vcf-stats tiny.vcf > stats.txt; \
    grep -F "samples" stats.txt >/dev/null; \
    fill-an-ac tiny.vcf > filled.vcf; \
    grep -F "AN=" filled.vcf >/dev/null; \
    vcf-query -f '%CHROM\t%POS\t%REF\t%ALT\n' tiny.vcf > query.tsv; \
    grep -F "$(printf 'chr1\t10\tA\tG')" query.tsv >/dev/null; \
    tail -n +1 tiny.vcf | vcf-sort > sorted.vcf; \
    grep -F "chr1" sorted.vcf >/dev/null; \
    bgzip -c tiny.vcf > tiny.vcf.gz; \
    tabix -p vcf tiny.vcf.gz; \
    vcf-isec -n +1 tiny.vcf.gz > isec.vcf; \
    grep -F "rs1" isec.vcf >/dev/null; \
    vcf-compare tiny.vcf.gz tiny.vcf.gz > compare.txt; \
    grep -F "Number of REF matches" compare.txt >/dev/null; \
    perl -e 'print ">chr1\n", "A"x19, "C", "A"x30, "\n"' > ref.fa; \
    samtools faidx ref.fa; \
    samtools faidx ref.fa chr1:1-20 | vcf-consensus tiny.vcf.gz > consensus.fa; \
    grep -F ">chr1:1-20" consensus.fa >/dev/null; \
    gnuplot --version | grep -F "gnuplot" >/dev/null; \
    rm -rf /tmp/vcftools-check /tmp/vcftools-*.log /tmp/vcftools-ldd.txt

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=vcftools
