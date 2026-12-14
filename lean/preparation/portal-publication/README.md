# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does MacMahon’s greedy sequence starting at one have zero density?

## Original statement

    Does the set of terms of this sequence have natural density zero? Equivalently, does the following limit hold?
    
    $$\lim_{k\to\infty}\frac{a_k}{k}=+\infty$$

## Source or original work

    Thomas F. Bloom, Erdős Problem 359, first limit for the sequence starting at one. Erdős and Graham’s 1980 monograph asks about the density on printed page 59.

## Definitions and assumptions

    Let $a_1<a_2<\cdots$ be a sequence of positive integers with $a_1=1$. For each $k\ge 1$, take $a_{k+1}$ to be the smallest integer greater than $a_k$ that cannot be written as $a_i+a_{i+1}+\cdots+a_j$ for any $1\le i\le j\le k$.
