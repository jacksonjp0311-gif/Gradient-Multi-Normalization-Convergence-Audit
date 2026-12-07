# An Independent Audit of the Convergence Theorem for Gradient Multi-Normalization

**Gradient Multi-Normalization Convergence Audit v1.0.0**

**Author:** James Paul Jackson  
**Date:** 7 December 2026  
**Status:** Independent audit; for human review prior to public release  

## Abstract

We audit the main convergence theorem (Theorem 3.6) of Microsoft Research’s *Gradient Multi-Normalization for Efficient LLM Training* (NeurIPS 2025). The theorem claims that alternating normalized projections onto two norms that satisfy Assumption 3.3 (constant Euclidean norm after projection) converge to the common fixed-point set.

We exhibit an explicit 3×3 counterexample in which the row- and column-normalization maps (scaled by √3) produce a period-2 orbit of two distinct matrices X and Y, both of Frobenius norm 3, with positive separation √(18−12√2) ≈ 1.0146 from each other and from the fixed-point set. The trajectory never approaches a fixed point. The same phenomenon occurs for a simple block-support family.

The proof contains an equality (Appendix B.2, printed page 22/23) that replaces an inner product of two limiting states by a self-inner-product; this step does not follow from the preceding assumptions when the supports are incompatible. The obstruction for these particular maps is classical: the first two rows demand total squared mass 6 while their only supported column has capacity 3. This is a support-feasibility failure of the type studied in Sinkhorn scaling theory. Support feasibility repairs the row/column case; it is not claimed as the repair for every pair of norms.

The mathematical theorem is false as stated for the row- and column-normalization maps that instantiate it. A valid weaker theorem holds for any norms satisfying Assumption 3.3: successive distances converge to a limit δ≥0, and the sequence reaches the common fixed-point set if and only if δ=0. The counterexample has δ>0 while the fixed-point set is nonempty. For the specific row- and column-normalization maps, the classical Sinkhorn support-feasibility condition is a sufficient criterion that forces δ=0. That condition is not claimed for arbitrary norms. No experimental impact has been established. Dense gradients supply a plausible sufficient condition under which the missing hypothesis holds, but they have not been verified as a description of every training step. No prior errata were located.

## 1. Introduction

The paper introduces gradient multi-normalization and proves (Theorem 3.6) that the alternating procedure
\[
x_{2n+1} = P_{g_1}(x_{2n}),\qquad x_{2n+2} = P_{g_2}(x_{2n+1})
\]
converges to the fixed-point set \(F = \{x : P_{g_1}(x) = P_{g_2}(x) = x\}\) whenever both norms satisfy Assumption 3.3 (the normalized projection has constant Euclidean norm independent of the input).

For matrix gradients the authors instantiate the maps via row- and column-normalizations (the SWAN special case and the SinkGD procedure). We work with the exact maps printed for the 3×3 setting:
\[
R(W) = \sqrt{3}\,\operatorname{diag}(\text{row norms})^{-1} W,\qquad
C(W) = \sqrt{3}\,W\,\operatorname{diag}(\text{column norms})^{-1}.
\]

## 2. The Counterexample

Let
\[
W = \begin{pmatrix} 1 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}.
\]
Define
\[
X = \begin{pmatrix} \sqrt{3} & 0 & 0 \\ \sqrt{3} & 0 & 0 \\ 0 & \sqrt{3/2} & \sqrt{3/2} \end{pmatrix},\qquad
Y = \begin{pmatrix} \sqrt{3/2} & 0 & 0 \\ \sqrt{3/2} & 0 & 0 \\ 0 & \sqrt{3} & \sqrt{3} \end{pmatrix}.
\]

**Exact verification.**  
Column norms of \(X\) are \(\sqrt{6}\), \(\sqrt{3/2}\), \(\sqrt{3/2}\). Scaling the columns by \(\sqrt{3}\) over these norms yields exactly \(Y\).  
Row norms of \(Y\) are \(\sqrt{3/2}\), \(\sqrt{3/2}\), \(\sqrt{3}\). Scaling the rows by \(\sqrt{3}\) over these norms yields exactly \(X\).  
Thus \(C(X) = Y\) and \(R(Y) = X\).

Both matrices have \(\|X\|_F^2 = \|Y\|_F^2 = 9\). Their inner product is
\[
\langle X,Y\rangle = 6\sqrt{2},
\]
so
\[
\|X-Y\|_F^2 = 18-12\sqrt{2} > 0.
\]
The Euclidean distance is \(\sqrt{18-12\sqrt{2}} \approx 1.014611872\).

Neither matrix has a zero row or column, so the normalization maps are unambiguously defined. The orbit \(\{X,Y\}\) is therefore a genuine period-2 cycle of the alternating procedure. The distance from either point to the fixed-point set \(F\) is bounded below by the same positive constant (any common fixed point would have to be a convex combination or satisfy reverse triangle inequalities on the row/column norms that force it to lie at least this far from both).

## 3. Location of the Proof Error

In Appendix B.2 the authors extract cluster points \(x_1,x_2\) of the even and odd subsequences and obtain \(x_1 = P_{g_1}(x_2)\) and \(x_2 = P_{g_2}(x_1)\). They then write
\[
g_2^*(x_1) = g_2^*(P_{g_1}(x_2)) = \langle P_{g_2}\circ P_{g_1}(x_2), P_{g_1}(x_2)\rangle = \langle x_2, P_{g_2}(x_2)\rangle
\]
and conclude \(x_1 = x_2\).  

