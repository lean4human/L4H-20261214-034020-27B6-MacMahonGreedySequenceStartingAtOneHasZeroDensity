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

## Source attribution

Authors: Thomas F. Bloom

Location: Erdős Problem 359, opening paragraph on the sequence starting at one, first limit.

Percy A. MacMahon introduced the sequence. George E. Andrews studied it in 1975. Paul Erdős and Ronald L. Graham recorded the density and growth questions in their 1980 monograph.

Previous manuscript commit: `ed229eefea9063db24d7f17066c0f41512b84e82`

## 中文题名

从一开始的麦克马洪贪心数列的自然密度为零吗？

## 中文题面

这个数列的项所组成的集合的自然密度为零吗？等价地，下面的极限成立吗？

$$\lim_{k\to\infty}\frac{a_k}{k}=+\infty$$

## 中文假设

设 $a_1<a_2<\cdots$ 是以 $a_1=1$ 开头的正整数数列。对每个 $k\ge 1$，在大于 $a_k$ 且不能写成 $a_i+a_{i+1}+\cdots+a_j$（其中 $1\le i\le j\le k$）的整数中，取最小的一个作为 $a_{k+1}$。

## 中文来源说明

托马斯·布卢姆编录的 Erdős 问题 359，首项为一时的第一个极限。埃尔德什和格雷厄姆的 1980 年专著在印本第 59 页提出密度问题。
