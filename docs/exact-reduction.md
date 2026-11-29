# Exact reduction to two Gaussian-row sums

Let \(Q_n(q)=D_{21,9}(n,n+8;19/3,2/3;q)\), \(m=n+4\), \(D=n(n+8)=m^2-16\), and write \({u\brack v}_q\) for a Gaussian binomial, taken to be zero when \(v\notin[0,u]\). Put \(R_n(q)=q^D Q_n(q^{-1})\). The two finite expressions used in the proof are
\[
Q_n(q)=\sum_{s=-m}^{m}c_s\,q^{(s^2-s-12)/3}{2m\brack m+s}_q,\qquad
R_n(q)=\sum_{s=-m}^{m}c_s\,q^{(2s^2+s-36)/3}{2m\brack m+s}_q,
\]
where \(c_s=1\) on \(s\equiv4\pmod{21}\), \(c_s=-1\) on \(s\equiv-5\pmod{21}\), and \(c_s=0\) elsewhere. Terms with \(c_s=0\) are omitted. Only the indicated residue classes enter, so their displayed exponents are integers.

## Derivation

Substituting into [Berkovich and Dhar, equation (1.1)](https://arxiv.org/html/2402.15886v5) gives two branches indexed by \(j\in\mathbb Z\):

| Branch | Lower Gaussian index | Exponent | Reindexing |
|---|---|---|---|
| Positive | \(n+8-21j\) | \(147j^2-49j\) | \(s=4-21j\) |
| Negative | \(n-1-21j\) | \(147j^2+77j+6\) | \(s=-5-21j\) |

In both branches substitution gives \((s^2-s-12)/3\), and the lower index becomes \(m+s\). The degree of the corresponding Gaussian row is \(m^2-s^2\), and its coefficients are reciprocal. The reversed exponent is therefore
\[
D-\frac{s^2-s-12}{3}-(m^2-s^2)=\frac{2s^2+s-36}{3}.
\]
The constant term of the original sum comes only from \(s=4\), and the top term of degree \(D\) likewise comes only from \(s=4\). Both coefficients are one.

## Why the finite range matters

For \(\lambda_k=k+1/2\), \(0\le k<m\), the coefficient of \(e^{is\xi}\) in the finite product
\[
\prod_{k=0}^{m-1}(1+e^{-\lambda_k z+i\xi})(1+e^{-\lambda_k z-i\xi})
\]
is \(e^{-zs^2/2}{2m\brack m+s}_{e^{-z}}\). To see this, write \(q=e^{-z}\), \(u=e^{i\xi}\), and extract the factor \(u^{-m}q^{m^2/2}\) from the factors with \(u^{-1}\). The product left over is \(\prod_{j=0}^{2m-1}(1+u q^{j-m+1/2})\). Its \(u^{m+s}\) coefficient from the finite \(q\)-binomial theorem supplies the claimed prefactor and row. This identity does not replace a finite Gaussian-row sum by an infinite sum. Such a replacement needs a separate justified estimate.

As a transcription check, exact integer arithmetic using the recurrence
\[
{t\brack j}_q={t-1\brack j}_q+q^{t-j}{t-1\brack j-1}_q
\]
compared the original, reindexed, and reversed formulas for all \(0\le n\le32\), covering 15,697 coefficient positions. All comparisons agreed. These finite checks check the identities as implemented; they do not prove the positivity theorem.
