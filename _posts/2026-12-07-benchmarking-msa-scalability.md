---
title: "How well do alignment tools scale to real genomes? A ground-truth benchmark"
tags:
  - benchmarking
  - multiple sequence alignment
  - genomics
  - simulation
author: Gabriel Renaud
member: gabriel-renaud
---

Multiple sequence alignment (MSA) sits underneath almost everything we do with
sequence data — phylogenetics, ancestral reconstruction, variant calling,
selection scans. But picking an aligner means trading accuracy against speed,
and that trade-off is hard to judge on real data because *you never know the
right answer*. So we built a benchmark where we do.

## A simulator that knows the truth

We wrote a forward simulator that evolves genomes down a coalescent tree,
layering on realistic point substitutions **and** insertions/deletions. It uses
an HKY85 substitution model with among-site rate heterogeneity (a Gamma
distribution plus a fast-evolving "hypervariable" region, mimicking the control
region of real mitochondrial genomes) and a length-biased indel process. Because
we control the whole history, every simulated dataset ships with its **true
alignment** and the exact catalogue of substitutions and indels that happened.

We ran this across three genome scales — phage (~1.5 kb), mitochondrial (~15 kb),
and bacterial (~2 Mbp) — at up to 256 taxa and three divergence levels, then
aligned each dataset with several widely used tools (MAFFT, TWILIGHT, PRANK, and
the indel-aware parsimony method indelMaP) and scored them against the truth. In
all, 72 benchmark conditions.

## Accuracy is close. Scalability is not.

The first finding is almost reassuring: on accuracy, the tools are bunched
together. The indel-aware and phylogeny-aware methods (indelMaP, PRANK) edge out
the fast progressive aligners (MAFFT, TWILIGHT), but only by a couple of
percentage points of column accuracy.

The second finding is where it gets interesting — and where the practical advice
lives. **Runtime and memory diverge by orders of magnitude**, and the
indel-aware methods hit hard walls:

- **indelMaP** is accurate but expensive. On 15 kb mitogenomes it needs ~16 GB of
  RAM and tens of hours *per alignment* at just 16 taxa — and it runs out of
  memory entirely at 64 taxa. It never reaches bacterial scale.
- **PRANK** scales a little further but is roughly quadratic in genome length, so
  it's effectively confined to short genomes.
- **MAFFT** is fast at small scales but times out (>48 h) on 2 Mbp genomes.
- **TWILIGHT** was the only tool that aligned full 2 Mbp bacterial genomes — all
  nine conditions, in minutes to a few hours, under 4 GB of RAM.

## The mitochondrial case, in one figure

The mitochondrial tier makes the point cleanly, because it's the largest scale at
which the indel-aware method still runs. We compared TWILIGHT and indelMaP on
16 mitogenomes across three divergence levels, measuring how faithfully each
alignment recovers the true number of evolutionary events (substitutions +
indels), and how long it takes.

<img src="/images/posts/msa-benchmark/twilight_vs_indelmap.png" alt="TWILIGHT vs indelMaP on mitochondrial genomes" />

Both tools recover event counts close to the simulated truth (left) — comparable
accuracy. But TWILIGHT does it in **seconds**, while indelMaP takes roughly
**39 hours** (right, log scale): about four orders of magnitude faster, at the
same accuracy.

## Takeaway

For large or numerous genomes, the accurate-but-heavyweight indel-aware aligners
simply don't scale, and the practical choice is a fast method that doesn't give
up much accuracy. In our hands **TWILIGHT hit that sweet spot** — near
indel-aware accuracy, seconds-to-hours runtime, and the only tool that spanned
phage → mitochondrial → multi-megabase bacterial genomes. For small, high-value
datasets where every column matters, the indel-aware methods remain worth their
cost.

*The simulator, the Snakemake benchmarking workflow, and all scoring code are
ground-truth-based and fully reproducible. Happy to share — get in touch.*
