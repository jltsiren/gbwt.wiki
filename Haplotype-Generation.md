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

`Haplotype` represents a **haplotype path**.

```
struct Haplotype
{
  vector_type path;
  size_type   offset;
  bool        active, diploid;
  size_type   sample, phase, count;
};
```

* `path` is the **node sequence** for the haplotype.
* `offset` is the **reference offset** after the end of `path`.
* `active` and `diploid` are internal variables.
* `sample` is the **sample identifier**.
* `phase` is the **phase identifier** (currently either 0 or 1).
* `count` is a **running count** of haplotypes for the combination of `sample` and `phase`.

All member functions are for **internal use**. Because the haplotype is generated from a **reference path**, haplotypes for different chromosomes / VCF contigs may have the same combination of `sample`, `phase`, and `count`.

### Phasing

`Phasing` represents the **genotype** of a sample at a variant site.

```
struct Phasing
{
  size_type first, second;
  bool      diploid, phased;
};
```

* `first`: The allele identifier for the **first phase** (the only phase in a haploid region). 0 represents the reference allele and other values represent alternate alleles.
* `second`: The allele identifier for the **second phase**.
* `diploid`: Is this a genotype for a **diploid site**?
* `phased`: Is the genotype **phased**?

```
Phasing::Phasing(size_type allele);
Phasing::Phasing(size_type first_allele, size_type second_allele, bool is_phased = true);
Phasing(const std::string& genotype, bool was_diploid = true);
```

* The **first constructor** creates a phasing with allele identifier `allele` for a **haploid site**.
* The **second constructor** creates a phasing for a **diploid site** with allele `first_allele` for the first phase and `second_allele` for the second phase. The site is either phased or unphased, depending on `is_phased`.
* The **third constructor** parses the VCF **genotype string** `genotype`. **Missing alleles** are interpreted as reference alleles. If the genotype string is **empty**, the constructor will create a phased genotype diploid or haploid reference allels, depending on `was_diploid`.

```
void Phasing::forcePhased(std::function<bool()> rng);
```

This function replaces an unphased genotype with a **randomly phased genotype**. If the `Phasing` object does not represent an **unphased diploid genotype**, nothing happens. Otherwise `forcePhased()` makes the genotype phased and calls `rng()`. If `rng()` returns `true`, the allele identifiers for the first and the second phase are swapped.

`Phasing` objects can be **compared** with operators `==` and `!=` and the **genotype string** can be written to any `std::ostream` object with operator `<<`.

## Variant paths

## Phasing information

## Haplotype generation
