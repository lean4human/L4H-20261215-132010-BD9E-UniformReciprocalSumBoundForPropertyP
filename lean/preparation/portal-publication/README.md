# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    A uniform bound on reciprocal sums for Property P sequences

## Original statement

    Is there a real constant $C>0$, independent of $A$, such that for every $A$ satisfying the assumptions, the series $\sum_{a\in A}1/a$ converges and $\displaystyle\sum_{a\in A}\frac1a<C$?

## Source or original work

    Paul Erdős and András Sárközy, On the Divisibility Properties of Sequences of Integers, Proceedings of the London Mathematical Society, third series, 21 (1970), 97–101. Printed pp. 97–98. Property P is defined on p. 97. The stronger conjecture with an absolute constant follows the convergence conjecture in the paragraph beginning “Despite this counter-example” on p. 98.

## Definitions and assumptions

    Let $A$ be an infinite set of positive integers. Assume that for any $a,b,c\in A$ with $a<b<c$, the integer $a$ does not divide $b+c$.

## Source attribution

Authors: Paul Erdős, András Sárközy

Location: Printed pp. 97–98. Property P is defined on p. 97. The stronger conjecture with an absolute constant follows the convergence conjecture in the paragraph beginning “Despite this counter-example” on p. 98.

Erdős and Sárközy explicitly asked for an absolute constant in 1970, following their conjecture that the reciprocal series converge.

Previous manuscript commit: `7c381f6adad713a6d0a74997893110020d5e3b1e`

## 中文题名

性质 P 序列的倒数和统一上界猜想

## 中文题面

是否存在一个与 $A$ 无关的实常数 $C>0$，使得对每个满足假设的 $A$，级数 $\sum_{a\in A}1/a$ 都收敛，且 $\displaystyle\sum_{a\in A}\frac1a<C$？

## 中文假设

设 $A$ 是一个无限正整数集合。假设对任意 $a,b,c\in A$，只要 $a<b<c$，就有 $a\nmid b+c$。

## 中文来源说明

Paul Erdős 与 András Sárközy，《On the Divisibility Properties of Sequences of Integers》，Proceedings of the London Mathematical Society 第三辑第 21 卷（1970），第 97–101 页。印刷第 97–98 页。第 97 页定义性质 P。第 98 页以“Despite this counter-example”开头的一段紧接收敛猜想提出更强的绝对常数上界。

## Mathematical value

A single bound for all admissible sequences captures the stronger quantitative conjecture. The target requires convergence before imposing the bound on the sum.

## 中文价值说明

对所有允许的序列使用同一个常数，才能刻画原文更强的定量猜想。命题同时要求收敛与和的上界。
