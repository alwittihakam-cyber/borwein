# Positivity near both ends of the polynomial

Use \(Q_n,R_n,m,D,c_s\) as in [the exact reduction](exact-reduction.md). Depth \(h\) means coefficient \(q^h\) of \(Q_n\) at the lower end, or of \(R_n\) at the upper end. The following estimates do not use the middle-degree contour computations.

## Exact stabilization through depth \(n\)

A Gaussian row with rectangle sides \(m-s\) and \(m+s\) agrees with the unrestricted partition series through degree \(m-|s|\). Write \(E_Q(s)=(s^2-s-12)/3\) and \(E_R(s)=(2s^2+s-36)/3\). On the two residue classes with \(c_s\ne0\), each difference \(E_Q(s)-|s|\) and \(E_R(s)-|s|\) is at least \(-4\), with equality only at \(s=4\). Thus for \(0\le h\le n\) every relevant row may be replaced by its unrestricted partition series. An out-of-range row \(|s|>m\) has exponent greater than \(h\) by the same inequality, so does not contribute.

Writing \(S_Q(h),S_R(h)\) for the resulting coefficients, the signed numerator exponents are:

| Orientation | Positive exponent | Negative exponent |
|---|---:|---:|
| \(Q\) | \(147j^2-49j\) | \(147j^2+77j+6\) |
| \(R\) | \(294j^2-119j\) | \(294j^2+133j+3\) |

Changing \(j\) to \(-j\) in the positive branch identifies these with the unrestricted limits of \(D_{21,2}(N,M;4,3;q)\) and \(D_{42,1}(N,M;4,3;q)\), respectively, by [Berkovich and Dhar, Theorem 1.1 and equation (1.1)](https://arxiv.org/html/2402.15886v5#S1). For any fixed depth one may take \(M\) sufficiently large and \(N=M+2\); these satisfy the theorem's rectangle inequalities for both parameter pairs.

Consequently \(S_Q(h)\) and \(S_R(h)\) count partitions with a hook difference of at least 2 and 3, respectively, on diagonal \(-2\), and at most 14 and 36, respectively, on diagonal \(3\). Every partition into ones and twos qualifies: diagonal \(-2\) is empty, and each row on diagonal \(3\) has length at most two. This yields the common lower bound \(\lfloor h/2\rfloor+1\). A partition with one part \(L\) and all other parts at most two also qualifies whenever \(L\ge 3\) for \(Q\) and \(L\ge4\) for \(R\). The only cell on diagonal \(-2\) is then \((1,3)\), with hook difference \(L-1\); the bound on diagonal \(3\) still holds. Thus
\[
S_Q(h)\ge B_3(h),\qquad S_R(h)\ge B_4(h),\qquad
 B_L(h)=\lfloor h/2\rfloor+1+
 \begin{cases}\lfloor(h-L+2)^2/4\rfloor,&h\ge L,\\0,&h<L.\end{cases}
\]
The last term sums the number of partitions of \(h-a\) into ones and twos over \(L\le a\le h\), each with the unique large part \(a\).

At depth \(n+1\) for \(n\ge1\), only the positive row \(s=4\) loses a partition, exactly one. This gives the common positive lower bound \(\lfloor(n+1)/2\rfloor\) there. More precisely, the degree-\(n+1\) difference from either stabilized series is exactly one.

## Exact corrections through depth \(n+64\)

For \(n\ge64\), put \(h=n+k\) with \(1\le k\le64\). Let \(A_j=\sum_{r=0}^{j}p(r)\), where \(p(r)\) is the ordinary partition number and \(A_j=0\) when \(j<0\). Then
\[
\begin{aligned}
[q^h]Q_n &= S_Q(h)-A_{k-1}-A_{k-9}+A_{k-6}+A_{k-16},\\
[q^h]R_n &= S_R(h)-A_{k-1}-A_{k-9}+A_{k-3}+A_{k-13}.
\end{aligned}
\]
The rows \(s=4\) and \(s=-5\) are the only ones whose finite rectangles can cut off partitions this early: the first possible contribution lost in any other row is at least \(n+65\) in \(Q\) and later in \(R\). For \(s=4\) the sides are \(n,n+8\) and the exponent is zero. For \(s=-5\) the sides are \(n-1,n+9\), with exponent 6 in \(Q\) and 3 in \(R\).

For a rectangle side bound \(b\), count partitions violating it by removing a largest part of size at least \(b+1\), or by transposing and then doing so. In the stated range the remaining partition has size at most 63 and hence no larger than the removed part. This gives the corresponding cumulative partition number \(A_j\). A partition violating both side bounds has at least \(2n+9\) cells and cannot occur in the range. The signs follow from the signs of the two rows.

Exact truncated Gaussian recurrences checked all **4,736** comparisons over \(64\le n\le100\), both orientations and all 64 depths. Separately, evaluating the displayed lower bounds and cumulative partition corrections gives a sufficient threshold of \(n\ge5,519\) for the lower end and \(n\ge4,063\) for the upper end, uniformly for \(1\le k\le64\). These are bounds for these endpoint ranges only and do not lower the cutoff in the all-coefficient theorem.

## Small parameter exception

Strict positivity without any cutoff is false: at \(n=1\),
\[
Q_1(q)=1+q+\cdots+q^9-q^6.
\]
This follows directly from the two contributing rows. The zero coefficient at degree six is consistent with the underlying conjecture of nonnegativity.
