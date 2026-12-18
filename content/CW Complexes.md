01-25-10 16:32
Tags: 
#Note 
#AlsoSee 

---
A CW complex is a space constructed as follows $$
X^{(-1)} := \phi
$$
$$
X^{(0)} = \text{discrete set}
$$
Inductively, $$
X^{(n)} = X^{(n-1)} \bigsqcup_{\{ f_{\alpha} \}}(\bigsqcup_{\alpha}D_{\alpha}^{n})
$$
with $f_{\alpha} : S^{n-1} \to X^{(n-1)}$ describing the attaching maps.

**Finite dimensional CW-complex** : stop at some $X^{(n)}$.
**Infinite dimensional CW-complex** : $\bigcup_{n\in \mathbb{N}}X^{(n)} =: X$

Topology on $X = \bigcup_{n\in \mathbb{N}}X^{(n)}$ : $U \subset X$ open iff $U \cap X^{(n)}$ open in $X^{(n)}$ for all $n$.

>[!note] Proposition
> If $X$ is a CW complex, $K$ is a compact space. Then $f:K \to X$ factors through $X^{(n)}$ for some $n$.

>[!info] Finite CW Complex
> A finite CW complex is a finite dimensional CW complex with finitely many cells in each dimension.

>[!info] Subcomplex
> A subcomplex of a CW complex $X$ is a closed subspace $A \subset X$ which is a union of cells. So it itself is a CW complex.

>[!info] CW-pair
> A pair $(X,A)$ with $X$ a CW complex and $A \subset X$ a subcomplex is a CW-pair.

---
# References:
