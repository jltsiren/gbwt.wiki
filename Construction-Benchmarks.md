## Hardware

The benchmarks were run on a single Amazon EC2 r3.8xlarge instance with 32 cores of Xeon E5-2670v2 and 244 gigabytes of memory.

## Data

The benchmarks were based on 1000 Genomes Project phase 3 data. Only chromosomes 1-22 were used, as `vg index -v` does not support chromosomes X and Y yet.

```
# Get the reference
REFERENCE=hs37d5.fa
rm -f ${REFERENCE} ${REFERENCE}.gz
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/${REFERENCE}.gz
gunzip ${REFERENCE}

# Get the phasings for chromosomes 1-22
PREFIX=ALL.chr
SHORTP=chr
SUFFIX=.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz
SHORTS=.vcf.gz
for i in $(seq 1 22)
do
  NAME=${PREFIX}${i}${SUFFIX}
  SHORT=${SHORTP}${i}${SHORTS}
  rm -f ${SHORT} ${SHORT}.tbi
  wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/${NAME}
  wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/${NAME}.tbi
  mv ${NAME} ${SHORT}
  mv ${NAME}.tbi ${SHORT}.tbi
done
```

## Graph construction

```
VG=~/vg/bin/vg
REFERENCE=hs37d5.fa

# Build the VG graphs
seq 1 22 | parallel -j 22 "${VG} construct -C -R {} -r ${REFERENCE} -v chr{}.vcf.gz -a -t 1 -m 32 > chr{}.vg"

# Harmonize the node ids
$VG ids -j $(for i in $(seq 1 22); do echo chr${i}.vg; done)
```

## GBWT construction

This requires a [specific fork](https://github.com/jltsiren/vg) of VG.

12 construction jobs were run in parallel, starting from the largest chromosomes. The last jobs finished roughly at the same time as the construction for chromosome 2. A rough estimate of the peak memory usage is 1 GB per 10 Mbp.

```
VG=~/vg/bin/vg

seq 1 22 | parallel -j 12 "$VG index -v chr{}.vcf.gz -x chr{}.xg -G chr{}.gbwt -p chr{}.vg 2> chr{}.log"
```

|Chromosome| Time (h)|GBWT (MB)|`locate()` (MB)|Total (MB)|
|:--------:|:-------:|:-------:|:-------------:|:--------:|
|        1 |   29.47 |     658 |           711 |     1369 |
|        2 |   32.22 |     685 |           744 |     1429 |
|        3 |   27.43 |     562 |           596 |     1158 |
|        4 |   26.38 |     553 |           603 |     1156 |
|        5 |   24.17 |     504 |           543 |     1046 |
|        6 |   23.56 |     487 |           516 |     1003 |
|        7 |   22.03 |     476 |           485 |      962 |
|        8 |   21.60 |     466 |           463 |      929 |
|        9 |   17.69 |     391 |           387 |      778 |
|       10 |   18.56 |     420 |           415 |      835 |
|       11 |   18.62 |     416 |           416 |      833 |
|       12 |   17.92 |     407 |           405 |      812 |
|       13 |   13.40 |     309 |           304 |      613 |
|       14 |   12.33 |     293 |           284 |      577 |
|       15 |   11.46 |     277 |           265 |      542 |
|       16 |   12.52 |     291 |           270 |      561 |
|       17 |   10.44 |     255 |           235 |      490 |
|       18 |   10.45 |     239 |           228 |      467 |
|       19 |    8.18 |     202 |           183 |      385 |
|       20 |    8.25 |     193 |           180 |      373 |
|       21 |    5.12 |     132 |           120 |      252 |
|       22 |    4.92 |     133 |           122 |      256 |
|**Total** |**32.22**|**8350** |      **8467** |**16826** |
