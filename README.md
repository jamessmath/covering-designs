# Covering designs and exact covering numbers

**James Sealtiel (James S.)** · [GitHub](https://github.com/jamessmath)

This index collects my AI-assisted research on covering designs. Each project links to its manuscript, formal proofs or verification materials. Independent mathematical review is welcome.

$C(v,k,t)$ denotes the smallest number of blocks of size $k$ on $v$ points needed to cover every $t$-subset.

## Exact families

| Strength | Result | Paper and proof |
|---|---|---|
| 4 | For $k=q^3+q^2+q+1$, $C(qk,k,4)=qk+1$ for every prime power $q\ge 3$. The lower bound holds for every integer $q\ge 4$. | [Point deletion at strength four](https://github.com/jamessmath/strength-four-point-deletion) |
| 3 | For $r=q^2+q+1$, $C(qr,r,3)\ge qr+1$ for every integer $q\ge 4$, with equality for prime powers in that range. | [Triple covering numbers, Theorem 1.4](https://github.com/jamessmath/triple-covering-numbers) |
| 2 | $C(71s,19s,2)=19$ for positive integers $s$. The general lower bound applies when $15v\ge56k$ and $2\le k<v$. | [19-block bound and prior work](https://github.com/jamessmath/pair-covering-19-block-bound) |

## Individual proofs

- [C(120,40,4) = 121](https://github.com/jamessmath/exact-covering-C120-40-4) supplies the order-three case of the strength-four family. The family addresses point deletion at strength four in [Luiz Bizzio’s Question 4](https://doi.org/10.5281/zenodo.25752958).
- [C(26,9,3) = 39](https://github.com/jamessmath/c26-covering-design) includes the original Lean proof. A [separate comparator project](https://github.com/jamessmath/c26-covering-comparator) records additional verification.

## Further bounds and structural results

- [Two infinite families of covering bounds](https://github.com/jamessmath/infinite-covering-bounds) proves a lower bound of 22 for both $C(45s,25s,4)$ and the sixfold pair covering number $C_6(45s,25s,2)$ for every positive integer $s$.
- [Affine rigidity](https://github.com/jamessmath/affine-rigidity) studies nested supports, shifted cycles and rigidity of punctured and refilled affine hyperplane families.

## Verification and attribution

The linked projects document the scope of their Lean formalizations. In the triple-covering manuscript the formal proof highlighted here concerns Theorem 1.4. Formal checking and specialist peer review are separate steps. Please cite the individual manuscript or release for the result you use.
