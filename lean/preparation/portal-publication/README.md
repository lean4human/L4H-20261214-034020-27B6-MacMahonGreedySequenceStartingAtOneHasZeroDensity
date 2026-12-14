# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does MacMahon’s greedy sequence starting at one have zero density?

## Original statement

    Does the set of terms of this sequence have natural density zero? Equivalently, does the following limit hold?
    
    $$\lim_{k\to\infty}\frac{a_k}{k}=+\infty$$

## Source or original work

    Paul Erdős, Matematikai Lapok, volume 30, printed page 9, first limit in equation (2). The same limit appears in the Erdős Problems entry for the sequence starting at one.

## Definitions and assumptions

    Let $a_1<a_2<\cdots$ be a sequence of positive integers with $a_1=1$. For each $k\ge 1$, take $a_{k+1}$ to be the smallest integer greater than $a_k$ that cannot be written as $a_i+a_{i+1}+\cdots+a_j$ for any $1\le i\le j\le k$.

## Source attribution

Authors: Paul Erdős

Location: Matematikai Lapok, printed page 9, the first limit in equation (2). The later neutral wording appears in the opening paragraph of Erdős Problem 359.

Percy A. MacMahon introduced the sequence. George E. Andrews studied it and proposed a sharper asymptotic. Paul Erdős explicitly stated the first limit as a conjecture. Erdős and Ronald L. Graham recorded the broader density and growth questions in their 1980 monograph. Thomas F. Bloom compiled the later wording in Erdős Problem 359.

Previous manuscript commit: `7c1501fa0c6dd7ab2428cf7e294f6e10dc38484b`

## 中文题名

从一开始的麦克马洪贪心数列的自然密度为零吗？

## 中文题面

这个数列的项所组成的集合的自然密度为零吗？等价地，下面的极限成立吗？

$$\lim_{k\to\infty}\frac{a_k}{k}=+\infty$$

## 中文假设

设 $a_1<a_2<\cdots$ 是以 $a_1=1$ 开头的正整数数列。对每个 $k\ge 1$，在大于 $a_k$ 且不能写成 $a_i+a_{i+1}+\cdots+a_j$（其中 $1\le i\le j\le k$）的整数中，取最小的一个作为 $a_{k+1}$。

## 中文来源说明

保罗·埃尔德什，《Matematikai Lapok》第 30 卷，印本第 9 页式（2）的第一个极限。Erdős 问题 359 复述了首项为一时的同一极限。