The middle equality does not follow when the supports of the two matrices are incompatible. In the counterexample the first two rows of any matrix in the orbit can place mass only in the first column, yet that column has Euclidean capacity 3 while the two rows together require total squared mass 6 after normalization. The resulting cluster points remain distinct, and the inner-product identity fails.

## 4. A Valid Weaker Theorem

Under Assumption 3.3 each normalized projection \(P_{g_i}\) is the nearest-point projection onto the compact set
\[
K_i = \{z : g_i(z)=1,\ \|z\|_2=c\}.
\]
The successive distances \(\|x_{n+1}-x_n\|\) are therefore nonincreasing and converge to some limit \(\delta\ge 0\). Every limiting adjacent pair is mutually nearest in the two sets \(K_1\) and \(K_2\).

Convergence of the sequence to the common fixed-point set \(F=K_1\cap K_2\) occurs if and only if \(\delta=0\). When \(\delta>0\) the trajectory converges to a period-2 orbit of mutually nearest points that are not fixed points.

This is the precise distinction missed by the original argument: the existence of a nonempty fixed-point set does not force \(\delta=0\). The counterexample of Section 2 has \(\delta=\sqrt{18-12\sqrt{2}}>0\) while \(F\) is nonempty, confirming that the implication fails in general.

The statement is a direct consequence of classical alternating-projection theory for compact sets (see, e.g., the mutual-nearest-point characterization of limit cycles). It supplies a valid, weaker replacement for Theorem 3.6 that holds for any pair of norms satisfying Assumption 3.3. The Sinkhorn support-feasibility condition of Section 5 is then a sufficient criterion, specific to the row- and column-normalization maps, that forces \(\delta=0\).

## 5. Relation to Sinkhorn Scaling

The entrywise-square matrix of the support of \(W\) is a nonnegative matrix with the same zero pattern. Classical Sinkhorn theory (Sinkhorn & Knopp 1967, and subsequent support conditions) states that finite positive diagonal scalings exist if and only if the support is fully indecomposable (or, more weakly, that every positive submatrix has positive permanent in the bipartite sense). When the support is a direct sum of two rectangular blocks of incompatible aspect ratios, no common positive scaling exists that equalizes all row and column sums. The period-2 orbit is the discrete manifestation of this infeasibility under the alternating normalization maps.

The missing hypothesis for the row- and column-normalization instantiation is a support-feasibility condition (in the sense of Sinkhorn scaling) ensuring that the only cluster points of the alternating maps are fixed points. This is the appropriate repair for the maps actually used in the paper; it is not claimed to be the universal repair for every pair of norms satisfying Assumption 3.3. With that hypothesis the remainder of the argument for these maps is standard. No experimental impact on the published LLM runs has been established. Dense, approximately full-support gradients are a plausible sufficient condition, not a verified property of every training step.

## 6. Generalization

The same construction works for the block family whose support is
\[
\operatorname{diag}(J_{a\times b},\, J_{(n-a)\times(n-b)})
\]
whenever \(1\le a,b<n\) and \(a\neq b\). The two blocks demand incompatible mass-to-capacity ratios; the alternating row/column normalizations produce a persistent positive separation. Exact symbolic and numeric checks for several \((n,a,b)\) confirm the separation. Strictly positive random matrices converge rapidly to near-fixed-points, serving as a well-conditioned control.

## 7. Downstream Implications and Literature

The counterexample falsifies the general convergence claim of Theorem 3.6 when instantiated with the paper’s row- and column-normalization maps. No experimental impact has been established. Dense gradients are a plausible sufficient condition under which the missing hypothesis holds, but they have not been verified as a description of every training step. No errata, corrections, or prior discussions of this gap were located in the NeurIPS 2025 proceedings, the arXiv preprint, or the surrounding literature.

The support obstruction itself is classical Sinkhorn theory; the contribution is the observation that the published convergence theorem omits the necessary feasibility hypothesis and the explicit construction of a period-2 orbit inside the exact normalization maps used by the paper.

## 8. Limitations

- The counterexample is low-dimensional and sparse; it does not imply failure of the optimizer on the dense gradient matrices arising in practice.
- We did not re-prove the theorem under the corrected hypothesis; the diagnosis of the missing step is given.
- Zero-row/column extensions were not required for the counterexample (none occur).

## 9. Conclusions

Theorem 3.6 is false as stated for the row- and column-normalization maps. A valid weaker theorem holds for any norms satisfying Assumption 3.3: the alternating projections converge to the common fixed-point set if and only if the limiting successive distance \(\delta=0\). The counterexample shows that \(\delta\) may be strictly positive even when the fixed-point set is nonempty. For the specific row- and column-normalization maps, the classical Sinkhorn support-feasibility condition is a sufficient criterion that forces \(\delta=0\). That condition is not claimed for arbitrary norms. No experimental impact has been established.

## Bibliography

- Microsoft Research (NeurIPS 2025). Gradient Multi-Normalization for Efficient LLM Training.  
  https://papers.neurips.cc/paper_files/paper/2025/file/3d6235707dbc91acda049a0ccd641a7e-Paper-Conference.pdf  
  arXiv:2502.06742  
- Sinkhorn, R., & Knopp, P. (1967). Concerning nonnegative matrices and doubly stochastic matrices. *Pacific J. Math.*  
- Ma et al. (2024). SWAN.  
- Horn & Johnson, *Matrix Analysis* (support and scaling background).

## Appendix

All numeric and symbolic checks are in `code/verify_audit.py`. Raw output is in `results/audit_results.json`.
