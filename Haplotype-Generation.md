## General

Header [variants.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/variants.h) contains support structures for generating **haplotypes** from a **reference sequence** and **phased variants**. They assume a **diploid genome** that may contain some haploid regions. While the structures expect a graph built from a **VCF file**, they do not include tools for VCF parsing or graph construction.

The **reference** is a **node sequence** (a path). Each **variant site** corresponds to a **semiopen interval** [start, end) in the reference. Each site has a **reference allele** and a number of **alternate alleles**. Each allele is a **path** that replaces the interval [start, end) in the reference. The paths for alternate alleles may (but are not required to) start and end with a **reference node**.

The intervals for adjacent sites may **overlap**. If a haplotype has the **reference allele** at one of the overlapping sites, the **alternate allele** takes priority. If **both sites** have alternate alleles, the outcome depends on the **length of the overlap**:

* **One node:** If the first allele ends or the second allele starts with a **reference node**, that node can be **skipped** to resolve the overlap. Otherwise the overlap causes a **phase break**.
* **Two nodes:** If the first allele ends and the seconds allele starts with a reference node, both nodes can be skipped to resolve the overlap. Otherwise the overlap causes a phase break.
* **Three or more nodes:** The overlap always causes a phase break.

When a **phase break** occurs, the current haplotype ends after the first site and a **new haplotype** starts from the second site.

## Basic structures

### Haplotype

### Phasing

## Variant paths

## Phasing information

## Haplotype generation
