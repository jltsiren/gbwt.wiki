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
seq 1 22 | parallel -j 22 "${VG} construct -C -R {} -r ${REFERENCE} -v ../data/chr{}.vcf.gz -a -t 1 -m 32 > chr{}.vg"

# Harmonize the node ids
$VG ids -j $(for i in $(seq 1 22); do echo chr${i}.vg; done)
```

## GBWT construction

12 construction jobs were run in parallel, starting from the largest chromosomes.

```
VG=~/vg/bin/vg

seq 1 22 | parallel -j 12 "$VG index -v chr{}.vcf.gz -x chr{}.xg -G chr{}.gbwt -p chr{}.vg 2> chr{}.log"
```