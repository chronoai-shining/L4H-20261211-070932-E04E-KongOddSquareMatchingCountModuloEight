# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Kong’s modulo eight conjecture for near-perfect matchings of odd square grids

## Original statement

    Let $k$ be a nonnegative integer. The square grid has $(2k+1)\times(2k+1)$ cells, with an edge between any two cells sharing a side. A near-perfect matching is a set of edges that covers every vertex exactly once except for a single unmatched vertex. Write $a(2k+1)$ for the total number of near-perfect matchings of the grid, with every possible position of the unmatched vertex included.
    
    For every $k\geq 0$, is there a nonnegative integer $c_k$ such that
    $$
    a(2k+1)=2^k c_k \qquad\text{and}\qquad c_k\equiv 1\pmod{8}?
    $$

## Source or original work

    Seok Hyun Byun and Wayne Goddard, A Note on One-Hole Domino Tilings of Squares and Rectangles, arXiv:2502.05918v2 (3 June 2025), Section 2, p. 4, Conjecture 1. They state this precise modulo-eight question while discussing Yong Kong’s earlier conjectures.

## Definitions and assumptions

    Let $k$ be a nonnegative integer. The square grid has $(2k+1)\times(2k+1)$ cells, with an edge between any two cells sharing a side. A near-perfect matching is a set of edges that covers every vertex exactly once except for a single unmatched vertex. Write $a(2k+1)$ for the total number of near-perfect matchings of the grid, with every possible position of the unmatched vertex included.

## Source attribution

Authors: Seok Hyun Byun, Wayne Goddard

Location: arXiv:2502.05918v2, Section 2, p. 4, Conjecture 1. The numbered statement follows the discussion of Yong Kong’s earlier conjectures.

Yong Kong’s earlier work is the historical source. Byun and Goddard wrote the exact modulo-eight question and gave the reduction in Theorem 3. In his independent 2026 paper, Qihang Wang supplied the required extra fixed-hole divisibility in Theorem 2.2 and applied the reduction in Section 8.

Previous manuscript commit: `bbf5481f94e08200ae25ef2498e3f59690a66898`

## 中文题面

设 $k$ 为非负整数。正方形网格有 $(2k+1)\times(2k+1)$ 个格子，以格子为顶点，共边的格子之间连边。近完美匹配是一组边，恰有一个顶点未被覆盖，其余每个顶点恰被覆盖一次。记 $a(2k+1)$ 为该网格的近完美匹配总数，计入未匹配顶点位于任意格子的所有匹配。

对每个 $k\geq 0$，是否都存在非负整数 $c_k$，使得
$$
a(2k+1)=2^k c_k ,\qquad c_k\equiv 1\pmod{8}
$$

## 中文来源说明

Seok Hyun Byun 与 Wayne Goddard，《A Note on One-Hole Domino Tilings of Squares and Rectangles》，arXiv:2502.05918v2（2025 年 6 月 3 日），第 2 节第 4 页猜想 1。两位作者在讨论 Yong Kong 的早期猜想时写出本题的精确模 8 表述。
