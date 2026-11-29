# Borwein coefficient positivity

This repository records work on the generalized Borwein conjecture of [Berkovich and Dhar, Conjecture 2.1](https://arxiv.org/html/2402.15886v5#S2). It starts with one family. The general conjecture remains open here.

## First result

For every integer \(n\ge 26{,}000{,}000\), the polynomial
\[
 Q_n(q)=D_{21,9}(n,n+8;19/3,2/3;q)
\]
has degree \(D=n(n+8)\), and every coefficient \([q^j]Q_n(q)\) is strictly positive for \(0\le j\le D\).

This is a computer-assisted result for the specified family above the stated cutoff. It makes no assertion about the remaining parameters or about all smaller \(n\).

## Proof structure

1. **Exact identities.** Reindex the signed Gaussian-binomial expression and derive the reciprocal expression for \(q^D Q_n(q^{-1})\). The two formulas put each endpoint at constant-term depth and use the same finite Gaussian product. See [the exact reduction](docs/exact-reduction.md).
2. **Coefficients away from the endpoints.** Use a finite-product saddle-point representation. Bound the signed contribution of the principal term below, and bound the competing terms and remaining contours above. Directed interval calculations certify the inequalities on closed parameter boxes; they are not samples used to interpolate a sign.
3. **Endpoint coefficients.** At depth at most \(n\) from the corresponding endpoint, the contributing partitions fit inside the relevant Gaussian rectangles. The resulting partition series has explicit witnesses, including a single-column partition for positive depth and the empty partition at depth zero. See [the endpoint proof](docs/endpoint-positivity.md) for a partition-count lower bound and exact finite-rectangle corrections.
4. **Coverage.** The two analytic regimes use the same finite saddle parameters at their joins and connect by continuity. The endpoint ranges overlap the analytic ranges. This is what lets the result cover every integer degree rather than a selection of degrees.

A private red-team replay audited the finite bounds and the joins. In particular, it rejected a shortcut that extended the original finite row sum before estimating it; the argument used here keeps the sum finite.

The exact algebraic reduction and its finite consistency checks are in this repository. The full estimate proofs, interval certificates, and replay programs are not yet in the public repository. This result has not been externally reviewed, and historical priority is not asserted.
